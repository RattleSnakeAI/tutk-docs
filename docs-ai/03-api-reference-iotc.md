# TUTK IOTC Platform — IOTC API Reference

**SDK Version:** 14W42P1_RC3  
**Source:** `Include/IOTCAPIs.h`  
**Cross-reference:** `UserManual/APIRefGuide/`

---

## 1. Module Initialization & Deinitialization

### `IOTC_Initialize`

```c
IOTCAPI_API int IOTC_Initialize(void);
```

| Field | Value |
|-------|-------|
| Description | Initialize the IOTC module. Must be called before any other IOTC function. |
| Return | `IOTC_ER_NoERROR` (0) on success, negative error code on failure |
| Notes | Call once per process |

### `IOTC_Initialize2`

```c
IOTCAPI_API int IOTC_Initialize2(const char *pszLocalIP, unsigned short usLocalPort);
```

| Field | Value |
|-------|-------|
| Description | Initialize the IOTC module with a specific local IP and port. |
| Parameters | `pszLocalIP` — Local IP address to bind to<br>`usLocalPort` — Local port to bind to |
| Return | `IOTC_ER_NoERROR` (0) on success, negative error code on failure |
| Notes | Use when you need to specify a specific network interface |

### `IOTC_DeInitialize`

```c
IOTCAPI_API int IOTC_DeInitialize(void);
```

| Field | Value |
|-------|-------|
| Description | Deinitialize the IOTC module. Must be called after all sessions are closed. |
| Return | `IOTC_ER_NoERROR` (0) on success, negative error code on failure |
| Notes | Call `IOTC_DeInitialize()` last in the deinit chain |

---

## 2. Device Login & Logout

### `IOTC_Login`

```c
IOTCAPI_API int IOTC_Login(const char *pszUID, const char *pszPassword, int nTimeout);
```

| Field | Value |
|-------|-------|
| Description | Login the device to a server matched to the UID's VPG. |
| Parameters | `pszUID` — Device UID<br>`pszPassword` — Device password<br>`nTimeout` — Timeout in seconds |
| Return | Positive login ID on success, negative error code on failure |

### `IOTC_Login2`

```c
IOTCAPI_API int IOTC_Login2(const char *pszUID, const char *pszPassword, int nTimeout, int nFlag);
```

| Field | Value |
|-------|-------|
| Description | Login with additional flags for advanced connection options. |
| Parameters | Same as `IOTC_Login` plus `nFlag` — Login flags |
| Return | Positive login ID on success, negative error code on failure |

### `IOTC_Logout`

```c
IOTCAPI_API int IOTC_Logout(int nSessionID);
```

| Field | Value |
|-------|-------|
| Description | Logout the device from the server. |
| Parameters | `nSessionID` — Session ID to logout |
| Return | `IOTC_ER_NoERROR` (0) on success, negative error code on failure |

---

## 3. Client Connection

### `IOTC_Connect_ByUID`

```c
IOTCAPI_API int IOTC_Connect_ByUID(const char *pszUID, int nTimeout);
```

| Field | Value |
|-------|-------|
| Description | Client connects to a device by its UID. Blocking call. |
| Parameters | `pszUID` — Target device UID<br>`nTimeout` — Timeout in seconds |
| Return | Session ID (SID, positive) on success, negative error code on failure |
| Notes | This is a blocking call that waits until connection is established or timeout expires |

### `IOTC_Connect_ByUID_Local`

```c
IOTCAPI_API int IOTC_Connect_ByUID_Local(const char *pszUID, int nTimeout);
```

| Field | Value |
|-------|-------|
| Description | Connect to a device by UID on the local network (LAN discovery). |
| Parameters | `pszUID` — Target device UID<br>`nTimeout` — Timeout in seconds |
| Return | Session ID on success, negative error code on failure |

---

## 4. Session Accept & Close

### `IOTC_Accept`

```c
IOTCAPI_API int IOTC_Accept(int nSessionID, int nTimeout);
```

| Field | Value |
|-------|-------|
| Description | Accept an incoming connection request from a client. Blocking call. |
| Parameters | `nSessionID` — Session ID (from login notification)<br>`nTimeout` — Timeout in seconds |
| Return | Positive value on success, negative error code on failure |
| Notes | Device-side: called after receiving a connection request notification |

