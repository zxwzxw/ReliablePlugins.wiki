# Reliable WebSocket Wiki: Plugin Overview and Blueprint Guide

Plugin 1.0.1 · Updated 2026-10-19

## 1. Overview

Reliable WebSocket exposes standard WebSocket client sessions to Unreal Engine Blueprints and C++. It supports text, JSON objects and binary messages, automatic reconnect, bounded unsent queues, optional application heartbeats and diagnostics. Uses include chat backends, live notifications, telemetry and custom realtime services.

The verified target is **UE 5.6.1 / Windows 64-bit**. The descriptor targets UE 5.6 and retains its Beta flag. The “UE 5.6+” marketing badge is not a claim that every later release has been tested. Rebuild and validate source for other versions. Runtime uses the engine WebSockets module without Python, an external SDK or the other Reliable plugins.

This is a client, not a server, Socket.IO implementation, MQTT client, replication framework or matchmaking system. You provide endpoints, credentials and application protocols. No prebuilt gameplay Blueprints or demo map are included; create the example assets below yourself.

## 2. Installation and preparation

1. Close the editor and install at `YourProject/Plugins/ReliableWebSocket/`, with the descriptor and Source directly inside.
2. Enable Reliable WebSocket under Edit → Plugins and restart/rebuild as requested. Binaries must match the engine; source builds need its compatible toolchain.
3. Create and place Actor Blueprint `BP_RWSExample`. Use BeginPlay or a Custom Event in its Event Graph, not Construction Script.
4. Create a `ReliableWebSocketConnection` object-reference variable named `SocketConnection`. It is not an Actor and is not spawned with Spawn Actor.
5. Optionally start the [bundled local service](../TestTools/README.en.md). The basic echo endpoint is `ws://127.0.0.1:18081/echo`.

Search by English node names. For object methods, drag from the correctly typed reference to narrow context-sensitive search.

## 3. Recommended workflow: create, bind, then connect

This approach binds receive handlers before the server can send a greeting immediately after the handshake.

### 3.1 Get the subsystem and make options

Search for Get Game Instance Subsystem in the runtime graph and select ReliableWebSocketSubsystem. Some menus expose a specialized getter. Use the current GameInstance rather than constructing a subsystem.

Make RWSOptions with URL=`ws://127.0.0.1:18081/echo`, empty Protocol and Headers, Auto Reconnect=true and Enable Heartbeat=false. Keep other defaults initially.

Call Create Connection(Options, Error), validate the returned object and Error=None, then save it to SocketConnection. Do not continue with an invalid reference.

### 3.2 Bind matching events

Drag from SocketConnection to Bind Event to On State Changed. Create a matching Custom Event from its red Event pin, for example `HandleSocketState`, allowing the editor to create the correct parameters.

| Event | Parameters | Example |
|---|---|---|
| On State Changed | Connection, State | Switch on ERWSState |
| On Text Message | Connection, Message | Print String(Message) |
| On Binary Message | Connection, Data | Consume a Byte array |
| On Error | Connection, Reason | Display a reason |
| On Retry Scheduled | Connection, RetryNumber, DelaySeconds | Show reconnect countdown |

Chain all bindings before calling Connect. Its bool indicates that startup was accepted, not that a handshake completed. Wait for State=Connected.

```text
BeginPlay → Get ReliableWebSocketSubsystem
  → Create Connection → validate → save SocketConnection
  → bind state, text, binary, error and retry events
  → SocketConnection.Connect

HandleSocketState → Switch ERWSState
  Connected → Send Text("hello-plugin")
  Backoff   → show reconnect wait
  Failed    → display failure and let application/user choose next action
  Closed    → show disconnected

HandleTextMessage → Print String(Message)
```

This is a wiring schematic, not importable Blueprint data. Do not unconditionally send every received message back from the receive handler when using an echo server; that creates an endless echo loop.

### 3.3 Expected result

Play and observe Connecting → Connected, then a `hello-plugin` echo. Repeat with Unicode text and emoji. Neither Connect=true nor a positive Send Text ID alone proves that the peer received anything.

## 4. Alternative: Connect Web Socket async node

```text
BeginPlay → Connect Web Socket(Options)
  Connected → save Connection → bind On Text Message → Send Text
  Failed    → display Reason
  Then      → save Action if cancellation during initial connection is needed
```

Connected/Failed represent a one-shot initial connection result. The subsystem retains a successful session. Observe the connection's On State Changed event for later reconnects; the async Connected output will not fire again.

Action.Cancel cancels the initial operation. After success it does not close the established session; use Connection.Disconnect. Prefer the object workflow if handlers must exist before an immediate server greeting.

## 5. Text, JSON and binary messages

Send Text(Message) returns a local MessageId: positive means accepted into the plugin's unsent queue; zero means rejected. Check On Error and state on rejection. Offline queueing does not allow sending before Connect in Idle.

