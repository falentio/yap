---
title: T3 Code — How the Realtime WebSocket Actually Works
category: technology
tags: [t3-code, websocket, effect-ts, event-sourcing, realtime, backpressure, reconnect, architecture]
status: complete
created: 2026-11-16
updated: 2026-11-16
sources:
  - https://github.com/pingdotgg/t3code/tree/32ecd71726fee16f335484c1f95cbce126d461f6/apps/server/src
  - https://github.com/pingdotgg/t3code/blob/32ecd71726fee16f335484c1f95cbce126d461f6/docs/internals/connection-runtime.md
  - https://github.com/pingdotgg/t3code/blob/32ecd71726fee16f335484c1f95cbce126d461f6/apps/server/src/ws.ts
  - https://github.com/pingdotgg/t3code/blob/32ecd71726fee16f335484c1f95cbce126d461f6/apps/server/src/orchestration-v2/LiveStreamBudget.ts
  - https://github.com/pingdotgg/t3code/blob/32ecd71726fee16f335484c1f95cbce126d461f6/apps/server/src/persistence/OrchestrationEventStore.ts
  - https://github.com/pingdotgg/t3code/blob/32ecd71726fee16f335484c1f95cbce126d461f6/apps/server/src/orchestration-v2/EventSink.ts
  - https://github.com/pingdotgg/t3code/blob/32ecd71726fee16f335484c1f95cbce126d461f6/packages/client-runtime/src/connection/supervisor.ts
  - https://github.com/pingdotgg/t3code/blob/32ecd71726fee16f335484c1f95cbce126d461f6/packages/client-runtime/src/rpc/client.ts
  - https://github.com/pingdotgg/t3code/blob/32ecd71726fee16f335484c1f95cbce126d461f6/packages/client-runtime/src/state/threads.ts
confidence: high
---

# T3 Code — How the Realtime WebSocket Actually Works

## TL;DR

