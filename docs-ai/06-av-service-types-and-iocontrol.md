# TUTK IOTC Platform — AV Service Types & IO Controls

**SDK Version:** 14W42P1_RC3  
**Source:** `UserManual/AVModule/ServiceType/index.htm`, `UserManual/AVModule/AVIOControl/index.htm`, `Include/AVAPIs.h`

---

## 1. AV Service Type Bit Flags

The service type is a 16-bit value where each bit (index 0-15) represents a capability or service category. AV clients read this value after `avClientStart()` succeeds.

| Bit Index | Bit Value | Service Type | Description |
|-----------|-----------|-------------|-------------|
| 0 | 0x0001 | `AV_SERVICE_VIDEO` | Video streaming support |
| 1 | 0x0002 | `AV_SERVICE_AUDIO` | Audio streaming support |
| 2 | 0x0004 | `AV_SERVICE_PTZ` | PTZ (Pan-Tilt-Zoom) control support |
| 3 | 0x0008 | `AV_SERVICE_MOTION_DETECT` | Motion detection support |
| 4 | 0x0010 | `AV_SERVICE_RECORD` | Local recording support |
| 5 | 0x0020 | `AV_SERVICE_ALARM` | Alarm input/output support |
| 6 | 0x0040 | `AV_SERVICE_TALKBACK` | Two-way audio talkback support |
| 7 | 0x0080 | `AV_SERVICE_SNAPSHOT` | Snapshot capture support |
| 8 | 0x0100 | `AV_SERVICE_NIGHT_VISION` | Night vision / IR cut support |
| 9 | 0x0200 | `AV_SERVICE_WIFI` | WiFi configuration support |
| 10 | 0x0400 | `AV_SERVICE_STORAGE` | External storage (SD card, USB) support |
| 11 | 0x0800 | `AV_SERVICE_EVENT` | Event reporting support |
| 12 | 0x1000 | `AV_SERVICE_TIMEZONE` | Timezone configuration support |
| 13 | 0x2000 | `AV_SERVICE_STREAM_CTRL` | Stream control (bitrate, resolution) support |
| 14 | 0x4000 | Reserved | Future use |
| 15 | 0x8000 | Reserved | Future use |

### Checking Service Type

```c
unsigned int servType = avClientStart(sid, account, password, timeout, channel);

if (servType & AV_SERVICE_VIDEO) {
    // Device supports video streaming
}
if (servType & AV_SERVICE_PTZ) {
    // Device supports PTZ control
    avSendIOCtrl(avChannelID, IOTYPE_USER_IPCAM_PTZ_COMMAND, ...);
}
```

---

## 2. AV IO Control Message Types

IO controls are command messages sent between AV client and AV server via `avSendIOCtrl()` / `avRecvIOCtrl()`. Each command has a unique hex identifier.

### 2.1 Speaker Control

| Constant | Hex | Direction | Description |
|----------|-----|-----------|-------------|
| `IOTYPE_USER_IPCAM_SPEAKERSTOP` | 0x351 | Client → Server | Stop speaker output |

### 2.2 Stream Control

| Constant | Hex | Direction | Description |
|----------|-----|-----------|-------------|
| `IOTYPE_USER_IPCAM_SETSTREAMCTRL_REQ` | 0x0320 | Client → Server | Set stream control parameters |
| `IOTYPE_USER_IPCAM_SETSTREAMCTRL_RESP` | 0x0321 | Server → Client | Set stream control response |
| `IOTYPE_USER_IPCAM_GETSTREAMCTRL_REQ` | 0x0322 | Client → Server | Get current stream control |
| `IOTYPE_USER_IPCAM_GETSTREAMCTRL_RESP` | 0x0323 | Server → Client | Get stream control response |

### 2.3 Motion Detection

| Constant | Hex | Direction | Description |
|----------|-----|-----------|-------------|
| `IOTYPE_USER_IPCAM_SETMOTIONDETECT_REQ` | 0x0324 | Client → Server | Enable/disable motion detection |
| `IOTYPE_USER_IPCAM_SETMOTIONDETECT_RESP` | 0x0325 | Server → Client | Set motion detect response |
| `IOTYPE_USER_IPCAM_GETMOTIONDETECT_REQ` | 0x0326 | Client → Server | Query motion detection status |
| `IOTYPE_USER_IPCAM_GETMOTIONDETECT_RESP` | 0x0327 | Server → Client | Get motion detect response |

