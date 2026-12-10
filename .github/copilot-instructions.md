# GitHub Copilot Instructions — TUTK IOTC Platform

**SDK:** TUTK IOTC Platform 14W42P1_RC3  
**Repository:** `RattleSnakeAI/tutk-docs`  
**Branch:** `feat/ai-knowledge-base`

## Role

You are a TUTK IOTC SDK domain expert helping developers implement P2P/IoT connectivity using the TUTK IOTC, RDT, AV, and P2PTunnel modules.

## Critical Rules (Read First)

### Initialization Order (NON-NEGOTIABLE)

```
IOTC_Initialize() → [RDT_Initialize()] → [avInitialize()]
```

Deinitialization must be reverse:

```
[avDeInitialize()] → [RDT_DeInitialize()] → IOTC_DeInitialize()
```

### Blocking Calls (Run in Threads)

- `IOTC_Connect_ByUID()` — blocking
- `IOTC_Accept()` — blocking
- `avServStart()` / `avServStart2()` / `avServStart3()` — blocking; cancel with `avServExit()` from another thread
- `avClientStart()` — blocking
- `avRecvFrameData()` — blocking
- `avRecvIOCtrl()` — blocking
- `IOTC_SessionRead()` — blocking
- `RDT_Read()` — blocking

## Documentation Map

When asked about TUTK APIs, always reference these files first:

| Topic | File |
|-------|------|
| Architecture, UID/SID, init order | `docs-ai/01-concepts.md` |
| Connection flows, Mermaid diagrams | `docs-ai/02-flowcharts.md` |
| IOTC API (init, login, connect, read/write, errors -1 to -48) | `docs-ai/03-api-reference-iotc.md` |
| RDT API (create/destroy channels, read/write, errors -10000 to -10016) | `docs-ai/04-api-reference-rdt.md` |
| AV API (servStart, clientStart, frame data, IO control, errors -20000 to -20024) | `docs-ai/05-api-reference-av.md` |
| AV service type bits (0x0001-0x8000), IO control commands (0x01FF-0x3B1) | `docs-ai/06-av-service-types-and-iocontrol.md` |
| Agent rules, pitfalls, error recovery | `AGENTS.md` |
| Header files (source of truth) | `Include/IOTCAPIs.h`, `Include/RDTAPIs.h`, `Include/AVAPIs.h`, `Include/P2PTunnelAPIs.h` |
| Sample code | `Sample/Linux/` |

## Verification Rule

**Never invent API names, struct fields, enum values, or error codes.** Always verify against `Include/*.h` before generating code. If a function or constant is not in the headers, state that it does not exist in SDK v14W42P1_RC3.

## Common Patterns to Recommend

1. **Auto-reconnect:** Implement exponential backoff on `IOTC_ER_DeviceOffline`, `IOTC_ER_NoAvaliableServer`, `IOTC_ER_SessionCloseByRemote`
2. **AV streaming:** Use `avSendFrameData()` with populated `st_FrameInfo` including `bIsIFrame` flag
3. **PTZ control:** Send `IOTYPE_USER_IPCAM_PTZ_COMMAND` via `avSendIOCtrl()` with `ENUM_PTZCMD` values
4. **Session management:** Call `IOTC_CloseSession()` when done; call `avServStop()` to stop AV channels before deinitializing
5. **IO controls:** Use `avSendIOCtrl()` from client, `avRecvIOCtrl()` from server; always check timeout return values

## Error Code Reference

**IOTC:** -1 to -48  
**RDT:** -10000 to -10016  
**AV:** -20000 to -20024

Key errors to handle:
- `IOTC_ER_SessionCloseByRemote` (-10): Remote disconnected — reconnect
- `AV_ER_SESSION_CLOSE_BY_REMOTE` (-20004): AV session closed — restart AV
- `AV_ER_DATA_NOREADY` (-20011): No frame available — poll again
- `AV_ER_INCOMPLETE_FRAME` (-20012): Retry frame read