- **One socket, one protocol.** Everything realtime rides a single `GET /ws` Effect-RPC endpoint in JSON over text frames; terminal bytes, thread streams, shell streams, and every command share it. There is no SSE, no separate terminal socket, no socket.io ([ws.ts:3276](https://github.com/pingdotgg/t3code/blob/32ecd71726fee16f335484c1f95cbce126d461f6/apps/server/src/ws.ts#L3276)).
- **Realtime is event-sourced replay, not fan-out of diffs.** A subscription is `snapshot | cursor-replay` → `{kind:"synchronized"}` → live tail, off a SQLite event log whose in-process `PubSub` is published only after the write transaction commits.
- **Backpressure is end-to-end and it fails loudly.** Effect RPC only pulls the next item after the client acks; the server additionally coalesces (50 ms / 512 updates), and when the live buffer exceeds 1 000 items or 8 MiB it errors the stream with "resume from the last received sequence" instead of dropping frames.
- **The client's realtime work is mostly reconnect arithmetic, not message diffing.** Full-jitter doubling backoff from 1 s to 5 min with no attempt cap, a 5 s ping against a 15 s pong deadline, plus a "silent socket" probe that asks the host over HTTP whether the socket is dead.

## Context

Asked 2026-11-16: *how does T3 Code handle WebSocket/realtime?* This is a deeper, transport-level companion to [T3 Code — Server, Desktop, Web, and Mobile Architecture](./t3-code-client-server-architecture.md), which stops at "a 185-method WS RPC contract". Read against `github.com/pingdotgg/t3code` @ `32ecd71726fee16f335484c1f95cbce126d461f6` (2026-10-30, shallow clone at `~/.pi/source/github.com-pingdotgg-t3code@main`), by two delegated codebase scouts plus hand-verification of every constant quoted below. All paths resolve at that commit.

## The channels, side by side

| Channel | Path | Protocol | Used for | Realtime? |
|---|---|---|---|---|
| App socket | `GET /ws` | Effect RPC, JSON over WS text frames | 185 methods: commands + all durable streams | yes, bidirectional |
| MCP | `POST /mcp` | `McpProtocol.v2025_06_18` (streamable HTTP) | agent/tool access to the same server | per-request; `text/event-stream` responses |
| Guest share | `/api/guest/stream`, `/api/guest/command-output` | SSE with `: ping` heartbeats | read-only share links | one-way, deliberately dumb |
| Relay | outbound HTTPS to `infra/relay` | HTTP publish | environment links, awareness | not app traffic after bootstrap |

Sources: `apps/server/src/mcp/McpHttpServer.ts:1139`, `apps/server/src/guest/http.ts:97-122`, `apps/server/src/relay/AgentAwarenessRelay.ts:493`. The terminal is **not** a channel of its own: `terminalAttach` / `terminalObserve` are ordinary streaming methods on `/ws` (`apps/server/src/ws.ts:3008-3020`).

## Upgrading: version gate, then a ticket, then a socket-local server

The route is a plain router entry. It never returns HTML — it returns `request.upgrade` wrapped in the RPC protocol:

```text
GET /ws?orchestrationProtocol=2&wsTicket=…&dpop=…
  ├─ protocol mismatch?  → HTTP 426 {code:"orchestration_protocol_incompatible"}   ws.ts:3282-3290
  ├─ EnvironmentAuth.authenticateWebSocketUpgrade(request, "rpc")                  ws.ts:3295
  │    ├─ one-time WS ticket (browser) + DPoP proof in the query string            auth/EnvironmentAuth.ts:1230-1273
  │    └─ else cookie / bearer header                                              sessions.verifyWebSocketToken
  ├─ per-socket  RpcServer.make(ServerWsRpcGroup, WS_RPC_SERVER_OPTIONS)  forkScoped
  │    ├─ Protocol: withTerminalOutputWindow(...)      ← the ack window decorator   ws.ts:3311
  │    ├─ RpcAuthorization.layer(session.scopes, …)    ← per-method scope check    auth/RpcAuthorization.ts:278
  │    └─ RpcSerialization.layerJson                                              ws.ts:559
  └─ acquireUseRelease(markConnected, rpcEffect, markDisconnected)                ws.ts:3372-3386
       └─ races  sessions.awaitInvalidation(sessionId)  ← revoking a session closes live sockets
```

Three consequences worth naming:

- **No application-level ping/pong on the server.** Liveness is socket lifetime plus session invalidation; the only keepalive the server emits anywhere is the guest SSE heartbeat. The Effect RPC protocol itself answers `Ping` with `Pong` (`.repos/effect-smol/packages/effect/src/rpc/RpcServer.ts:806`), so the client's ping loop has something to hit — but the *server* never initiates one and has no idle timeout.
- **Compression is a Node-layer decision.** `perMessageDeflate: true` with context takeover deliberately left on — `ws` only honours `threshold` when takeover is off, so T3 chose compression ratio over the threshold knob (`apps/server/src/server.ts:306-330`).
- **A socket-level defect is contained.** `WS_RPC_SERVER_OPTIONS = {disableTracing: true, disableFatalDefects: true}` exists so one bad frame ends bounded pending requests instead of killing the connection (`apps/server/src/ws.ts:3261-3265`).

## The subscription handshake

Every durable stream (thread, shell, terminal metadata, terminal output) composes the same way — `rpcInitialItems(...) |> concat(completionMarker) |> concat(eventStreamFrom(cursor))` (`apps/server/src/ws.ts:870-877`):

```mermaid
sequenceDiagram
    participant C as Client (client-runtime)
    participant W as /ws RpcServer
    participant S as OrchestrationEventStore
    participant P as PubSub (in-process)

    C->>W: subscribe(afterSequence=lastSequence, requestCompletionMarker)
    W->>S: PubSub.subscribe(committed)  ← subscribe BEFORE reading high-water
    W->>S: latestApplicationSequence
    alt replay within budget
        S-->>W: events (afterSequence, highWater]
        W-->>C: {kind:"event", sequence, event} × n
    else snapshot mode
        S-->>W: projection + snapshotSequence
        W-->>C: {kind:"snapshot", snapshotSequence, projection}
    end
    W-->>C: {kind:"synchronized"}               ← barrier, client flips to "live"
    loop live tail
        S->>P: publishCommitted (after commit only)
        P-->>W: event
        W-->>C: {kind:"event", sequence, event}
        C->>W: ack (Effect RPC)
    end
```

The frame schema is a four-variant union (`packages/contracts/src/orchestrationV2.ts:3832-3856`): `synchronized` (barrier), `snapshot` (with `snapshotSequence`, projection, optional history cursor), `event` (`sequence` + domain event), and an unknown-forward-compat variant that lets an old client skip a new event type instead of wedging.

**Why subscribe before reading the high-water mark.** `streamProjectedApplicationEvents` takes `PubSub.subscribe(committedEvents)` and only then `latestSequence`, then streams `replay(→highWater) ++ live(filter sequence > highWater)` (`apps/server/src/persistence/OrchestrationEventStore.ts:712-741`). Overlap is dropped by sequence, so the join has no gap and no duplicate.

## Cursors are budgets, not promises

Resume is best-effort by design: past the budget the server silently downgrades to a fresh snapshot rather than shipping a giant replay.

| Stream | Item cap | Byte cap | On overflow | Source |
|---|---|---|---|---|
| Thread replay | 128 events | 1 MiB encoded, 1 MiB raw payload | snapshot | `orchestration-v2/ThreadStream.ts:18-22,96-113` |
| Shell replay | 1 000 sequence gap | 8 MiB raw payload (summed in SQL) | snapshot | `apps/server/src/ws.ts:580-582,715-742` |
| Live stream buffer | 1 000 items | 8 MiB serialized | **error** `LiveStreamBufferError` | `orchestration-v2/LiveStreamBudget.ts:10-24,69-86` |
| Terminal per-request window | 8 chunks | 64 KiB | ack window blocks the pull | `terminal/OutputProtocol.ts:10-13` |
| Command output | 100 ms min frame, 500 ms replace | 16 KiB pending append | send whole tail instead | `orchestration-v2/CommandOutputHub.ts:31-41` |

Two asymmetries are intentional and worth copying:

- **Replay overflow degrades; live overflow fails.** A resume that is too big simply costs the client a snapshot. A *live* subscriber that cannot keep up gets `LiveStreamBufferError("The live event buffer is full. Resume from the last received sequence.")` — a self-describing error that tells the client exactly which cursor to resume from, instead of silently dropping frames and leaving the UI quietly wrong.
- **A retained `create` event forces snapshot**, and unknown/upgraded row types are *skipped* rather than fatal, so one bad row cannot poison every resubscribe (`apps/server/src/ws.ts:944-955,828-834`).

## Commit-then-publish, single-lane

The event source is a SQLite `orchestration_events` log plus an unbounded in-process `PubSub` (`apps/server/src/persistence/OrchestrationEventStore.ts:104-106,287`). Publication is ordered by construction:

```text
Orchestrator.dispatch  ──KeyedLock(thread)──►  idempotent: existing receipt → stored revent/result
        │
        ▼
EventSink.commitCommand  (one transaction)
        receipt insert → event append → projection fold → outbox enqueue
        │
        ▼  publishLane = Semaphore.make(1)      "reordered publication makes clients drop earlier sequences"
   runOutcomes.record → eventStore.publishCommitted(events) → publishLiveEvents(events)
```

`apps/server/src/orchestration-v2/EventSink.ts:240-262`. Two invariants fall out of it: subscribers never see uncommitted state, and a subscriber can rely on monotonic `sequence` — which is exactly what makes the client's "drop anything at or below the applied sequence" rule safe.

## Backpressure: ack-driven pull, plus three coalescers

Effect RPC's server sends a `Chunk` and does not pull the next item until the client acks (`.repos/effect-smol/packages/effect/src/rpc/RpcServer.ts:409-452`). On top of that baseline T3 stacks three smoothing layers:

| Layer | Window | Key | Effect |
|---|---|---|---|
| Thread live coalescer | 50 ms, 512 pending | `threadId/runId/type` (+ streaming assistant message id) | collapses streaming token updates |
| Shell live coalescer | 50 ms, 512 | per-entity latest | keeps the *latest* full state per key, drops intermediate |
| Terminal window | 8 chunks / 64 KiB | per RPC request | injects its own ack when the window is not full, so one slow terminal cannot starve the socket |

Sources: `orchestration-v2/ThreadLiveEventCoalescer.ts:18-27`, `orchestration-v2/ShellStream.ts:39-43`, `apps/server/src/ws.ts:1077-1085`, `terminal/OutputProtocol.ts:15-73`.

Terminal output additionally has an 8 MiB queue budget that triggers a `resync` (replay the retained tail) instead of ever dropping the client — the same "never silently lose, always resynchronize" stance as the live budget (`terminal/OutputProtocol.ts:90-190`, `terminal/Manager.ts:97,853,1591`).

## The client half: reconnect arithmetic

`packages/client-runtime` owns one connection per environment; React only reads atoms. Transport retry lives in exactly one place, `connection/supervisor.ts`, so N views sharing an environment cannot start N reconnect loops (`docs/internals/connection-runtime.md`).

| Constant | Value | Why |
|---|---|---|
| `RETRY_BASE_DELAY_MS` | 1 000 | doubling from here |
| `RETRY_MAX_DELAY_MS` | 300 000 (5 min) | a flapping server should not be hammered all day |
| jitter | delay = `min(max, base·2^(n+1))`, then halved + random half | full jitter; without it every client of a restarted server returns in the same second |
| attempt cap | none | — |
| `BACKOFF_RESET_AFTER_MS` | 30 000 | reset the ladder only after a connection *stayed* up |
| `PING_TIMEOUT` | 15 s (ping every 5 s) | busy server, not dead server |
| `SOCKET_OPEN_TIMEOUT` | 15 s | per attempt |
| establishment budget | `15 s × routes`, +75 s if a route reaches "synchronizing" | a cold server with a big DB is not dead |
| `ROUTE_CHECK_TIMEOUT_MS` / head start | 2 500 / 500 | parallel route probing |
| `BETTER_ROUTE_CHECK_INTERVAL_MS` | 60 000 | re-evaluate LAN/tailnet while connected |
| `REMOTE_SILENT_SOCKET_AFTER` | 2 500 ms (LAN/loopback: immediately) | one lost packet can stall a live remote socket |

Sources: `connection/supervisor.ts:42-68,141-154`, `rpc/protocol.ts:8-12`, `rpc/session.ts:227-238`, `connection/driver.ts:49-55`.

**Two independent liveness detectors.** The RPC ping covers the ordinary case and flips `pingTimedOut`, which turns the user-facing message into "`<host> stopped responding for 15s`". The second exists because a probe can hang: after 500 ms of an unanswered probe the supervisor re-asks the *host* over fresh HTTP every second, and if the host answers while `inboundFrames` has not moved, the socket is dead regardless of what `navigator.onLine` claims (`connection/supervisor.ts:53-59,667-699`, `rpc/session.ts:192-224`). That is the case the OS produces by killing a suspended socket with no close event.

**Resubscription is stream replacement, not message replay.** `subscribeDynamic` merges `SubscriptionRef.changes(supervisor.session)` with a foreground-wakeup stream and applies `Stream.switchMap`: a new session (or an app-foreground wakeup) tears down the RPC stream and reopens it with `afterSequence: lastSequence, requestCompletionMarker: true` (`rpc/client.ts:249-300,391-401`, `state/threads.ts:1009-1023`). Transport failures inside a subscription do **not** retry locally — they log and park until the next session appears (`rpc/client.ts:333-352`). Domain failures retry at `250 ms · 2ⁿ` capped at 30 s; authorization failures do not retry.

| Client-side state | Where the cursor lives | Reconnect consequence |
|---|---|---|
| Live authority | in-memory `lastSequence` per thread/shell | drives `afterSequence` on resubscribe |
| Warm start | IndexedDB `t3code:connection-runtime` (`shell`, `thread`), 500 ms settle / 10 s min spacing | paint before the socket opens |
| Snapshot record | `snapshotSequence` inside the cached record | rejects events older than the cached snapshot |
| Optimistic edits | pending overlay filtered by `sequence` vs `snapshot.snapshotSequence` | authoritative snapshot removes the overlay; dropped in `finally` on failure — no durable rollback log |
| Subscriber sharing | `Atom.family` per `environmentId:threadId` | N components, one stream; `Atom.setIdleTTL(0)` on thread atoms drops it at last unmount |

Sources: `state/threads.ts:229-278,429-502,603-609,1040-1090`, `apps/web/src/connection/storage.ts:43-48,814-857`, `state/threadLifecycle.ts:26-46,80-104`.

Reconnect idempotence is one line of policy: an applied item whose `sequence <= lastSequence` is skipped, and a `snapshot` older than the current `snapshotSequence` is ignored — so an overlapping replay after reconnect is a no-op rather than a duplicate (`state/threads.ts:482-502`, `state/shell.ts:241-251`).

**Commands are not queued offline.** `requestGuarded` fails with `EnvironmentRpcUnavailableError("… is not connected.")` when `supervisor.session` is `Option.none` (`rpc/client.ts:130-147`). The only "queue" in the product is the server-side conversational one (`dispatchMode: {type:"queue_after_active"}`), which itself needs a live socket. A message typed while disconnected is a toast, not an outbox entry.

## Failure-mode cheat sheet

| Symptom | Server behaviour | Client behaviour |
|---|---|---|
| Client protocol too old | HTTP 426 before upgrade | shows "update this client"; never opens a socket |
| Session revoked / credential deadline | `awaitInvalidation` closes the socket, scope stops every per-socket fiber | supervisor reconnects with a fresh ticket |
| Replay too large | silent downgrade to snapshot | `snapshotSequence` resets the cursor; no gap |
| Live subscriber too slow | `LiveStreamBufferError` | resume from last received sequence |
| Terminal viewer too slow | 8 MiB queue overflow → `resync` with retained tail | replays tail; never disconnected |
| Socket killed with no close event | — (server sees a dead peer eventually) | 500 ms probe → per-second host check → replace socket |
| Reportedly offline but loopback works | — | probes anyway; a failed probe alone reconnects |
| Tab hidden | subscriptions keep streaming | visibility does not pause anything; foreground triggers probe + optional resubscribe |

## Open questions

- **No per-connection concurrency cap.** `RpcServer.make` defaults `concurrency` to `"unbounded"` and T3 passes only the two disable flags. Probe: open N sockets each subscribing to every thread and watch SQLite read amplification.
- **Whether `Interrupt` releases the retained 8 MiB promptly.** Depends on Effect RPC scope teardown, unexercised. Probe: interrupt a subscription with an unacked chunk in flight, assert `LiveStreamBudget.used.retainedSerializedBytes === 0`.
- **perMessageDeflate with context takeover under ack latency.** Static reading cannot say whether compression state and ack pacing interact badly. Probe: run the ws load test with deflate on vs off and compare frame latency.
- **Browser tab throttling vs the 5 s ping.** A hidden tab's timers clamp; whether that can manufacture a false `pingTimedOut` is unmeasured. Probe: hide a tab 60 s on a live session, then read `session.inboundFrames`.
- **Device/preview streams** (`state/device/stream.ts`, `preview/serverBrowserStream.ts`) carry their own ticket and reconnect logic that was only skimmed.

## Related

- [T3 Code — Server, Desktop, Web, and Mobile Architecture](./t3-code-client-server-architecture.md) — the surface-level map this file drills into: four shells, one server, 185 RPC methods.
- [T3 Code × pi — How an Orchestrator Drives the pi Coding Agent Over RPC](./t3-code-pi-coding-agent-integration.md) — where the assistant tokens on this socket come from (a detached `pi --mode rpc` child and its extension).
- [Effect v4 @effect/rpc — Deep Dive](./effect-v4-rpc.md) — the `RpcGroup`/`Chunk`/`Ack` machinery the ack-driven backpressure rides on.
- [oRPC — Contract-First SSE Subscription Contracts](./orpc-contract-first-sse-subscription-contract.md) — the SSE alternative: one-way, no acks, browser-native resume.
- [Pusher — Server, Durable Objects, and Channel Architecture](./pusher-server-durable-objects-architecture.md) — the managed pub/sub opposite: the broker owns fan-out and backpressure.

## Changelog

- 2026-11-16 — created. Two delegated codebase scouts over `github.com/pingdotgg/t3code` @ `32ecd71726fee16f335484c1f95cbce126d461f6`, both report findings verified against the checkout by hand (every constant in the tables above re-read at the cited line).