### `IOTC_CloseSession`

```c
IOTCAPI_API int IOTC_CloseSession(int nSessionID);
```

| Field | Value |
|-------|-------|
| Description | Close an IOTC session. Frees all resources associated with the session. |
| Parameters | `nSessionID` — Session ID to close |
| Return | `IOTC_ER_NoERROR` (0) on success, negative error code on failure |

---

## 5. Data Transfer

### `IOTC_SessionRead`

```c
IOTCAPI_API int IOTC_SessionRead(int nSessionID, unsigned char *pBuf, unsigned int nBufSize, int nTimeout);
```

| Field | Value |
|-------|-------|
| Description | Read data from an IOTC session. |
| Parameters | `nSessionID` — Session ID<br>`pBuf` — Output buffer<br>`nBufSize` — Buffer size in bytes<br>`nTimeout` — Timeout in milliseconds |
| Return | Number of bytes read (positive) on success, negative error code on failure |
| Notes | Blocking read; returns when data arrives or timeout expires |

### `IOTC_Write`

```c
IOTCAPI_API int IOTC_Write(int nSessionID, unsigned char nChannelID, const unsigned char *pBuf, unsigned int nBufSize);
```

| Field | Value |
|-------|-------|
| Description | Write data to an IOTC session on a specific channel. |
| Parameters | `nSessionID` — Session ID<br>`nChannelID` — Channel ID (0-255)<br>`pBuf` — Data buffer<br>`nBufSize` — Data size in bytes |
| Return | `IOTC_ER_NoERROR` (0) on success, negative error code on failure |
| Notes | Non-blocking; data is queued for sending |

---

## 6. Channel Management

### `IOTC_SessionGetChannelInfo`

```c
IOTCAPI_API int IOTC_SessionGetChannelInfo(int nSessionID, unsigned char *pChannelID, unsigned int *pnStatus);
```

| Field | Value |
|-------|-------|
| Description | Get channel information for a session. |
| Parameters | `nSessionID` — Session ID<br>`pChannelID` — Output channel ID<br>`pnStatus` — Output channel status |
| Return | `IOTC_ER_NoERROR` (0) on success, negative error code on failure |

### `IOTC_SessionGetPeerInfo`

```c
IOTCAPI_API int IOTC_SessionGetPeerInfo(int nSessionID, char *szPeerIP, unsigned short *pusPeerPort);
```

| Field | Value |
|-------|-------|
| Description | Get peer IP address and port for a session. |
| Parameters | `nSessionID` — Session ID<br>`szPeerIP` — Output peer IP string<br>`pusPeerPort` — Output peer port |
| Return | `IOTC_ER_NoERROR` (0) on success, negative error code on failure |

---

## 7. LAN Discovery

### `IOTC_LAN_Search`

```c
IOTCAPI_API int IOTC_LAN_Search(int nTimeout, st_LanSearchInfo *pInfo, int nMaxInfoNum);
```

| Field | Value |
|-------|-------|
| Description | Search for devices on the local network. |
| Parameters | `nTimeout` — Search timeout in milliseconds<br>`pInfo` — Array of `st_LanSearchInfo` output<br>`nMaxInfoNum` — Maximum number of results |
| Return | Number of devices found (positive), negative error code on failure |

**Struct: `st_LanSearchInfo`**

| Field | Type | Description |
|-------|------|-------------|
| `UID` | `char[24]` | Device UID |
| `IP` | `char[16]` | Device IP address |
| `Port` | `unsigned short` | Device port |
| `Version` | `unsigned int` | Device version |
| `Type` | `unsigned int` | Device type |

---

## 8. Version & Information

### `IOTC_Get_Version`

```c
IOTCAPI_API int IOTC_Get_Version(void);
```

| Field | Value |
|-------|-------|
| Description | Get the IOTC module version. |
| Return | Version number (e.g., 0x01020304 = 1.2.3.4) |

### `IOTC_GetSessionIDByChannel`

```c
IOTCAPI_API int IOTC_GetSessionIDByChannel(int nChannelID);
```

