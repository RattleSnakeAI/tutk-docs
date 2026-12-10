# TUTK IOTC Platform — AV API Reference

**SDK Version:** 14W42P1_RC3  
**Source:** `Include/AVAPIs.h`  
**Dependency:** IOTC module must be initialized before AV

---

## 1. Overview

The AV (Audio/Video) module is built on top of IOTC channels. It provides unidirectional streaming of audio/video from AV servers to AV clients. Multiple AV channels can operate over separate IOTC sessions.

**Initialization order:**
```
IOTC_Initialize() → avInitialize()
```

**Deinitialization order:**
```
avDeInitialize() → IOTC_DeInitialize()
```

---

## 2. Callbacks

### `authFn`

```c
typedef int (_stdcall *authFn)(char *szViewAccount, char *szViewPassword);
```

| Field | Value |
|-------|-------|
| Description | Authentication callback used by AV servers (`avServStart2`, `avServStart3`). Called when an AV client attempts to connect. |
| Parameters | `szViewAccount` — View account provided by client<br>`szViewPassword` — View password provided by client |
| Return | Non-zero if authentication passes, 0 if fails |

---

## 3. Enums

### `AVIOCtrlType`

| Constant | Hex Value | Description |
|----------|-----------|-------------|
| `IOTYPE_USER_IPCAM_SPEAKERSTOP` | 0x351 | Stop speaker |
| `IOTYPE_USER_IPCAM_SETSTREAMCTRL_REQ` | 0x0320 | Set stream control request |
| `IOTYPE_USER_IPCAM_SETSTREAMCTRL_RESP` | 0x0321 | Set stream control response |
| `IOTYPE_USER_IPCAM_GETSTREAMCTRL_REQ` | 0x0322 | Get stream control request |
| `IOTYPE_USER_IPCAM_GETSTREAMCTRL_RESP` | 0x0323 | Get stream control response |
| `IOTYPE_USER_IPCAM_SETMOTIONDETECT_REQ` | 0x0324 | Set motion detect request |
| `IOTYPE_USER_IPCAM_SETMOTIONDETECT_RESP` | 0x0325 | Set motion detect response |
| `IOTYPE_USER_IPCAM_GETMOTIONDETECT_REQ` | 0x0326 | Get motion detect request |
| `IOTYPE_USER_IPCAM_GETMOTIONDETECT_RESP` | 0x0327 | Get motion detect response |
| `IOTYPE_USER_IPCAM_GETSUPPORTSTREAM_REQ` | 0x0328 | Get supported stream request |
| `IOTYPE_USER_IPCAM_GETSUPPORTSTREAM_RESP` | 0x0329 | Get supported stream response |
| `IOTYPE_USER_IPCAM_DEVINFO_REQ` | 0x0330 | Device info request |
| `IOTYPE_USER_IPCAM_DEVINFO_RESP` | 0x0331 | Device info response |
| `IOTYPE_USER_IPCAM_SETPASSWORD_REQ` | 0x0332 | Set password request |
| `IOTYPE_USER_IPCAM_SETPASSWORD_RESP` | 0x0333 | Set password response |
| `IOTYPE_USER_IPCAM_LISTWIFIAP_REQ` | 0x0340 | List WiFi AP request |
| `IOTYPE_USER_IPCAM_LISTWIFIAP_RESP` | 0x0341 | List WiFi AP response |
| `IOTYPE_USER_IPCAM_SETWIFI_REQ` | 0x0342 | Set WiFi request |
| `IOTYPE_USER_IPCAM_SETWIFI_REQ2` | 0x0346 | Set WiFi request v2 |
| `IOTYPE_USER_IPCAM_SETWIFI_RESP` | 0x0343 | Set WiFi response |
| `IOTYPE_USER_IPCAM_GETWIFI_REQ` | 0x0344 | Get WiFi request |
| `IOTYPE_USER_IPCAM_GETWIFI_RESP` | 0x0345 | Get WiFi response |
| `IOTYPE_USER_IPCAM_GETWIFI_RESP2` | 0x0347 | Get WiFi response v2 |
| `IOTYPE_USER_IPCAM_SETRECORD_REQ` | 0x0310 | Set record request |
| `IOTYPE_USER_IPCAM_SETRECORD_RESP` | 0x0311 | Set record response |
| `IOTYPE_USER_IPCAM_GETRECORD_REQ` | 0x0312 | Get record request |
| `IOTYPE_USER_IPCAM_GETRECORD_RESP` | 0x0313 | Get record response |
| `IOTYPE_USER_IPCAM_SETRCD_DURATION_REQ` | 0x0314 | Set record duration request |
| `IOTYPE_USER_IPCAM_SETRCD_DURATION_RESP` | 0x0315 | Set record duration response |
| `IOTYPE_USER_IPCAM_GETRCD_DURATION_REQ` | 0x0316 | Get record duration request |
| `IOTYPE_USER_IPCAM_GETRCD_DURATION_RESP` | 0x0317 | Get record duration response |
| `IOTYPE_USER_IPCAM_LISTEVENT_REQ` | 0x0318 | List event request |
| `IOTYPE_USER_IPCAM_LISTEVENT_RESP` | 0x0319 | List event response |
| `IOTYPE_USER_IPCAM_RECORD_PLAYCONTROL` | 0x031A | Record play control |
| `IOTYPE_USER_IPCAM_RECORD_PLAYCONTROL_RESP` | 0x031B | Record play control response |
| `IOTYPE_USER_IPCAM_SET_ENVIRONMENT_REQ` | 0x0360 | Set environment request |
| `IOTYPE_USER_IPCAM_SET_ENVIRONMENT_RESP` | 0x0361 | Set environment response |
| `IOTYPE_USER_IPCAM_GET_ENVIRONMENT_REQ` | 0x0362 | Get environment request |
| `IOTYPE_USER_IPCAM_GET_ENVIRONMENT_RESP` | 0x0363 | Get environment response |
| `IOTYPE_USER_IPCAM_SET_VIDEOMODE_REQ` | 0x0370 | Set video mode request |
| `IOTYPE_USER_IPCAM_SET_VIDEOMODE_RESP` | 0x0371 | Set video mode response |
| `IOTYPE_USER_IPCAM_GET_VIDEOMODE_REQ` | 0x0372 | Get video mode request |
| `IOTYPE_USER_IPCAM_GET_VIDEOMODE_RESP` | 0x0373 | Get video mode response |
| `IOTYPE_USER_IPCAM_FORMATEXTSTORAGE_REQ` | 0x0380 | Format external storage request |
| `IOTYPE_USER_IPCAM_FORMATEXTSTORAGE_RESP` | 0x0381 | Format external storage response |
| `IOTYPE_USER_IPCAM_GET_EVENTCONFIG_REQ` | 0x0400 | Get event config request |
| `IOTYPE_USER_IPCAM_GET_EVENTCONFIG_RESP` | 0x0401 | Get event config response |
| `IOTYPE_USER_IPCAM_SET_EVENTCONFIG_REQ` | 0x0402 | Set event config request |
| `IOTYPE_USER_IPCAM_SET_EVENTCONFIG_RESP` | 0x0403 | Set event config response |
| `IOTYPE_USER_IPCAM_PTZ_COMMAND` | 0x1001 | PTZ command |
| `IOTYPE_USER_IPCAM_EVENT_REPORT` | 0x1FFF | Event report |
| `IOTYPE_USER_IPCAM_GETAUDIOOUTFORMAT_REQ` | 0x32A | Get audio output format request |
| `IOTYPE_USER_IPCAM_GETAUDIOOUTFORMAT_RESP` | 0x32B | Get audio output format response |
| `IOTYPE_USER_IPCAM_RECEIVE_FIRST_IFRAME` | 0x1002 | Receive first I-frame |
| `IOTYPE_USER_IPCAM_GET_FLOWINFO_REQ` | 0x390 | Get flow info request |
| `IOTYPE_USER_IPCAM_GET_TIMEZONE_REQ` | 0x3A0 | Get timezone request |
| `IOTYPE_USER_IPCAM_GET_TIMEZONE_RESP` | 0x3A1 | Get timezone response |
| `IOTYPE_USER_IPCAM_SET_TIMEZONE_REQ` | 0x3B0 | Set timezone request |
| `IOTYPE_USER_IPCAM_SET_TIMEZONE_RESP` | 0x3B1 | Set timezone response |
| `IOTYPE_INNER_SND_DATA_DELAY` | 0xFF | Inner: sender data delay notification |
| `IOTYPE_USER_DEFINED_START` | 0x100 | Start of user-defined IO types |

