# TUTK IOTC Platform — RDT API Reference

**SDK Version:** 14W42P1_RC3  
**Source:** `Include/RDTAPIs.h`  
**Dependency:** IOTC module must be initialized before RDT

---

## 1. Overview

The RDT (Reliable Data Transfer) module is built on top of IOTC channels. It provides reliable bidirectional data transfer between RDT servers (devices) and RDT clients. An RDT channel is associated with an IOTC session and channel ID.

**Initialization order:**
```
IOTC_Initialize() → RDT_Initialize()
```

**Deinitialization order:**
```
RDT_DeInitialize() → IOTC_DeInitialize()
```

---

## 2. Module Initialization & Deinitialization

### `RDT_Initialize`

```c
RDTAPI_API int RDT_Initialize(void);
```

| Field | Value |
|-------|-------|
| Description | Initialize the RDT module. Must be called after `IOTC_Initialize()`. |
| Return | `RDT_ER_NoERROR` (0) on success, negative error code on failure |

### `RDT_DeInitialize`

```c
RDTAPI_API int RDT_DeInitialize(void);
```

| Field | Value |
|-------|-------|
| Description | Deinitialize the RDT module. Close all RDT channels first. |
| Return | `RDT_ER_NoERROR` (0) on success, negative error code on failure |

---

## 3. Channel Creation

### `RDT_Create`

```c
RDTAPI_API int RDT_Create(int nIOTCSessionID, int nTimeout, unsigned char nIOTCChannelID);
```

| Field | Value |
|-------|-------|
| Description | Create an RDT channel on top of an existing IOTC session. |
| Parameters | `nIOTCSessionID` — Active IOTC session ID<br>`nTimeout` — Timeout in seconds<br>`nIOTCChannelID` — IOTC channel ID (0-255) |
| Return | RDT channel ID (positive) on success, negative error code on failure |

---

## 4. Channel Destruction

### `RDT_Destroy`

```c
RDTAPI_API int RDT_Destroy(int nRDTChannelID);
```

| Field | Value |
|-------|-------|
| Description | Destroy an RDT channel and release all associated resources. |
| Parameters | `nRDTChannelID` — RDT channel ID returned by `RDT_Create()` |
| Return | `RDT_ER_NoERROR` (0) on success, negative error code on failure |

---

## 5. Data Transfer

### `RDT_Read`

```c
RDTAPI_API int RDT_Read(int nRDTChannelID, unsigned char *pBuf, unsigned int nBufSize, int nTimeout);
```

| Field | Value |
|-------|-------|
| Description | Read data from an RDT channel. Blocking call. |
| Parameters | `nRDTChannelID` — RDT channel ID<br>`pBuf` — Output buffer<br>`nBufSize` — Buffer size in bytes<br>`nTimeout` — Timeout in milliseconds |
| Return | Number of bytes read (positive) on success, negative error code on failure |

### `RDT_Write`

```c
RDTAPI_API int RDT_Write(int nRDTChannelID, const unsigned char *pBuf, unsigned int nBufSize);
```

| Field | Value |
|-------|-------|
| Description | Write data to an RDT channel. Non-blocking call. |
| Parameters | `nRDTChannelID` — RDT channel ID<br>`pBuf` — Data buffer<br>`nBufSize` — Data size in bytes |
| Return | `RDT_ER_NoERROR` (0) on success, negative error code on failure |

---

## 6. Status

### `RDT_GetStatus`

```c
RDTAPI_API int RDT_GetStatus(int nRDTChannelID, st_RDT_Status *pStatus);
```

| Field | Value |
|-------|-------|
| Description | Get the current status of an RDT channel. |
| Parameters | `nRDTChannelID` — RDT channel ID<br>`pStatus` — Pointer to `st_RDT_Status` output struct |
| Return | `RDT_ER_NoERROR` (0) on success, negative error code on failure |

**Struct: `st_RDT_Status`**

| Field | Type | Description |
|-------|------|-------------|
| `nSendBufSize` | `unsigned int` | Send buffer size in bytes |
| `nRecvBufSize` | `unsigned int` | Receive buffer size in bytes |
| `nUnackCount` | `unsigned int` | Number of unacknowledged packets |
| `nTimeoutCount` | `unsigned int` | Number of timeout events |
| `nRetryCount` | `unsigned int` | Number of retry attempts |
| `nStatus` | `int` | Channel status code |

---

## 7. Version

### `RDT_GetRDTApiVer`

```c
RDTAPI_API int RDT_GetRDTApiVer(void);
```

| Field | Value |
|-------|-------|
| Description | Get the RDT module version. |
| Return | Version number (e.g., 0x01020304 = 1.2.3.4) |

---

## 8. Error Codes (RDT Module)

| Error Name | Value | Meaning | Agent Recovery Action |
|------------|-------|---------|----------------------|
| `RDT_ER_NoERROR` | 0 | No error | None |
| `RDT_ER_InvalidChannelID` | -10000 | Invalid RDT channel ID | Verify channel handle |
| `RDT_ER_NotInitialized` | -10001 | RDT module not initialized | Call `RDT_Initialize()` first |
| `RDT_ER_ChannelExceed` | -10002 | Max RDT channels exceeded | Close unused channels |
| `RDT_ER_ChannelCloseByRemote` | -10003 | Channel closed by remote peer | Handle disconnect, reconnect |
| `RDT_ER_Timeout` | -10004 | Operation timed out | Retry with longer timeout |
| `RDT_ER_SendFail` | -10005 | Send failed | Check connection, retry |
| `RDT_ER_RecvFail` | -10006 | Receive failed | Check connection, retry |
| `RDT_ER_InvalidParameter` | -10007 | Invalid parameter | Validate all inputs |
| `RDT_ER_MemoryFail` | -10008 | Memory allocation failed | Free memory, retry |
| `RDT_ER_ChannelCloseByApp` | -10009 | Channel closed by application | Application-initiated close |
| `RDT_ER_NoPermission` | -10010 | No permission | Check access rights |
| `RDT_ER_ChannelCloseBySession` | -10011 | Channel closed due to session close | Recreate RDT channel |
| `RDT_ER_ConnectFail` | -10012 | Connection failed | Check network/firewall |
| `RDT_ER_InvalidSessionID` | -10013 | Invalid IOTC session ID | Verify session handle |
| `RDT_ER_NetworkError` | -10014 | Network error | Check network connectivity |
| `RDT_ER_UnknownError` | -10015 | Unknown error | Check logs, contact support |
| `RDT_ER_InvalidState` | -10016 | Invalid channel state | Check channel lifecycle |

---

## 9. Connection Flow (RDT)

```
IOTC_Initialize()
    ↓
RDT_Initialize()
    ↓
IOTC_Login()              (Device side: register with server)
IOTC_Connect_ByUID()      (Client side: connect to device by UID)
IOTC_Accept()             (Device side: accept client connection)
    ↓
RDT_Create(sessionID, timeout, channelID)   → RDT channel established
    ↓
RDT_Write() / RDT_Read()    → Bidirectional data transfer
    ↓
RDT_Destroy(channelID)      → Clean up RDT channel
RDT_DeInitialize()
IOTC_DeInitialize()
```

---

## 10. Source Files

| File | Purpose |
|------|---------|
| `Include/RDTAPIs.h` | Complete RDT API header |
| `docs-ai/02-flowcharts.md` | RDT connection flow diagrams |
| `docs-ai/01-concepts.md` | Architecture and module dependencies |