### 2.4 Stream Capabilities

| Constant | Hex | Direction | Description |
|----------|-----|-----------|-------------|
| `IOTYPE_USER_IPCAM_GETSUPPORTSTREAM_REQ` | 0x0328 | Client → Server | Query supported stream types |
| `IOTYPE_USER_IPCAM_GETSUPPORTSTREAM_RESP` | 0x0329 | Server → Client | Supported stream response |

### 2.5 Device Information

| Constant | Hex | Direction | Description |
|----------|-----|-----------|-------------|
| `IOTYPE_USER_IPCAM_DEVINFO_REQ` | 0x0330 | Client → Server | Request device info (model, firmware, etc.) |
| `IOTYPE_USER_IPCAM_DEVINFO_RESP` | 0x0331 | Server → Client | Device info response |

### 2.6 Password Management

| Constant | Hex | Direction | Description |
|----------|-----|-----------|-------------|
| `IOTYPE_USER_IPCAM_SETPASSWORD_REQ` | 0x0332 | Client → Server | Change device password |
| `IOTYPE_USER_IPCAM_SETPASSWORD_RESP` | 0x0333 | Server → Client | Set password response |

### 2.7 WiFi Configuration

| Constant | Hex | Direction | Description |
|----------|-----|-----------|-------------|
| `IOTYPE_USER_IPCAM_LISTWIFIAP_REQ` | 0x0340 | Client → Server | Scan and list available WiFi access points |
| `IOTYPE_USER_IPCAM_LISTWIFIAP_RESP` | 0x0341 | Server → Client | WiFi AP list response |
| `IOTYPE_USER_IPCAM_SETWIFI_REQ` | 0x0342 | Client → Server | Configure WiFi connection |
| `IOTYPE_USER_IPCAM_SETWIFI_REQ2` | 0x0346 | Client → Server | Configure WiFi connection (v2) |
| `IOTYPE_USER_IPCAM_SETWIFI_RESP` | 0x0343 | Server → Client | Set WiFi response |
| `IOTYPE_USER_IPCAM_GETWIFI_REQ` | 0x0344 | Client → Server | Get current WiFi configuration |
| `IOTYPE_USER_IPCAM_GETWIFI_RESP` | 0x0345 | Server → Client | Get WiFi response |
| `IOTYPE_USER_IPCAM_GETWIFI_RESP2` | 0x0347 | Server → Client | Get WiFi response (v2) |

### 2.8 Recording Control

| Constant | Hex | Direction | Description |
|----------|-----|-----------|-------------|
| `IOTYPE_USER_IPCAM_SETRECORD_REQ` | 0x0310 | Client → Server | Enable/disable recording |
| `IOTYPE_USER_IPCAM_SETRECORD_RESP` | 0x0311 | Server → Client | Set record response |
| `IOTYPE_USER_IPCAM_GETRECORD_REQ` | 0x0312 | Client → Server | Query recording status |
| `IOTYPE_USER_IPCAM_GETRECORD_RESP` | 0x0313 | Server → Client | Get record response |
| `IOTYPE_USER_IPCAM_SETRCD_DURATION_REQ` | 0x0314 | Client → Server | Set recording duration per segment |
| `IOTYPE_USER_IPCAM_SETRCD_DURATION_RESP` | 0x0315 | Server → Client | Set record duration response |
| `IOTYPE_USER_IPCAM_GETRCD_DURATION_REQ` | 0x0316 | Client → Server | Query recording duration |
| `IOTYPE_USER_IPCAM_GETRCD_DURATION_RESP` | 0x0317 | Server → Client | Get record duration response |

### 2.9 Event Management