### `AV_RESET_TARGET`

| Value | Name | Description |
|-------|------|-------------|
| 0 | `RESET_VIDEO` | Reset video buffer |
| 1 | `RESET_AUDIO` | Reset audio buffer |
| 2 | `RESET_ALL` | Reset both video and audio buffers |

### `ENUM_CODECID`

| Value | Name | Description |
|-------|------|-------------|
| 0 | `ENUM_CODECID_H264` | H.264 video codec |
| 1 | `ENUM_CODECID_MJPEG` | MJPEG video codec |
| 2 | `ENUM_CODECID_MPEG4` | MPEG-4 video codec |
| 3 | `ENUM_CODECID_H265` | H.265/HEVC video codec |
| 4 | `ENUM_CODECID_AAC` | AAC audio codec |
| 5 | `ENUM_CODECID_G711A` | G.711 A-law audio codec |
| 6 | `ENUM_CODECID_G711U` | G.711 U-law audio codec |
| 7 | `ENUM_CODECID_G726` | G.726 audio codec |
| 8 | `ENUM_CODECID_ADPCM` | ADPCM audio codec |
| 9 | `ENUM_CODECID_SPEEX` | Speex audio codec |
| 10 | `ENUM_CODECID_OPUS` | Opus audio codec |
| 11 | `ENUM_CODECID_PCM` | PCM audio codec |