Send Json accepts a JSON object such as `{"action":"subscribe","topic":"updates"}`. It rejects arrays and scalar JSON; Is Json Object can validate first. The server must understand the application schema. Incoming JSON is still a String through On Text Message, and your application chooses how to parse it. Reliable HTTP is not a dependency.

For Send Binary, supply a Byte array variable or Make Array. On Binary Message delivers a fully assembled message, including a valid empty message. Text limits use UTF-8 byte counts, not character counts.

On Message Submitted reports local handoff to IWebSocket. It is not a server acknowledgement. Already-submitted messages are not replayed automatically after failure. Applications needing confirmed operations must implement request IDs, ACKs, expiry and deduplication with the backend.

## 6. Reconnect and resubscribe

States are Idle, Connecting, Connected, Backoff, Closed and Failed. There is no separate Reconnecting state.

With Auto Reconnect enabled, transport problems or remote closure can lead to Backoff and another attempt. Briefly connecting does not necessarily reset the retry budget; StableConnectionSeconds controls stabilization. On Error can describe a recoverable problem, so do not automatically remove the session on every error.

Restore business subscriptions in **every Connected state event**. Bind handlers once when creating the object, not on every Connected notification, to avoid duplicate processing.

Local forced-disconnect recipe:

1. Use `ws://127.0.0.1:18081/drop-once?key=wiki001` and Auto Reconnect=true.
2. Create bool `DropSent=false`.
3. On Connected, if false: set it true and Send Text(`drop`). Otherwise Send Text(`hello-after-reconnect`).
4. The service interrupts once. Observe retry states, then another Connected and the final echo.
5. Use a new key or restart the service to repeat. Do not add an unconditional Connect loop inside Backoff; let the plugin schedule retries.

Update Headers replaces headers for subsequent handshakes only. It neither changes the existing connection nor automatically fetches credentials. An application can obtain fresh credentials during backoff and update them before the next attempt.

## 7. Unsent queues and pacing

Only messages not yet handed to the backend are queued. Queue While Offline=true permits Connecting/Backoff queueing, not Idle/Closed/Failed sending. Capacity, TTL and policy limits still apply.

| Option | Default | Meaning |
|---|---:|---|
| MaxQueuedMessages | 128 | Unsubmitted message count |
| MaxQueuedBytes | 4,194,304 | 4 MiB total queue bytes |
| MaxMessageBytes | 1,048,576 | 1 MiB per message; must fit queue capacity |
| OverflowPolicy | RejectNewest | Alternative: DropOldest unsent entries |
| MessageTTL | 30 s | 0 disables time expiry |
| SendBytesPerSecond | 1,048,576 | Local token-bucket handoff pacing, not a speed measurement |
| MaxMessagesPerTick | 16 | Per-tick submission budget |
| MaxReceiveBytes | 1,048,576 | Complete receive-message and related callback constraints |

Handle On Message Dropped using MessageId and Reason. QueueFull, Expired, QueueCleared and Stopped need different application decisions. Clear Queue drops unsent messages without disconnecting.

For time-sensitive media, consider disabling offline queueing or using short TTLs. Plugin queue bounds do not bound every engine/TLS/OS send buffer; validate sustained traffic against slow peers in the target application.

## 8. Application heartbeats

Heartbeats are disabled by default. Enable them only if the server implements the exact configured text request/reply contract.

| Option | Default |
|---|---:|
| EnableHeartbeat | false |
| HeartbeatInterval | 15 s |
| HeartbeatTimeout | 5 s |
| HeartbeatRequest | rws:ping |
| HeartbeatResponse | rws:pong |

The optional local echo service understands these defaults. A matching outstanding reply is consumed internally instead of delivered as an ordinary text message. Other traffic does not satisfy the heartbeat deadline.

This is application text, not a generic WebSocket control-frame Ping/Pong configuration API. Leave it disabled for a service that does not implement the contract.

## 9. Connection settings and lifecycle

| Option | Default / rule |
|---|---|
| URL | Required ws:// or wss://; encode non-ASCII path/query text |
| Protocol | Empty or one valid subprotocol token |
| Headers | Optional bounded String map; avoid reserved handshake headers |
| AutoReconnect | true |
| MaxRetries | 8 after the initial attempt; 0 disables retries |
| InitialRetryDelay / MaxRetryDelay | 0.5 / 30 s |
| RetryJitter | 0.2 |
| ConnectTimeout | 10 s |
| StableConnectionSeconds | 10 s |
| CloseOnMapChange | false |

Validate Options checks configuration without network activity. Get Reason Description returns an FText explanation, with Chinese source text in this revision.

Disconnect stops retrying, clears unsent messages and enters Closed; the object can Connect again. Remove Connection permanently releases the subsystem-owned session; create a new object to reconnect afterward. GameInstance shutdown releases all its sessions.

