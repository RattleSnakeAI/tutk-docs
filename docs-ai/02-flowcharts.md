# TUTK IOTC Platform — Connection Flowcharts & State Machines

**SDK Version:** 14W42P1_RC3  
**Source:** `UserManual/FlowChart/index.htm`

---

## 1. Overview

This document translates the legacy HTML flowcharts into machine-readable Mermaid sequence diagrams and step-by-step connection sequences. Each flow references the actual API functions from `IOTCAPIs.h`, `RDTAPIs.h`, and `AVAPIs.h`.

---

## 2. IOTC Data Transfer — Device Side

### 2.1 Device Sends Data to a Client

```mermaid
sequenceDiagram
    participant Dev as Device
    participant Srv as Server
    participant Cli as Client

    Dev->>Srv: IOTC_Initialize() / IOTC_Initialize2()
    Dev->>Srv: IOTC_Login()
    Dev->>Dev: Wait for client connection request
    Cli->>Srv: IOTC_Connect_ByUID(device_UID)
    Srv->>Dev: Connection request notification
    Dev->>Srv: IOTC_Accept()
    Dev-->>Cli: Session established (SID)
    Dev->>Cli: IOTC_SessionRead() / IOTC_Write()
    Cli->>Dev: IOTC_SessionRead() / IOTC_Write()
```

**Step-by-step:**
1. Device calls `IOTC_Initialize()` or `IOTC_Initialize2()` to initialize the IOTC module.
2. Device calls `IOTC_Login()` to register with a server.
3. Device waits for incoming connection requests from clients.
4. Client calls `IOTC_Connect_ByUID()` with the device's UID.
5. Server notifies the device of the connection request.
6. Device calls `IOTC_Accept()` to accept the connection.
7. Session is established — both sides get a Session ID (SID).
8. Data transfer via `IOTC_SessionRead()` and `IOTC_Write()`.

---

### 2.2 Device Sends Two Types of Data Simultaneously

```mermaid
sequenceDiagram
    participant Dev as Device
    participant Cli as Client

    Dev->>Cli: IOTC_Write(session1, channel1, data_type_1)
    Dev->>Cli: IOTC_Write(session1, channel2, data_type_2)
    Cli->>Dev: IOTC_SessionRead(session1, channel1)
    Cli->>Dev: IOTC_SessionRead(session1, channel2)
```

**Key concept:** A single IOTC session supports multiple channels. Use different channel IDs to multiplex different data types over one connection.

---

## 3. IOTC Data Transfer — Client Side

### 3.1 Client Connects to Device

```mermaid
sequenceDiagram
    participant Cli as Client
    participant Mast as Master
    participant Srv as Server
    participant Dev as Device

    Cli->>Mast: Request server list for VPG
    Mast-->>Cli: Return list of matching servers
    Cli->>Srv: Connect to server
    Cli->>Srv: IOTC_Connect_ByUID(device_UID)
    Srv->>Dev: Notify connection request
    Dev->>Srv: IOTC_Accept()
    Srv-->>Cli: Session established
    Cli<-->>Dev: Bidirectional data via IOTC_Write / IOTC_SessionRead
```

**Step-by-step:**
1. Client requests a server list from the Master for a specific VPG.
2. Master returns matching servers.
3. Client connects to one of the servers.
4. Client calls `IOTC_Connect_ByUID()` with the target device's UID.
5. Server notifies the device.
6. Device accepts with `IOTC_Accept()`.
7. Session established; bidirectional communication begins.

---

## 4. RDT Data Transfer

### 4.1 RDT Server Side Flow

```mermaid
sequenceDiagram
    participant Dev as RDT Server (Device)
    participant Srv as Server
    participant Cli as RDT Client

    Dev->>Srv: IOTC_Initialize()
    Dev->>Srv: RDT_Initialize()  (after IOTC init)
    Dev->>Srv: IOTC_Login()
    Dev->>Dev: Wait for client
    Cli->>Srv: IOTC_Connect_ByUID(dev_UID)
    Srv->>Dev: Notify connection
    Dev->>Srv: IOTC_Accept()
    Dev->>Srv: RDT_Create(sid, timeout, channel_id)
    Dev-->>Cli: RDT channel established
    Dev<-->>Cli: RDT_Read() / RDT_Write()
```