### `ENUM_PTZCMD`

| Value | Name | Description |
|-------|------|-------------|
| 0 | `ENUM_PTZCMD_STOP` | Stop PTZ movement |
| 1 | `ENUM_PTZCMD_UP` | Move up |
| 2 | `ENUM_PTZCMD_DOWN` | Move down |
| 3 | `ENUM_PTZCMD_LEFT` | Move left |
| 4 | `ENUM_PTZCMD_RIGHT` | Move right |
| 5 | `ENUM_PTZCMD_HOME` | Return to home position |
| 6 | `ENUM_PTZCMD_ZOOM_IN` | Zoom in |
| 7 | `ENUM_PTZCMD_ZOOM_OUT` | Zoom out |
| 8 | `ENUM_PTZCMD_FOCUS_NEAR` | Focus near |
| 9 | `ENUM_PTZCMD_FOCUS_FAR` | Focus far |
| 10 | `ENUM_PTZCMD_IRIS_OPEN` | Open iris |
| 11 | `ENUM_PTZCMD_IRIS_CLOSE` | Close iris |

---

## 4. Structs

### `st_FrameInfo`

| Field | Type | Description |
|-------|------|-------------|
| `dwCodec` | `unsigned int` | Codec ID (see `ENUM_CODECID`) |
| `dwWidth` | `unsigned int` | Frame width in pixels |
| `dwHeight` | `unsigned int` | Frame height in pixels |
| `dwFrameRate` | `unsigned int` | Frame rate (fps) |
| `dwBitRate` | `unsigned int` | Bit rate (bps) |
| `dwIFrameInterval` | `unsigned int` | I-frame interval |
| `dwTimeStamp` | `unsigned int` | Frame timestamp |
| `dwFrameSeq` | `unsigned int` | Frame sequence number |
| `bIsIFrame` | `unsigned char` | Is this an I-frame (key frame) |

---

## 5. Module Initialization & Deinitialization

### `avGetAVApiVer`

```c
AVAPI_API int avGetAVApiVer(void);
```

| Field | Value |
|-------|-------|
| Description | Get the AV module version. |
| Return | Version number (e.g., 0x01020304 = 1.2.3.4) |

### `avInitialize`

```c
AVAPI_API int avInitialize(int nMaxChannelNum);
```

| Field | Value |
|-------|-------|
| Description | Initialize the AV module. Must be called before any AV function. |
| Parameters | `nMaxChannelNum` — Maximum number of AV channels (min 1) |
| Return | Actual max channel count set, or negative error code |
| Error codes | `AV_ER_NO_PERMISSION` — AV module does not support Lite UID |

### `avDeInitialize`

```c
AVAPI_API int avDeInitialize(void);
```

| Field | Value |
|-------|-------|
| Description | Deinitialize the AV module. Must be called before `IOTC_DeInitialize()`. |
| Return | `AV_ER_NoERROR` on success, negative error code on failure |
| Error codes | `AV_ER_NOT_INITIALIZED` — AV module not initialized yet |

---

## 6. AV Server Functions

### `avServResetBuffer`

```c
AVAPI_API int avServResetBuffer(int avIndex, AV_RESET_TARGET eTarget, unsigned int Timeout_ms);
```

| Field | Value |
|-------|-------|
| Description | Reset the video or audio buffer of an AV server channel. |
| Parameters | `avIndex` — AV channel ID<br>`eTarget` — Reset target (`RESET_VIDEO`, `RESET_AUDIO`, `RESET_ALL`)<br>`Timeout_ms` — Timeout in ms (0 = wait forever) |
| Return | `AV_ER_NoERROR` on success, negative error code on failure |

