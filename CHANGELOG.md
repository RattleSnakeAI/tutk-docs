# Changelog

## [Unreleased] — feat/ai-knowledge-base

### Added
- `docs-ai/01-concepts.md` — Architecture & Concepts (UID/SID, platform roles, module dependencies, NAT penetration, initialization order)
- `docs-ai/02-flowcharts.md` — Connection Flowcharts & State Machines (IOTC/RDT/AV flows, Mermaid sequence diagrams, AV IO control types)
- `docs-ai/03-api-reference-iotc.md` — Complete IOTC API reference (all functions, structs, enums, callbacks, error codes -1 to -48)
- `docs-ai/04-api-reference-rdt.md` — Complete RDT API reference (all functions, st_RDT_Status, error codes -10000 to -10016)
- `docs-ai/05-api-reference-av.md` — Complete AV API reference (all functions, st_FrameInfo, AVIOCtrlType enum, error codes -20000 to -20024)
- `docs-ai/06-av-service-types-and-iocontrol.md` — AV service type bit flags (0x0001-0x8000), IO control command constants (0x01FF-0x3B1), PTZ commands
- `llms.txt` — LLM context file with annotated index to all docs, headers, and samples
- `AGENTS.md` — AI agent domain expert guide (golden rules, pitfalls, error handling, auto-reconnect patterns)
- `.github/copilot-instructions.md` — GitHub Copilot-specific instructions
- `README.md` — Modern repository overview (replaces Readme.htm)
- `CHANGELOG.md` — This change log

### Preserved
- `Include/IOTCAPIs.h` — Original IOTC header (source of truth)
- `Include/RDTAPIs.h` — Original RDT header (source of truth)
- `Include/AVAPIs.h` — Original AV header (source of truth)
- `Include/P2PTunnelAPIs.h` — Original P2P Tunnel header (source of truth)
- `Lib/` — Precompiled libraries (unchanged)
- `Sample/` — Sample implementations (unchanged)
- `UserManual/` — Original HTML manuals (unchanged)

### Verification
- All API names, struct fields, enum values, and error codes verified against `Include/IOTCAPIs.h`, `Include/RDTAPIs.h`, `Include/AVAPIs.h`, and `Include/P2PTunnelAPIs.h`
- Initialization/deinitialization order documented per SDK requirements
- Blocking vs non-blocking behavior annotated for all API functions