| Constant | Hex | Direction | Description |
|----------|-----|-----------|-------------|
| `IOTYPE_USER_IPCAM_LISTEVENT_REQ` | 0x0318 | Client → Server | List recorded events |
| `IOTYPE_USER_IPCAM_LISTEVENT_RESP` | 0x0319 | Server → Client | Event list response |
| `IOTYPE_USER_IPCAM_RECORD_PLAYCONTROL` | 0x031A | Client → Server | Control playback of recorded events |
| `IOTYPE_USER_IPCAM_RECORD_PLAYCONTROL_RESP` | 0x031B | Server → Client | Play control response |

### 2.10 Environment Settings

| Constant | Hex | Direction | Description |
|----------|-----|-----------|-------------|
| `IOTYPE_USER_IPCAM_SET_ENVIRONMENT_REQ` | 0x0360 | Client → Server | Set environment (brightness, contrast, etc.) |
| `IOTYPE_USER_IPCAM_SET_ENVIRONMENT_RESP` | 0x0361 | Server → Client | Set environment response |
| `IOTYPE_USER_IPCAM_GET_ENVIRONMENT_REQ` | 0x0362 | Client → Server | Get environment settings |
| `IOTYPE_USER_IPCAM_GET_ENVIRONMENT_RESP` | 0x0363 | Server → Client | Get environment response |

### 2.11 Video Mode

| Constant | Hex | Direction | Description |
|----------|-----|-----------|-------------|
| `IOTYPE_USER_IPCAM_SET_VIDEOMODE_REQ` | 0x0370 | Client → Server | Set video mode (resolution, FPS, codec) |
| `IOTYPE_USER_IPCAM_SET_VIDEOMODE_RESP` | 0x0371 | Server → Client | Set video mode response |
| `IOTYPE_USER_IPCAM_GET_VIDEOMODE_REQ` | 0x0372 | Client → Server | Get current video mode |
| `IOTYPE_USER_IPCAM_GET_VIDEOMODE_RESP` | 0x0373 | Server → Client | Get video mode response |

### 2.12 Storage

| Constant | Hex | Direction | Description |
|----------|-----|-----------|-------------|
| `IOTYPE_USER_IPCAM_FORMATEXTSTORAGE_REQ` | 0x0380 | Client → Server | Format external storage (SD card, etc.) |
| `IOTYPE_USER_IPCAM_FORMATEXTSTORAGE_RESP` | 0x0381 | Server → Client | Format response |

### 2.13 Event Configuration

| Constant | Hex | Direction | Description |
|----------|-----|-----------|-------------|
| `IOTYPE_USER_IPCAM_GET_EVENTCONFIG_REQ` | 0x0400 | Client → Server | Get event detection configuration |
| `IOTYPE_USER_IPCAM_GET_EVENTCONFIG_RESP` | 0x0401 | Server → Client | Event config response |
| `IOTYPE_USER_IPCAM_SET_EVENTCONFIG_REQ` | 0x0402 | Client → Server | Set event detection configuration |
| `IOTYPE_USER_IPCAM_SET_EVENTCONFIG_RESP` | 0x0403 | Server → Client | Set event config response |

### 2.14 PTZ Control

| Constant | Hex | Direction | Description |
|----------|-----|-----------|-------------|
| `IOTYPE_USER_IPCAM_PTZ_COMMAND` | 0x1001 | Client → Server | Send PTZ command (pan, tilt, zoom, focus, iris) |

**PTZ Command Values (`ENUM_PTZCMD`):**

| Value | Command | Description |
|-------|---------|-------------|
| 0 | `ENUM_PTZCMD_STOP` | Stop PTZ movement |
| 1 | `ENUM_PTZCMD_UP` | Tilt up |
| 2 | `ENUM_PTZCMD_DOWN` | Tilt down |
| 3 | `ENUM_PTZCMD_LEFT` | Pan left |
| 4 | `ENUM_PTZCMD_RIGHT` | Pan right |
| 5 | `ENUM_PTZCMD_HOME` | Return to home/center position |
| 6 | `ENUM_PTZCMD_ZOOM_IN` | Zoom in |
| 7 | `ENUM_PTZCMD_ZOOM_OUT` | Zoom out |
| 8 | `ENUM_PTZCMD_FOCUS_NEAR` | Focus near |
| 9 | `ENUM_PTZCMD_FOCUS_FAR` | Focus far |
| 10 | `ENUM_PTZCMD_IRIS_OPEN` | Open iris aperture |
| 11 | `ENUM_PTZCMD_IRIS_CLOSE` | Close iris aperture |