Subsystem Disconnect All stops all its sessions while retaining their objects; Get Connections lists them. Use connection-level Disconnect when only one feature should stop.

Map travel preserves connections by default. A test Actor may explicitly Disconnect in EndPlay, which of course overrides that business behavior. For persistent sessions, keep references/handlers in GameInstance-related logic that survives the level rather than a disappearing Actor. The subsystem retains at most 64 connections; remove unused ones.

## 10. WSS, certificates and authentication

The application can supply Authorization through Headers. Use wss:// for credentials/private data. Browser login, refresh-token service integration and automatic token acquisition are not included.

Certificate verification remains enabled through the engine backend. Project trust and staging configuration must be correct. Use a **DNS hostname matching the certificate DNS SAN**. UE 5.6 libwebsockets has a hostname-verification limitation for numeric hosts with IP-only SAN certificates; do not substitute 127.0.0.1 for a localhost-name certificate.

The optional local ws:// fixture is not a WSS certificate acceptance test. Do not ship development CA/private keys or bypass verification as a workaround.

## 11. Diagnostics and event reference

Window → Reliable WebSocket Diagnostics shows live editor sessions and exports to `Saved/ReliableWebSocket/diagnostics.json`. Packaged games should use the object APIs and their own UI.

Get State, Get Diagnostics, Get History and Get Diagnostics Json expose session state and redacted records. Counters include Attempts, Connections, SubmittedMessages, ReceivedMessages, DroppedMessages, QueuedMessages, QueuedBytes and RetryCount. They accumulate over the object's life, including reconnects.

| Event | Parameters / purpose |
|---|---|
| OnStateChanged | Connection, State; UI and resubscription |
| OnTextMessage / OnBinaryMessage | Complete business messages |
| OnMessageSubmitted | MessageId, Reason; local handoff |
| OnMessageDropped | MessageId, Reason; accepted message later dropped |
| OnError | Reason; not necessarily terminal |
| OnRetryScheduled | RetryNumber, DelaySeconds |
| OnTransportClosed | Code, bWasClean; backend/remote close callback |

Intentional Disconnect detaches backend events and reports Closed state, so do not depend on On Transport Closed for every local shutdown. Diagnostics omit URLs, headers, message bodies and raw peer close-reason text; application/engine logging is separate.

## 12. Troubleshooting and FAQ

| Reason / symptom | Action |
|---|---|
| InvalidOptions / InvalidEndpoint | Validate URL, subprotocol, timing and size settings |
| TransportError / ConnectTimeout | Check service, upgrade handshake, network, certificates and proxy |
| HeartbeatTimeout | Verify server support for the configured text contract |
| RetryExhausted | Resolve the fault before an explicit user/application reconnect |
| QueueFull / MessageTooLarge | Reduce traffic or choose justified capacities |
| NotRunning | Start Connect; inspect Idle/Closed/Failed |
| ReceiveLimit | Check inbound message size and processing backlog |
| Duplicate receive handlers | Remove repeated bindings or an echo-feedback loop |

**Does it support Socket.IO directly?** No; its extra application protocol needs a separate implementation.

**Does Connect=true mean connected?** No. Wait for Connected state.

**Does a positive send ID prove delivery?** No. Use application ACKs or the echo fixture to verify the round trip.

**Why does async Connected not fire on reconnect?** It is a one-shot initial-result node; observe connection state events afterward.

**Are channel subscriptions restored?** No. Resubscribe on each Connected event.

**Are submitted messages automatically resent?** No. Define acknowledgement, resend and deduplication in the application.

**Why is an offline send rejected?** Only Connecting/Backoff support that queueing; state, capacity and size rules can reject it.

**Why is a heartbeat reply missing from On Text Message?** A matching outstanding reply is consumed internally.

**Why does a new token not change the established session?** Update Headers affects future handshakes; current-session authentication lifetime belongs to the server protocol.

**How do I stop without reconnecting?** Call Disconnect.

**Can a removed connection Connect again?** No. Create another connection and bind it.

**Do Blueprint users need to write C++ or install Reliable HTTP?** No. Source compilation needs a toolchain, but the Blueprint runtime has no Reliable HTTP dependency.

**Can it carry realtime audio/video?** It can send bytes; codecs, framing, synchronization, latency policy and service integration are application work, not a built-in media engine.

**Why can local ws work while packaged wss fails?** Check the packaged trust bundle, DNS/certificate names, network and build configuration. Plain local ws does not test TLS.

## 13. Manual checks

Verify text/Unicode/emoji echo, binary echo, rejection of non-object Send Json input, forced disconnect and reconnect, application resubscription, no retries after manual Disconnect, GameInstance cleanup and your real WSS/auth endpoint. Echoes or application ACKs validate the corresponding round trip.

The guide is checked against current public headers and implementation. Wiring schematics are instructions for creating your own Blueprints, not importable assets or a new runtime acceptance report.