| Field | Value |
|-------|-------|
| Description | Get session ID associated with a channel ID. |
| Parameters | `nChannelID` — Channel ID |
| Return | Session ID on success, negative error code on failure |

---

## 9. Error Codes (IOTC Module)

| Error Name | Value | Meaning | Agent Recovery Action |
|------------|-------|---------|----------------------|
| `IOTC_ER_NoERROR` | 0 | No error | None |
| `IOTC_ER_InvalidSocket` | -1 | Invalid socket | Reinitialize module |
| `IOTC_ER_UnknownPeer` | -2 | Unknown peer | Check UID validity |
| `IOTC_ER_InvalidSessionID` | -3 | Invalid session ID | Verify session handle |
| `IOTC_ER_InvalidBufferSize` | -4 | Invalid buffer size | Check buffer parameters |
| `IOTC_ER_InvalidParameter` | -5 | Invalid parameter | Validate all inputs |
| `IOTC_ER_ServerNotFound` | -6 | Server not found | Check network, retry |
| `IOTC_ER_ConnectFail` | -7 | Connection failed | Check network/firewall |
| `IOTC_ER_ChannelExceed` | -8 | Channel count exceeded | Close unused channels |
| `IOTC_ER_ListenFail` | -9 | Listen failed | Check port availability |
| `IOTC_ER_SessionCloseByRemote` | -10 | Session closed by remote | Handle disconnect, reconnect |
| `IOTC_ER_Timeout` | -11 | Operation timed out | Retry with longer timeout |
| `IOTC_ER_SessionCloseByApp` | -12 | Session closed by application | Application-initiated close |
| `IOTC_ER_MallocFail` | -13 | Memory allocation failed | Free memory, retry |
| `IOTC_ER_ChannelCloseByRemote` | -14 | Channel closed by remote | Reopen channel |
| `IOTC_ER_ChannelCloseByApp` | -15 | Channel closed by application | Application-initiated close |
| `IOTC_ER_NoPermission` | -16 | No permission | Check credentials |
| `IOTC_ER_NotInitialized` | -17 | Module not initialized | Call `IOTC_Initialize()` first |
| `IOTC_ER_ExceedMaxSession` | -18 | Max sessions exceeded | Close unused sessions |
| `IOTC_ER_InvalidUID` | -19 | Invalid UID | Verify UID format |
| `IOTC_ER_LoginFail` | -20 | Login failed | Check UID/password |
| `IOTC_ER_NoMemory` | -21 | Out of memory | Free resources |
| `IOTC_ER_InvalidChannelID` | -22 | Invalid channel ID | Use valid channel range |
| `IOTC_ER_FailedToCreateThread` | -23 | Thread creation failed | Check system resources |
| `IOTC_ER_SessionCloseByNetwork` | -24 | Session closed due to network | Check network, reconnect |
| `IOTC_ER_ConnectByUIDFail` | -25 | Connect by UID failed | Verify device is online |
| `IOTC_ER_SessionCloseByTimeout` | -26 | Session timed out | Reconnect |
| `IOTC_ER_SessionCloseBySIDMismatch` | -27 | SID mismatch | Restart session |
| `IOTC_ER_InvalidSID` | -28 | Invalid SID | Verify session handle |
| `IOTC_ER_ChannelCloseByTimeout` | -29 | Channel timed out | Reopen channel |
| `IOTC_ER_ChannelBusy` | -30 | Channel busy | Wait and retry |
| `IOTC_ER_NotSupported` | -31 | Feature not supported | Check SDK version |
| `IOTC_ER_DeviceOffline` | -32 | Device offline | Retry later |
| `IOTC_ER_ServerBusy` | -33 | Server busy | Retry with backoff |
| `IOTC_ER_ConnectTimeout` | -34 | Connection timeout | Retry |
| `IOTC_ER_ConnectByUIDTimeout` | -35 | Connect by UID timeout | Verify device reachability |
| `IOTC_ER_InvalidLocalIP` | -36 | Invalid local IP | Check network interface |
| `IOTC_ER_InvalidLocalPort` | -37 | Invalid local port | Check port availability |
| `IOTC_ER_SendFail` | -38 | Send failed | Check connection, retry |
| `IOTC_ER_RecvFail` | -39 | Receive failed | Check connection, retry |
| `IOTC_ER_AlreadyInitialized` | -40 | Already initialized | Skip re-init |
| `IOTC_ER_NotSupportIPv6` | -41 | IPv6 not supported | Use IPv4 |
| `IOTC_ER_ProxyConnectFail` | -42 | Proxy connection failed | Check proxy settings |
| `IOTC_ER_NoAvaliableServer` | -43 | No available server | Try different VPG/server |
| `IOTC_ER_InvalidPassword` | -44 | Invalid password | Check credentials |
| `IOTC_ER_SessionCloseByRelay` | -45 | Session closed by relay server | Reconnect via different server |
| `IOTC_ER_SessionCloseByPunch` | -46 | P2P punch failed, using relay | Accept relay fallback |
| `IOTC_ER_ChannelCloseBySessionClose` | -47 | Channel closed because session closed | Recreate channel |
| `IOTC_ER_UnknownError` | -48 | Unknown error | Check logs, contact support |