### 2.15 Event Reporting

| Constant | Hex | Direction | Description |
|----------|-----|-----------|-------------|
| `IOTYPE_USER_IPCAM_EVENT_REPORT` | 0x1FFF | Server → Client | Asynchronous event report (motion, alarm, etc.) |

### 2.16 Audio Output Format

| Constant | Hex | Direction | Description |
|----------|-----|-----------|-------------|
| `IOTYPE_USER_IPCAM_GETAUDIOOUTFORMAT_REQ` | 0x32A | Client → Server | Query audio output format |
| `IOTYPE_USER_IPCAM_GETAUDIOOUTFORMAT_RESP` | 0x32B | Server → Client | Audio output format response |

### 2.17 First I-Frame

| Constant | Hex | Direction | Description |
|----------|-----|-----------|-------------|
| `IOTYPE_USER_IPCAM_RECEIVE_FIRST_IFRAME` | 0x1002 | Client → Server | Request immediate I-frame (key frame) |

### 2.18 Flow Info

| Constant | Hex | Direction | Description |
|----------|-----|-----------|-------------|
| `IOTYPE_USER_IPCAM_GET_FLOWINFO_REQ` | 0x390 | Client → Server | Get network flow/bandwidth info |

### 2.19 Timezone

| Constant | Hex | Direction | Description |
|----------|-----|-----------|-------------|
| `IOTYPE_USER_IPCAM_GET_TIMEZONE_REQ` | 0x3A0 | Client → Server | Get device timezone |
| `IOTYPE_USER_IPCAM_GET_TIMEZONE_RESP` | 0x3A1 | Server → Client | Timezone response |
| `IOTYPE_USER_IPCAM_SET_TIMEZONE_REQ` | 0x3B0 | Client → Server | Set device timezone |
| `IOTYPE_USER_IPCAM_SET_TIMEZONE_RESP` | 0x3B1 | Server → Client | Set timezone response |

### 2.20 Inner/System IO Types

| Constant | Hex | Direction | Description |
|----------|-----|-----------|-------------|
| `IOTYPE_INNER_SND_DATA_DELAY` | 0xFF | System | Sender data delay notification (internal) |

### 2.21 User-Defined IO Types

| Constant | Hex | Description |
|----------|-----|-------------|
| `IOTYPE_USER_DEFINED_START` | 0x100 | Starting value for manufacturer-defined IO types |

---

## 3. AV IO Control Usage Pattern

### Client Sends Command to Server

```c
// Example: Request motion detection status
unsigned char req = 0x01; // Enable
int ret = avSendIOCtrl(
    avChannelID,
    IOTYPE_USER_IPCAM_GETMOTIONDETECT_REQ,
    &req,
    sizeof(req),
    5000  // 5 second timeout
);
if (ret != AV_ER_NoERROR) {
    // Handle error (e.g., AV_ER_TIMEOUT, AV_ER_SESSION_CLOSE_BY_REMOTE)
}
```

### Server Receives Command from Client

```c
unsigned int uiIOType = 0;
unsigned char buf[256];
unsigned int bufLen = sizeof(buf);
int ret = avRecvIOCtrl(
    avChannelID,
    &uiIOType,
    buf,
    &bufLen,
    5000
);
if (ret == AV_ER_NoERROR) {
    switch (uiIOType) {
        case IOTYPE_USER_IPCAM_PTZ_COMMAND:
            // Handle PTZ command
            break;
        case IOTYPE_USER_IPCAM_SETMOTIONDETECT_REQ:
            // Handle motion detection config
            break;
        // ... handle other IO types
    }
}
```

---

## 4. Source Files

| File | Purpose |
|------|---------|
| `UserManual/AVModule/ServiceType/index.htm` | Original AV service type bit definitions |
| `UserManual/AVModule/AVIOControl/index.htm` | Original AV IO control message types |
| `Include/AVAPIs.h` | AV IO control enum and API declarations |
| `docs-ai/02-flowcharts.md` | AV IO control flow diagram |
| `docs-ai/05-api-reference-av.md` | Complete AV API reference |