**Step-by-step:**
1. Initialize IOTC module (`IOTC_Initialize()` / `IOTC_Initialize2()`).
2. Initialize RDT module (`RDT_Initialize()`).
3. Login to server (`IOTC_Login()`).
4. Wait for client connection request.
5. Client connects via `IOTC_Connect_ByUID()`.
6. Device accepts (`IOTC_Accept()`).
7. Create RDT channel: `RDT_Create(nIOTCSessionID, nTimeout, nIOTCChannelID)`.
8. Transfer data: `RDT_Read()` / `RDT_Write()`.

---

### 4.2 RDT Client Side Flow

```mermaid
sequenceDiagram
    participant Cli as RDT Client
    participant Mast as Master
    participant Srv as Server
    participant Dev as RDT Server (Device)

    Cli->>Mast: Request server list (VPG)
    Mast-->>Cli: Server list
    Cli->>Srv: IOTC_Initialize()
    Cli->>Srv: IOTC_Connect_ByUID(dev_UID)
    Srv->>Dev: Notify connection
    Dev->>Srv: IOTC_Accept()
    Cli->>Srv: RDT_Create(sid, timeout, channel_id)
    Cli<-->>Dev: RDT_Read() / RDT_Write()
```

---

## 5. AV Data Transfer

### 5.1 AV Server Side Flow

```mermaid
sequenceDiagram
    participant Dev as AV Server (Device)
    participant Srv as Server
    participant Cli as AV Client

    Dev->>Srv: IOTC_Initialize()
    Dev->>Srv: avInitialize()
    Dev->>Srv: IOTC_Login()
    Dev->>Dev: Wait for client
    Cli->>Srv: IOTC_Connect_ByUID(dev_UID)
    Srv->>Dev: Notify connection
    Dev->>Srv: IOTC_Accept()
    Dev->>Srv: avServStart(sid, acct, pwd, timeout, servType, channel)
    Dev-->>Cli: AV server started (AV channel ID)
    Dev->>Cli: avSendFrameData(avChannelID, frameData, size, frameInfo, infoSize)
```

**Step-by-step:**
1. `IOTC_Initialize()` / `IOTC_Initialize2()`
2. `avInitialize(nMaxChannelNum)`
3. `IOTC_Login()`
4. Wait for client connection
5. Client connects via `IOTC_Connect_ByUID()`
6. `IOTC_Accept()`
7. `avServStart()` or `avServStart2()` / `avServStart3()` — blocking call
8. Stream video/audio via `avSendFrameData()`

---

### 5.2 AV Client Side Flow

```mermaid
sequenceDiagram
    participant Cli as AV Client
    participant Mast as Master
    participant Srv as Server
    participant Dev as AV Server (Device)

    Cli->>Mast: Request server list (VPG)
    Mast-->>Cli: Server list
    Cli->>Srv: IOTC_Initialize()
    Cli->>Srv: avInitialize()
    Cli->>Srv: IOTC_Connect_ByUID(dev_UID)
    Srv->>Dev: Notify connection
    Dev->>Srv: IOTC_Accept()
    Cli->>Srv: avClientStart(sid, acct, pwd, timeout, channel)
    Cli<-->>Dev: avRecvFrameData() receives video/audio
```

**Step-by-step:**
1. Request server list from Master.
2. `IOTC_Initialize()` / `IOTC_Initialize2()`
3. `avInitialize(nMaxChannelNum)`
4. `IOTC_Connect_ByUID(dev_UID)`
5. `IOTC_Accept()` (on device side)
6. `avClientStart()` — blocking until server accepts or timeout
7. Receive frames via `avRecvFrameData()`

---

## 6. AV IO Control Flow

```mermaid
sequenceDiagram
    participant Cli as AV Client
    participant Dev as AV Server (Device)

    Cli->>Dev: avSendIOCtrl(avChannelID, IOCtrlType, payload, payloadLen, timeout)
    Dev->>Cli: avSendIOCtrl response / IOTYPE_USER_IPCAM_* event
    Cli->>Dev: avRecvIOCtrl(avChannelID, IOCtrlType, payload, payloadLen, timeout)
```

**Common IO Control Types:**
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

---

## 7. Source Files

| File | Purpose |
|------|---------|
| `UserManual/FlowChart/index.htm` | Original HTML flowchart documentation |
| `Include/IOTCAPIs.h` | IOTC API function declarations |
| `Include/RDTAPIs.h` | RDT API function declarations |
| `Include/AVAPIs.h` | AV API function declarations |
| `Include/P2PTunnelAPIs.h` | P2P Tunnel API declarations |