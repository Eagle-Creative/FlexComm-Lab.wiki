# 🏗️ FlexComm Architecture

FlexComm is built on a modular, event-driven architecture designed to unify multiple communication protocols under a single API and message structure. The architecture is optimized for Unity-based projects and supports high flexibility, runtime configurability, and platform independence.

## 🔁 Core Components

### 1. FlexClient (Central Orchestrator)

The FlexClient is the main entry point for users. It handles:

Protocol management (connect, disconnect, subscribe, publish)

Incoming and outgoing message queues

Dynamic protocol switching at runtime

Dispatching FlexMessage objects to registered handlers

Users interact only with FlexClient, abstracting away all protocol complexity.

### 2. FlexMessage (Unified Data Format)

FlexMessage is a serializable structure used to transmit all data across protocols. It supports:

Payloads (string, byte[], JSON, int, float)

Target (used for routing)

Metadata (encoding, timestamp, etc.)

Chunk index / stream info for large data transfers

This format ensures a consistent developer experience regardless of the chosen transport layer.

### 3. ICommProtocol Interface

All protocol implementations (MQTT, TCP, UDP, REST, WebSocket, Serial) implement a shared interface:

ConnectAsync() / DisconnectAsync()

DispatchMessageAsync(FlexMessage)

Subscribe() / Unsubscribe()

OnMessageReceived event

This allows FlexClient to treat all protocols interchangeably and swap them at runtime.

### 4. FlexHandlers (User Logic Components)

Handlers are MonoBehaviours that register with FlexClient to receive incoming messages:

FlexLogger: Logs messages to console or UI

StreamHandler: Handles webcam and texture streaming

FlexFileTransferHandler: Chunked file transfer

Custom handlers can be created for any logic

Handlers are ideal for modularizing application behavior.

## 🔄 Protocol Layer

Each protocol is encapsulated in its own manager (e.g., MQTTClientManager, TCPManager) and connects to FlexClient via the ICommProtocol interface. The layer includes:

Persistent connection management

Topic/port subscription

Message framing (e.g., TCP length prefixing)

Platform-specific adaptations (UWP, WebGL)

## 🔀 Routing & Targeting

Message routing is handled by the FlexClient using the target field inside each FlexMessage. This enables:

Direct addressing of specific handlers or devices

Multi-client scenarios without data collision

Rule-based message filtering in handlers

## 🌐 Cross-Platform Design

FlexComm is built for full compatibility with:

✅ Windows / macOS / Linux

✅ UWP / HoloLens

✅ WebGL (via NativeWebSocket)

✅ Android / iOS (with protocol caveats)

All protocols are tested across supported platforms with fallbacks where needed (e.g., WebSocket for TCP on WebGL).

## 📌 Summary

FlexComm's architecture centers on abstraction, flexibility, and Unity-native modularity. Users implement only their business logic in FlexHandlers, while all transport, framing, and encoding is handled under the hood by the protocol layer.

FlexClient is your single point of contact for managing all communication across protocols.