---

## 10. Enums

### `IOTCSessionMode`

| Value | Name | Description |
|-------|------|-------------|
| 0 | `IOTC_SessionMode_P2P` | Peer-to-peer direct connection |
| 1 | `IOTC_SessionMode_Relay` | Relayed through TUTK server |

### `IOTCConnectType`

| Value | Name | Description |
|-------|------|-------------|
| 0 | `IOTC_ConnectType_TCP` | TCP connection |
| 1 | `IOTC_ConnectType_UDP` | UDP connection |

### `IOTCEventType`

| Value | Name | Description |
|-------|------|-------------|
| 0 | `IOTC_EventType_Connect` | Connection event |
| 1 | `IOTC_EventType_Disconnect` | Disconnection event |
| 2 | `IOTC_EventType_Data` | Data received event |

---

## 11. Callbacks

### `loginInfoCB`

```c
typedef int (_stdcall *loginInfoCB)(int nLoginID, void *pUserData);
```

| Field | Value |
|-------|-------|
| Description | Callback for device login status notifications. |
| Parameters | `nLoginID` — Login ID<br>`pUserData` — User data pointer |
| Return | 0 on success |

### `sessionStatusCB`

```c
typedef int (_stdcall *sessionStatusCB)(int nSessionID, void *pUserData);
```

| Field | Value |
|-------|-------|
| Description | Callback for session status changes (connect/disconnect). |
| Parameters | `nSessionID` — Session ID<br>`pUserData` — User data pointer |
| Return | 0 on success |

### `authFn`

```c
typedef int (_stdcall *authFn)(char *szViewAccount, char *szViewPassword);
```

| Field | Value |
|-------|-------|
| Description | Authentication function for AV server (used by `avServStart2`). |
| Parameters | `szViewAccount` — View account<br>`szViewPassword` — View password |
| Return | Non-zero if authenticated, 0 if rejected |

---

## 12. Structs

### `st_SInfo`

| Field | Type | Description |
|-------|------|-------------|
| `UID` | `char[24]` | Device UID |
| `SID` | `int` | Session ID |
| `CID` | `int` | Channel ID |
| `IP` | `char[16]` | Peer IP address |
| `Port` | `unsigned short` | Peer port |
| `Mode` | `int` | Session mode (P2P/Relay) |
| `Status` | `int` | Session status |

### `st_LanSearchInfo`

| Field | Type | Description |
|-------|------|-------------|
| `UID` | `char[24]` | Device UID |
| `IP` | `char[16]` | Device IP address |
| `Port` | `unsigned short` | Device port |
| `Version` | `unsigned int` | Device version |
| `Type` | `unsigned int` | Device type |

---

## 13. Source Files

| File | Purpose |
|------|---------|
| `Include/IOTCAPIs.h` | Complete IOTC API header with all declarations |
| `UserManual/APIRefGuide/` | Original Doxygen-generated HTML API reference |
| `docs-ai/02-flowcharts.md` | Connection flow diagrams |
| `docs-ai/01-concepts.md` | Architecture and core concepts |