### `avServStart`

```c
AVAPI_API int avServStart(int nIOTCSessionID, const char *cszViewAccount, const char *cszViewPassword, unsigned int nTimeout, unsigned int nServType, unsigned char nIOTCChannelID);
```

| Field | Value |
|-------|-------|
| Description | Start an AV server with predefined view account/password. Blocking call. |
| Parameters | `nIOTCSessionID` — Active IOTC session ID<br>`cszViewAccount` — Predefined view account<br>`cszViewPassword` — Predefined view password<br>`nTimeout` — Timeout in seconds (0 = wait until client connects)<br>`nServType` — User-defined service type<br>`nIOTCChannelID` — IOTC channel ID |
| Return | AV channel ID (>= 0) on success, negative error code on failure |
| Error codes | `AV_ER_INVALID_ARG`, `AV_ER_NOT_INITIALIZED`, `AV_ER_EXCEED_MAX_CHANNEL`, `AV_ER_FAIL_CREATE_THREAD`, `AV_ER_SESSION_CLOSE_BY_REMOTE`, `AV_ER_REMOTE_TIMEOUT_DISCONNECT`, `AV_ER_INVALID_SID`, `AV_ER_SERVER_EXIT`, `AV_ER_TIMEOUT`, `AV_ER_NO_PERMISSION` |
| Notes | Blocking. The IOTC channel is turned on automatically. |

### `avServStart2`

```c
AVAPI_API int avServStart2(int nIOTCSessionID, authFn pfxAuthFn, unsigned int nTimeout, unsigned int nServType, unsigned char nIOTCChannelID);
```

| Field | Value |
|-------|-------|
| Description | Start an AV server with user-defined authentication function. Blocking call. |
| Parameters | `nIOTCSessionID` — Active IOTC session ID<br>`pfxAuthFn` — Authentication callback function<br>`nTimeout` — Timeout in seconds (0 = wait until client connects)<br>`nServType` — User-defined service type<br>`nIOTCChannelID` — IOTC channel ID |
| Return | AV channel ID (>= 0) on success, negative error code on failure |
| Error codes | Same as `avServStart()` |
| Notes | Blocking. Use `avServExit()` from another thread to cancel. |

### `avServStart3`

```c
AVAPI_API int avServStart3(int nIOTCSessionID, authFn pfxAuthFn, unsigned int nTimeout, unsigned int nServType, unsigned char nIOTCChannelID, int *pnResend);
```

| Field | Value |
|-------|-------|
| Description | Start an AV server with re-send support. Blocking call. |
| Parameters | Same as `avServStart2()` plus `pnResend` — Output: re-send enabled flag |
| Return | AV channel ID (>= 0) on success, negative error code on failure |
| Error codes | Same as `avServStart()` |
| Notes | Blocking. `pnResend` indicates if re-send mechanism is enabled. |

### `avServExit`

```c
AVAPI_API void avServExit(int nIOTCSessionID, unsigned char nIOTCChannelID);
```

| Field | Value |
|-------|-------|
| Description | Exit an AV server start process from another thread. Use when `avServStart()`/`avServStart2()` is blocking. |
| Parameters | `nIOTCSessionID` — IOTC session ID<br>`nIOTCChannelID` — IOTC channel ID |
| Return | None |

### `avServStop`

```c
AVAPI_API void avServStop(int nAVChannelID);
```

| Field | Value |
|-------|-------|
| Description | Stop an AV server channel when no longer needed. |
| Parameters | `nAVChannelID` — AV channel ID to stop |
| Return | None |

### `avServSetResendSize`

```c
AVAPI_API void avServSetResendSize(int nAVChannelID, unsigned int nSize);
```

| Field | Value |
|-------|-------|
| Description | Set the re-send buffer size for an AV channel. |
| Parameters | `nAVChannelID` — AV channel ID<br>`nSize` — Buffer size in kilobytes |
| Return | None |
| Notes | Default is 256KB. Recommended: 1 second of data. |

---

## 7. AV Client Functions

### `avClientStart`

```c
AVAPI_API int avClientStart(int nIOTCSessionID, const char *cszViewAccount, const char *cszViewPassword, unsigned int nTimeout, unsigned char nIOTCChannelID);
```

