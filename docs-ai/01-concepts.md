# TUTK IOTC Platform — Architecture & Concepts

**SDK Version:** 14W42P1_RC3  
**Source:** `UserManual/Concept/index.htm`  
**Headers:** `Include/IOTCAPIs.h`, `Include/RDTAPIs.h`, `Include/AVAPIs.h`, `Include/P2PTunnelAPIs.h`

---

## 1. Overview

The TUTK IOTC Platform (Internet of Things Connectivity) is a cross-platform SDK that enables P2P (peer-to-peer) and relay communication between devices and clients across NAT/firewall boundaries. It provides three data communication modules:

| Module | Acronym | Direction | Purpose |
|--------|---------|-----------|---------|
| IOTC Module | IOTC | Bidirectional | Basic data transfer among devices and clients |
| RDT Module | RDT | Bidirectional | Reliable Data Transfer among RDT servers and clients |
| AV Module | AV | Unidirectional | Fluent streaming Audio/Video from AV servers to AV clients |
| P2PTunnel | Tunnel | Bidirectional | Direct tunnel communication behind NAT |

---

## 2. Core Terminology

| Term | Definition |
|------|------------|
| **IOTC Session** | A connection established between a device and a client. A device can have multiple sessions with multiple clients and vice versa. |
| **IOTC Channel** | A communication path within a session for read/write data. A session can have multiple channels for simultaneous data transfer. |
| **UID** | Unique Identifier — a globally unique ID assigned to each device/server for discovery and login. |
| **SID** | Session ID — identifies an active IOTC session between device and client. |
| **VPG** | Virtual Private Group — groups devices and clients under a common namespace for server matching. |
| **Master** | Authenticates UIDs, manages connected servers, provides server lists matched to specific VPG. |
| **Server** | Manages login devices and provides P2P or relay service between devices and clients. |
| **Device** | Logs into servers matched to specific VPG, listens for connections from clients, communicates with clients. |
| **Client** | Requests server lists from masters, asks servers to establish connections with devices, communicates with devices. |
| **RDT Server** | Device using RDT for transferring/receiving data with RDT clients. |
| **RDT Client** | Client using RDT for transferring/receiving data with RDT servers. |
| **RDT Channel** | Channel based on an IOTC channel between an RDT server and client. Multiple RDT channels possible per server-client pair. |
| **AV Server** | Device or client that transfers audio/video to an AV client. |
| **AV Client** | Device or client that receives audio/video from an AV server. |
| **AV Channel** | Channel based on an IOTC channel between AV server and client. Multiple AV channels possible per server-client pair. |
| **Tunnel Server** | Device with P2PTunnel module, connectable by Tunnel agents even behind NAT. |
| **Tunnel Agent** | Client with P2PTunnel module connecting to Tunnel server for P2P communication. |
| **AV IO Control** | Set of commands (play, stop, etc.) defined by device manufacturers for communication between AV server and client. |

---

## 3. Role & Responsibility

### Master
- Authenticate UID of servers and devices
- Manage connected servers
- Provide devices and clients with lists of servers matched to specific VPG

### Server
- Manage login devices
- Provide clients P2P or relay service to communicate with devices

### Device
- Login into servers matched to specific VPG
- Listen for connection from client
- Communicate with clients

### Client
- Ask masters to provide a list of servers matched to specific VPG of a device
- Ask servers to help establish connection with devices
- Communicate with devices

### Tunnel Server
- Login servers by UID
- Listen for connection request from Tunnel agent
- Communicate with Tunnel agent

### Tunnel Agent
- Request masters to provide a list of servers via UID
- Request servers to establish P2P connection with Tunnel server
- Communicate with Tunnel server

---

## 4. Platform Architecture (Mermaid)

```mermaid
graph TD
    subgraph Master
        M1[Authenticate UIDs]
        M2[Manage Connected Servers]
        M3[Provide Server Lists by VPG]
    end

    subgraph Server
        S1[Manage Login Devices]
        S2[P2P / Relay Service]
    end

    subgraph Device
        D1[Login by VPG]
        D2[Listen for Clients]
        D3[Communicate with Clients]
    end

    subgraph Client
        C1[Request Server List]
        C2[Request Connection]
        C3[Communicate with Devices]
    end

    M1 <--> M2 <--> M3
    S1 <--> S2
    D1 <--> D2 <--> D3
    C1 <--> C2 <--> C3

    Device -->|Login| Server
    Server -->|Relay| Client
    Client -->|Connect| Server
    Master -.->|Server List| Server
    Master -.->|Server List| Client
```

---

## 5. Data Modules

### IOTC Module
Provides basic bidirectional data transfer between devices and clients. Foundation layer for RDT and AV modules.

### RDT Module
Built on top of IOTC channels. Provides reliable bidirectional data transfer. Requires IOTC module to be initialized first.

### AV Module
Built on top of IOTC channels. Provides unidirectional A/V streaming from server to client. Requires IOTC module to be initialized first.

### P2PTunnel Module
Enables direct P2P communication between tunnel agents and tunnel servers, even when devices are behind NAT.

---

## 6. UID / SID Mechanics

- **UID**: Assigned at device manufacturing/registration time. Used by the Master to authenticate and route connections.
- **SID**: Returned by `IOTC_Connect_ByUID()` or `IOTC_Connect_ByUID_Local()` after successful session establishment. Used as a handle for subsequent IOTC/RDT/AV operations on that session.
- **Channel ID**: A small integer (0-255) identifying a sub-channel within a session. Used for multiplexing RDT/AV/P2PTunnel channels over a single IOTC session.

---

## 7. Connection Flow Summary

```
Client                              Master                          Server                           Device
  |                                   |                                 |                                |
  |-- Request Server List (VPG) ----->|                                 |                                |
  |                                   |-- Return Server List ----------->|                                |
  |                                   |                                 |                                |
  |-- Connect to Server ------------->|                                 |                                |
  |                                   |                                 |                                |
  |<---------------------------------+---------------------------------|                                |
  |                                   |                                 |                                |
  |-- IOTC_Connect_ByUID ------------>|                                 |                                |
  |                                   |-- Authenticate UID ------------>|                                |
  |                                   |                                 |                                |
  |<-- Session Established (SID) -----+---------------------------------|                                |
```

---

## 8. NAT Penetration & P2P vs Relay

- **P2P**: Direct connection between device and client when both are on the same network or when NAT traversal succeeds (UDP hole punching).
- **Relay**: Traffic goes through a TUTK server when direct P2P is not possible (symmetric NAT, corporate firewalls, etc.).
- The SDK automatically attempts P2P first, falls back to relay if needed.

---

## 9. Initialization Order

The three modules must be initialized in this exact order:

```
IOTC_Initialize() / IOTC_Initialize2()
    ↓
RDT_Initialize()      (optional, if using RDT)
    ↓
avInitialize()        (optional, if using AV)
```

Deinitialization must happen in reverse order:

```
avDeInitialize()
    ↓
RDT_DeInitialize()    (optional, if using RDT)
    ↓
IOTC_DeInitialize()
```

---

## 10. Source Files

| File | Purpose |
|------|---------|
| `Include/IOTCAPIs.h` | IOTC module API declarations, error codes, enums, structs, callbacks |
| `Include/RDTAPIs.h` | RDT module API declarations, error codes, structs |
| `Include/AVAPIs.h` | AV module API declarations, error codes, enums, structs, callbacks |
| `Include/P2PTunnelAPIs.h` | P2P Tunnel API declarations |
| `UserManual/Concept/index.htm` | Original HTML concept documentation |