# AGENTS.md

# TUTK IOTC Platform — AI Agent Domain Expert Guide

**SDK Version:** 14W42P1_RC3  
**Repository:** `RattleSnakeAI/tutk-docs`  
**Branch:** `feat/ai-knowledge-base`

This guide helps AI coding agents become instant domain experts on the TUTK IOTC / RDT / AV / P2PTunnel protocols.

---

## 1. Golden Rules

### 1.1 Initialization/Deinitialization Order (MANDATORY)

**Always initialize in this exact order:**
```
IOTC_Initialize() / IOTC_Initialize2()
    ↓
RDT_Initialize()       (only if using RDT)
    ↓
avInitialize()         (only if using AV)
```

**Always deinitialize in reverse order:**
```
avDeInitialize()       (only if using AV)
    ↓
RDT_DeInitialize()     (only if using RDT)
    ↓
IOTC_DeInitialize()
```

**Never** call AV/RDT functions before `IOTC_Initialize()`.  
**Never** call `IOTC_DeInitialize()` before `avDeInitialize()`.

### 1.2 Blocking vs Non-Blocking Calls

| Function | Blocking? | Notes |
|----------|-----------|-------|
| `IOTC_Connect_ByUID()` | **Yes** | Waits until connection established or timeout |
| `IOTC_Accept()` | **Yes** | Waits for client to connect or timeout |
| `IOTC_SessionRead()` | **Yes** | Waits for data or timeout |
| `IOTC_Write()` | No | Queues data for sending |
| `avServStart()` / `avServStart2()` / `avServStart3()` | **Yes** | Returns when client connects or timeout expires; use `avServExit()` from another thread to cancel |
| `avClientStart()` | **Yes** | Returns when server accepts or timeout expires |
| `avRecvFrameData()` | **Yes** | Waits for frame data or timeout |
| `avRecvIOCtrl()` | **Yes** | Waits for IO control command or timeout |
| `avSendFrameData()` | No | Sends frame data immediately |
| `avSendIOCtrl()` | No | Sends IO control command immediately |
| `RDT_Read()` | **Yes** | Waits for data or timeout |
| `RDT_Write()` | No | Queues data for sending |

### 1.3 Thread Safety

- IOTC session handles (SID) are **not** thread-safe for concurrent `IOTC_Write()` on the same channel from multiple threads without external synchronization.
- `avServStart()`/`avClientStart()` are blocking — run them in dedicated threads if you need to do other work concurrently.
- Use `avServExit()` from a separate thread to unblock a blocking `avServStart()` call.

### 1.4 Memory Management

- All buffers passed to `IOTC_Write()`, `avSendFrameData()`, `avSendIOCtrl()` must remain valid until the operation completes.
- `IOTC_SessionRead()` and `RDT_Read()` write to caller-provided buffers — ensure buffer is large enough.
- `avSendFrameData()` takes a `st_FrameInfo` struct — populate all fields including `dwCodec`, `dwWidth`, `dwHeight`, `bIsIFrame`.

### 1.5 Buffer Sizing

- For `IOTC_SessionRead()`: Use a buffer of at least 4096 bytes; larger for video/bulk data.
- For `avRecvFrameData()`: Buffer size depends on frame resolution — typical H.264 frames can be 100KB-2MB.
- For `avRecvIOCtrl()`: 256 bytes is usually sufficient for IO control payloads.

---

## 2. Common Error Handling & Recovery Patterns

### 2.1 IOTC Error Recovery

| Error Code | Name | Meaning | Recovery Action |
|------------|------|---------|-----------------|
| -10 | `IOTC_ER_SessionCloseByRemote` | Remote closed session | Log disconnect, initiate reconnect with backoff |
| -11 | `IOTC_ER_Timeout` | Operation timed out | Retry with increased timeout, check network |
| -16 | `IOTC_ER_NoPermission` | No permission | Verify UID/password/license |
| -17 | `IOTC_ER_NotInitialized` | Module not initialized | Call `IOTC_Initialize()` first |
| -18 | `IOTC_ER_ExceedMaxSession` | Max sessions exceeded | Close unused sessions with `IOTC_CloseSession()` |
| -24 | `IOTC_ER_SessionCloseByNetwork` | Network failure | Check connectivity, reconnect |
| -32 | `IOTC_ER_DeviceOffline` | Device offline | Retry with exponential backoff |
| -43 | `IOTC_ER_NoAvaliableServer` | No available server | Try different VPG or retry later |

### 2.2 AV Error Recovery