| Field | Value |
|-------|-------|
| Description | Start an AV client connection to an AV server. Blocking call. |
| Parameters | `nIOTCSessionID` — Active IOTC session ID<br>`cszViewAccount` — View account<br>`cszViewPassword` — View password<br>`nTimeout` — Timeout in seconds (0 = wait until server accepts)<br>`nIOTCChannelID` — IOTC channel ID |
| Return | AV channel ID (>= 0) on success, negative error code on failure |
| Error codes | `AV_ER_INVALID_ARG`, `AV_ER_NOT_INITIALIZED`, `AV_ER_EXCEED_MAX_CHANNEL`, `AV_ER_FAIL_CREATE_THREAD`, `AV_ER_SESSION_CLOSE_BY_REMOTE`, `AV_ER_REMOTE_TIMEOUT_DISCONNECT`, `AV_ER_INVALID_SID`, `AV_ER_TIMEOUT` |
| Notes | Blocking. Returns AV channel ID when connection accepted. |

---

## 8. Data Transfer

### `avSendFrameData`

```c
AVAPI_API int avSendFrameData(int nAVChannelID, const unsigned char *pBuf, unsigned int nBufSize, const SFrameInfo *pFrameInfo, unsigned int nFrameInfoSize);
```

| Field | Value |
|-------|-------|
| Description | AV server sends frame data to an AV client. |
| Parameters | `nAVChannelID` — AV channel ID<br>`pBuf` — Frame data buffer<br>`nBufSize` — Frame data size<br>`pFrameInfo` — Frame info struct (`st_FrameInfo` or `SFrameInfo`)<br>`nFrameInfoSize` — Size of frame info struct |
| Return | `AV_ER_NoERROR` on success, negative error code on failure |
| Error codes | `AV_ER_INVALID_ARG`, `AV_ER_CLIENT_NOT_SUPPORT`, `AV_ER_SESSION_CLOSE_BY_REMOTE`, `AV_ER_REMOTE_TIMEOUT_DISCONNECT`, `AV_ER_INVALID_SID` |

### `avRecvFrameData`

```c
AVAPI_API int avRecvFrameData(int nAVChannelID, unsigned char *pBuf, unsigned int nBufSize, SFrameInfo *pFrameInfo, unsigned int *pnFrameInfoSize, int nTimeout);
```

| Field | Value |
|-------|-------|
| Description | AV client receives frame data from an AV server. Blocking call. |
| Parameters | `nAVChannelID` — AV channel ID<br>`pBuf` — Output buffer<br>`nBufSize` — Buffer size<br>`pFrameInfo` — Output frame info struct<br>`pnFrameInfoSize` — Output frame info size<br>`nTimeout` — Timeout in milliseconds |
| Return | Number of bytes received (positive) on success, negative error code on failure |
| Error codes | `AV_ER_DATA_NOREADY`, `AV_ER_INCOMPLETE_FRAME`, `AV_ER_INVALID_ARG`, `AV_ER_SESSION_CLOSE_BY_REMOTE`, `AV_ER_TIMEOUT` |

---

## 9. AV IO Control

### `avSendIOCtrl`

```c
AVAPI_API int avSendIOCtrl(int nAVChannelID, unsigned int uiIOCtrlType, const void *pIOCtrlContent, unsigned int nIOCtrlContentLen, int nTimeout);
```

| Field | Value |
|-------|-------|
| Description | Send an IO control command from AV client to AV server. |
| Parameters | `nAVChannelID` — AV channel ID<br>`uiIOCtrlType` — IO control type (see `AVIOCtrlType` enum)<br>`pIOCtrlContent` — Command payload<br>`nIOCtrlContentLen` — Payload length<br>`nTimeout` — Timeout in milliseconds |
| Return | `AV_ER_NoERROR` on success, negative error code on failure |

### `avRecvIOCtrl`

```c
AVAPI_API int avRecvIOCtrl(int nAVChannelID, unsigned int *pUIOType, void *pIOCtrlContent, unsigned int *pnIOCtrlContentLen, int nTimeout);
```

| Field | Value |
|-------|-------|
| Description | Receive an IO control command on AV server from AV client. Blocking call. |
| Parameters | `nAVChannelID` — AV channel ID<br>`pUIOType` — Output IO control type<br>`pIOCtrlContent` — Output command payload<br>`pnIOCtrlContentLen` — Output payload length<br>`nTimeout` — Timeout in milliseconds |
| Return | `AV_ER_NoERROR` on success, negative error code on failure |

---

## 10. Error Codes (AV Module)

