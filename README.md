# TUTK IOTC Platform SDK — Knowledge Base

**SDK Version:** 14W42P1_RC3  
**Branch:** `feat/ai-knowledge-base`  
**Repository:** `RattleSnakeAI/tutk-docs`

---

## Overview

This repository contains the TUTK IOTC Platform 14W42P1_RC3 release package, transformed from legacy HTML documentation into a clean, structured, machine-readable knowledge base optimized for AI coding agents (Copilot, Claude, Cursor, etc.).

The original release package contents remain intact:
- `Include/` — C header files (IOTCAPIs.h, RDTAPIs.h, AVAPIs.h, P2PTunnelAPIs.h)
- `Lib/` — Precompiled libraries
- `Sample/` — C/C++ sample implementations
- `UserManual/` — Original legacy HTML manuals

New AI-optimized documentation lives in `docs-ai/`.

---

## What Is TUTK IOTC?

The TUTK IOTC Platform enables P2P (peer-to-peer) and relay communication between IoT devices and client applications across NAT/firewall boundaries. It provides three data communication modules:

| Module | Purpose |
|--------|---------|
| **IOTC** | Basic bidirectional data transfer between devices and clients (foundation layer) |
| **RDT** | Reliable Data Transfer built on IOTC channels |
| **AV** | Unidirectional A/V streaming from servers to clients |
| **P2PTunnel** | Direct tunnel communication behind NAT |

---

## Quick Start

### 1. Initialize Modules (in order)

```c
IOTC_Initialize();           // or IOTC_Initialize2(ip, port)
avInitialize(4);             // max 4 AV channels
// RDT_Initialize();         // if using RDT
```

### 2. Device Side (Server)

```c
IOTC_Login(UID, password, timeout);
// Wait for client connection request
IOTC_Accept(sessionID, timeout);
// Now use IOTC_Write/IOTC_SessionRead or start AV server
avServStart(sessionID, account, password, 0, servType, channelID);
```

### 3. Client Side

```c
int sid = IOTC_Connect_ByUID(deviceUID, 10);
// Session established — communicate via IOTC_Write/IOTC_SessionRead
// Or start AV client:
int avCh = avClientStart(sid, account, password, 10, channelID);
// Receive frames:
avRecvFrameData(avCh, buffer, bufSize, &frameInfo, &infoSize, 5000);
```

### 4. Deinitialize (reverse order)

```c
avDeInitialize();
// RDT_DeInitialize();
IOTC_DeInitialize();
```

---

## Repository Structure

```
/docs-ai/                        # AI-optimized Markdown documentation
  01-concepts.md                 # Architecture, terminology, UID/SID, init order
  02-flowcharts.md               # Connection flows, Mermaid diagrams
  03-api-reference-iotc.md       # IOTC API reference (+ error codes -1 to -48)
  04-api-reference-rdt.md        # RDT API reference (+ error codes -10000 to -10016)
  05-api-reference-av.md         # AV API reference (+ error codes -20000 to -20024)
  06-av-service-types-and-iocontrol.md  # AV service types, IO control commands
/Include/                        # C header files (source of truth)
/Lib/                            # Precompiled libraries
/Sample/                         # C/C++ sample implementations
/UserManual/                     # Original legacy HTML manuals (preserved)
/.github/copilot-instructions.md # GitHub Copilot instructions
AGENTS.md                        # AI agent domain expert guide
llms.txt                         # LLM context file (index of all docs)
README.md                        # This file
CHANGELOG.md                     # Change log
```

---

## Key Files

| File | Purpose |
|------|---------|
| `AGENTS.md` | AI agent system guide — golden rules, pitfalls, error recovery |
| `llms.txt` | LLM context file with annotated index to all documentation |
| `.github/copilot-instructions.md` | GitHub Copilot-specific instructions |
| `docs-ai/01-concepts.md` | Core concepts and architecture |
| `docs-ai/02-flowcharts.md` | Connection flow diagrams |
| `docs-ai/03-api-reference-iotc.md` | IOTC API reference |
| `docs-ai/04-api-reference-rdt.md` | RDT API reference |
| `docs-ai/05-api-reference-av.md` | AV API reference |
| `docs-ai/06-av-service-types-and-iocontrol.md` | AV service types and IO controls |
| `Include/IOTCAPIs.h` | IOTC header (source of truth) |
| `Include/RDTAPIs.h` | RDT header (source of truth) |
| `Include/AVAPIs.h` | AV header (source of truth) |
| `Include/P2PTunnelAPIs.h` | P2P Tunnel header (source of truth) |

---

## Getting Help

- Read `AGENTS.md` for golden rules, blocking/non-blocking behavior, and error recovery patterns
- Read `llms.txt` for a complete index of all documentation and source files
- Verify all API names, error codes, and struct fields against `Include/*.h`
- See `Sample/Linux/` for canonical working examples

---

## License

Original TUTK IOTC Platform SDK — see original release package for license terms.