| Error Code | Name | Meaning | Recovery Action |
|------------|------|---------|-----------------|
| -20004 | `AV_ER_SESSION_CLOSE_BY_REMOTE` | Remote closed AV session | Stop AV channel, re-establish IOTC session, restart AV |
| -20011 | `AV_ER_DATA_NOREADY` | No frame data ready | Poll again or increase timeout |
| -20012 | `AV_ER_INCOMPLETE_FRAME` | Incomplete frame | Retry `avRecvFrameData()` |
| -20002 | `AV_ER_EXCEED_MAX_CHANNEL` | Max AV channels reached | Call `avServStop()`/`avClientStop()` on unused channels |

### 2.3 Auto-Reconnect Pattern (Pseudocode)

```c
void connect_with_retry(const char *uid) {
    int retry_count = 0;
    int max_retries = 10;
    int backoff_ms = 1000;

    while (retry_count < max_retries) {
        int sid = IOTC_Connect_ByUID(uid, 10); // 10 second timeout
        if (sid >= 0) {
            // Success — proceed with session
            return sid;
        }

        retry_count++;
        if (sid == IOTC_ER_DeviceOffline || sid == IOTC_ER_NoAvaliableServer) {
            Sleep(backoff_ms);
            backoff_ms = min(backoff_ms * 2, 30000); // Cap at 30s
        } else if (sid == IOTC_ER_NotInitialized) {
            IOTC_Initialize();
        } else {
            break; // Unrecoverable error
        }
    }
    return -1;
}
```

### 2.4 AV Server Start with Exit Support

```c
// Thread 1: Start AV server (blocking)
int av_channel = avServStart(sid, account, password, 0, servType, channelId);
if (av_channel < 0) {
    // Handle error — check AV error codes above
}

// Thread 2: Can cancel with avServExit(sid, channelId) from another thread
```

---

## 3. Reference Code Map

### Canonical Samples

| Path | Description |
|------|-------------|
| `Sample/Linux/` | Linux C/C++ samples — best starting point for new implementations |
| `Sample/Linux/IOTC/` | IOTC module samples (login, connect, read/write) |
| `Sample/Linux/RDT/` | RDT module samples (reliable data transfer) |
| `Sample/Linux/AV/` | AV module samples (streaming, IO control) |

### Key Header Files

| Path | Purpose |
|------|---------|
| `Include/IOTCAPIs.h` | IOTC API — error codes, enums, structs, callbacks, all function declarations |
| `Include/RDTAPIs.h` | RDT API — error codes, `st_RDT_Status`, function declarations |
| `Include/AVAPIs.h` | AV API — `AVIOCtrlType` enum, `st_FrameInfo`, `authFn`, all AV functions |
| `Include/P2PTunnelAPIs.h` | P2P Tunnel API declarations |

### Documentation Files

| Path | Purpose |
|------|---------|
| `docs-ai/01-concepts.md` | Architecture, terminology, UID/SID, initialization order |
| `docs-ai/02-flowcharts.md` | Connection flows, Mermaid diagrams, IO control types |
| `docs-ai/03-api-reference-iotc.md` | Complete IOTC API reference |
| `docs-ai/04-api-reference-rdt.md` | Complete RDT API reference |
| `docs-ai/05-api-reference-av.md` | Complete AV API reference |
| `docs-ai/06-av-service-types-and-iocontrol.md` | AV service type bits, IO control commands |

---

## 4. Anti-Patterns (What NOT to Do)

| Anti-Pattern | Why It's Wrong | Correct Approach |
|--------------|---------------|------------------|
| Calling `avInitialize()` before `IOTC_Initialize()` | AV module depends on IOTC | Always init IOTC first |
| Calling `IOTC_DeInitialize()` while AV sessions active | Resource corruption | Deinit AV first, then RDT, then IOTC |
| Using same SID from multiple threads without synchronization | Data corruption | Serialize access or use separate sessions |
| Assuming `IOTC_Write()` is synchronous | It's non-blocking/queued | Check return value; don't assume immediate delivery |
| Ignoring `AV_ER_DATA_NOREADY` | Not an error, just no data | Poll again or handle gracefully |
| Calling `avServStart()` on main thread without exit mechanism | UI freezes | Run in dedicated thread; use `avServExit()` to cancel |
| Hardcoding error numbers | Error codes may change | Use named constants from headers |
| Using `IOTC_Connect_ByUID()` without timeout | Can hang indefinitely | Always specify a timeout value |

---

## 5. SDK Version

**TUTK IOTC Platform 14W42P1_RC3** — All API names, struct fields, enum values, and error codes in this repository have been verified against `Include/IOTCAPIs.h`, `Include/RDTAPIs.h`, `Include/AVAPIs.h`, and `Include/P2PTunnelAPIs.h`.

When in doubt, the header files are the source of truth.