| Error Name | Value | Meaning | Agent Recovery Action |
|------------|-------|---------|----------------------|
| `AV_ER_NoERROR` | 0 | No error | None |
| `AV_ER_INVALID_ARG` | -20000 | Invalid argument | Validate all function parameters |
| `AV_ER_NOT_INITIALIZED` | -20001 | AV module not initialized | Call `avInitialize()` first |
| `AV_ER_EXCEED_MAX_CHANNEL` | -20002 | Max AV channels exceeded | Close unused AV channels |
| `AV_ER_FAIL_CREATE_THREAD` | -20003 | Failed to create thread | Check system resources |
| `AV_ER_SESSION_CLOSE_BY_REMOTE` | -20004 | Remote closed the session | Handle disconnect, reconnect |
| `AV_ER_REMOTE_TIMEOUT_DISCONNECT` | -20005 | Remote timeout disconnect | Reconnect |
| `AV_ER_INVALID_SID` | -20006 | Invalid session ID | Verify session handle |
| `AV_ER_SERVER_EXIT` | -20007 | Server exited via `avServExit()` | Restart AV server |
| `AV_ER_TIMEOUT` | -20008 | Operation timed out | Retry with longer timeout |
| `AV_ER_NO_PERMISSION` | -20009 | No permission (Lite UID) | Check license/UID type |
| `AV_ER_CLIENT_NOT_SUPPORT` | -20010 | Client does not support function | Check client SDK version |
| `AV_ER_DATA_NOREADY` | -20011 | No data ready to read | Poll again or use timeout |
| `AV_ER_INCOMPLETE_FRAME` | -20012 | Incomplete frame received | Retry read |
| `AV_ER_ChannelCloseByRemote` | -20013 | Channel closed by remote | Reopen channel |
| `AV_ER_ChannelCloseByApp` | -20014 | Channel closed by application | Application-initiated close |
| `AV_ER_UnknownError` | -20015 | Unknown error | Check logs, contact support |
| `AV_ER_ConnectFail` | -20016 | Connection failed | Check network/firewall |
| `AV_ER_InvalidChannelID` | -20017 | Invalid AV channel ID | Verify channel handle |
| `AV_ER_NetworkError` | -20018 | Network error | Check network connectivity |
| `AV_ER_BufferOverflow` | -20019 | Buffer overflow | Increase buffer size |
| `AV_ER_NotSupported` | -20020 | Feature not supported | Check SDK version |
| `AV_ER_AlreadyInitialized` | -20021 | Already initialized | Skip re-init |
| `AV_ER_InvalidPassword` | -20022 | Invalid password | Check credentials |
| `AV_ER_UnknownError2` | -20023 | Unknown error | Check logs |
| `AV_ER_UnknownError3` | -20024 | Unknown error | Check logs |

---

## 11. Connection Flow (AV Server)

```
IOTC_Initialize()
    ↓
avInitialize(nMaxChannelNum)
    ↓
IOTC_Login()                          (Device registers with server)
    ↓
Client: IOTC_Connect_ByUID(dev_UID)   (Client initiates connection)
Server: IOTC_Accept()                 (Device accepts)
    ↓
avServStart(sid, acct, pwd, timeout, servType, channelID)   → Blocking, returns AV channel ID
    ↓
avSendFrameData(avChannelID, frameData, size, frameInfo, infoSize)   → Stream video/audio
    ↓
avServStop(avChannelID)               → Stop when done
    ↓
avDeInitialize()
IOTC_DeInitialize()
```

---

## 12. Connection Flow (AV Client)

```
Request server list from Master (VPG)
    ↓
IOTC_Initialize()
    ↓
avInitialize(nMaxChannelNum)
    ↓
IOTC_Connect_ByUID(dev_UID)           → Connect to device
Server: IOTC_Accept()
    ↓
avClientStart(sid, acct, pwd, timeout, channelID)   → Blocking, returns AV channel ID
    ↓
avRecvFrameData(avChannelID, buf, size, frameInfo, &infoSize, timeout)   → Receive video/audio
    ↓
avSendIOCtrl(avChannelID, IO_TYPE, payload, len, timeout)   → Send control commands
    ↓
avDeInitialize()
IOTC_DeInitialize()
```

---

## 13. Source Files

| File | Purpose |
|------|---------|
| `Include/AVAPIs.h` | Complete AV API header with all declarations |
| `docs-ai/02-flowcharts.md` | AV connection flow diagrams |
| `docs-ai/01-concepts.md` | Architecture and module dependencies |
| `docs-ai/06-av-service-types-and-iocontrol.md` | AV service types and IO control details |