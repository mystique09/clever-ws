# clever-ws (`v0.2.1`)

> [!WARNING]
> **Experimental — Not Production-Ready.** This library targets CleverLang `0.4` (beta) and implements a custom pure-CleverLang RFC 6455 WebSocket client/server over a pure-CleverLang TLS 1.3 stack that has not undergone a formal security audit. CleverLang's native `Net` runtime is currently POSIX-only (Linux/macOS), and APIs may change before `1.0`. Use for experimentation, learning, and prototyping rather than production workloads.

Pure CleverLang RFC 6455 WebSocket **client & multi-client server** library (`ws://` over plain TCP and `wss://` over pure-CleverLang TLS 1.3 via `tls13`).

- **Zero `unsafe`**, **zero `extern`** in `src/*.clvr`
- **Concurrent Multi-Client `WsHub` Server**: non-blocking `Net.poller()` event loop with incremental per-peer HTTP/1.1 Upgrade & RFC 6455 frame state machines, per-peer outbound write queues (`txBuf`) with a 512 KiB slow-consumer backpressure ceiling (`HUB_SLOW_CONSUMER_MAX_TX_BYTES`, inspectable via `peerPendingTxBytes` / `hubPeerPendingTxBytes`), **rooms** (`joinRoom`/`leaveRoom`), and zero-reencode **broadcast** (`broadcastAll`/`broadcastRoom`)
- **M:N `suspend` Async API**: `wsConnectAsync`, `wsAcceptAsync`, `sendTextAsync`, `sendBinaryAsync`, `recvMessageAsync`, and non-poisoning `recvFrameAsyncTimeout` / `recvMessageAsyncTimeout` built on CleverLang's native `std.async`
- **Non-Poisoning Timeout Reads**: `recvFrameTimeout` / `recvMessageTimeout` (sync) and `recvFrameAsyncTimeout` / `recvMessageAsyncTimeout` (async) return `Ok(null)` on timeout without poisoning `WsStream` (plain TCP or TLS 1.3) or losing partial frame/fragment state—ideal for long-lived `wss://` clients with periodic heartbeats
- **Fluent Builders**: `wsClient(url)` (with `.caAnchor(...)`, `.caAnchors(...)`, `.nowSecs(...)`) and `wsServer()` for clean, declarative configuration
- **Full RFC 6455 + RFC 3174 compliance**: SHA-1 `Sec-WebSocket-Accept`, 7/16/64-bit payload lengths, XOR masking, fragmented message reassembly with interleaved Ping/Pong/Close, auto-Pong, and TLS 1.3 (`wss://`)
- **Specification Laws**: 41 custom property-based & deterministic laws (`155` total with prelude/std: `149` ok, `0` failed via `clever test src/laws.clvr --n 100`)

## Quickstart

### Fluent Client (`wsClient`)

```clever
import clever_ws.*

fun runClient(net: &mut Net, rng: &mut Rng, out: &mut Out): U64 {
  val connRes = wsClient("ws://127.0.0.1:8080/chat")
    .header("Authorization", "Bearer my-token")
    .subprotocol("chat.v1")
    .maxPayload(1048576u64)
    .timeoutMs(5000u64)
    .connect(net, rng)

  var conn = when (connRes) {
    is Ok -> connRes.value.share()
    is Err -> {
      out.println("connect failed: ${connRes.error}")
      return 1u64
    }
  }

  conn.sendText(net, rng, "Hello from clever-ws v0.2.1!")

  val recvRes = conn.recvMessage(net, rng)
  when (recvRes) {
    is Ok -> {
      val msg = recvRes.value.share()
      when (msg) {
        is WsMessage.Text -> out.println("received: ${msg.text}")
        is WsMessage.Binary -> out.println("binary (${msg.bytes.len} bytes)")
        is WsMessage.Close -> out.println("closed: ${msg.code} ${msg.reason}")
        else -> {}
      }
    }
    is Err -> out.println("recv error: ${recvRes.error}")
  }

  conn.sendClose(net, rng, CLOSE_NORMAL, "bye")
  conn.close(net)
  0u64
}
```

For `wss://`, add one or more DER-encoded CA trust anchors via `.caAnchor(caDerBytes)` or `.caAnchors(caDerList)`, and set the current Unix timestamp via `.nowSecs(unixSecs)` for TLS 1.3 certificate validity checks:

```clever
val connRes = wsClient("wss://echo.example.com/ws")
  .caAnchors(caDerList)
  .nowSecs(currentUnixSecs)
  .timeoutMs(10000u64)
  .connect(net, rng)
```

### Non-Poisoning Timeout Reads (Long-Lived Clients & Heartbeat Loops)

Use `recvMessageTimeout` (sync) or `recvMessageAsyncTimeout` (`suspend` async) when polling a long-lived `ws://` or `wss://` connection while sending periodic heartbeats. On read timeout, both return `Ok(null)` without poisoning the underlying TCP/TLS stream (`conn.isOpen()` stays `true`) and preserve any already-buffered partial frame bytes or in-progress fragmented message state:

```clever
// Synchronous heartbeat + receive loop
while (conn.isOpen()) {
  val r = conn.recvMessageTimeout(net, rng, 250u64)
  when (r) {
    is Ok -> {
      val msg = r.value.share()
      if (msg != null) {
        // Handle WsMessage.Text / Binary / Pong / Close
      }
      // On Ok(null), timed out cleanly — check heartbeat timer and send heartbeat if due
    }
    is Err -> break
  }
}
```

And asynchronously with `std.async`:

```clever
suspend fun gatewayLoop(conn: &mut WsConn, net: &mut Net, clock: &mut Clock, rng: &mut Rng) {
  while (conn.isOpen()) {
    val r = conn.recvMessageAsyncTimeout(net, clock, rng, 250u64)
    when (r) {
      is Ok -> {
        val msg = r.value.share()
        if (msg != null) {
          // Dispatch message
        }
      }
      is Err -> break
    }
  }
}
```

### Multi-Client Multiplayer / Room Server (`WsHub`)

`WsHub` handles hundreds or thousands of simultaneous WebSocket clients in a single non-blocking `Net.poller()` event loop:

```clever
import clever_ws.*

fun runChatHub(net: &mut Net, out: &mut Out): U64 {
  val hubRes = wsServer()
    .bindAddr("0.0.0.0")
    .port(8080u64)
    .subprotocol("chat.v1")
    .maxPayload(1048576u64)
    .autoPong(true)
    .maxConnections(4096u64)
    .listenHub(net)

  var hub = when (hubRes) {
    is Ok -> hubRes.value.share()
    is Err -> {
      out.println("listenHub failed: ${hubRes.error}")
      return 1u64
    }
  }

  while (true) {
    val events = hub.poll(net, 50u64)
    for (i in 0u64 until events.len) {
      val ev = events[i].share()
      when (ev) {
        is WsEvent.Connected -> {
          hub.joinRoom(ev.connId, "lobby")
          hub.sendText(net, ev.connId, "Welcome to lobby!")
        }
        is WsEvent.Message -> {
          // Relay to everyone else in "lobby" (excluding sender)
          hub.broadcastRoom(net, "lobby", ev.msg, ev.connId)
        }
        is WsEvent.Disconnected -> {
          // Peer is automatically removed from all rooms
          out.println("peer ${ev.connId} left (${ev.code}: ${ev.reason})")
        }
        is WsEvent.Error -> {
          out.println("peer ${ev.connId} error: ${ev.reason}")
        }
      }
    }
  }

  hub.shutdown(net)
  0u64
}
```

### `suspend` Async Client & Server (`std.async`)

Use CleverLang's native M:N coroutine scheduler for async WebSocket tasks:

```clever
import clever_ws.*

suspend fun asyncClientTask(net: &mut Net, rng: &mut Rng): Result<String, String> {
  val connRes = wsClient("ws://127.0.0.1:8080/ws")
    .subprotocol("echo.v1")
    .connectAsync(net, rng)

  var conn = when (connRes) {
    is Ok -> connRes.value.share()
    is Err -> return Err(connRes.error.share())
  }

  val s = conn.sendTextAsync(net, rng, "hello async!")
  when (s) {
    is Ok -> {}
    is Err -> { conn.close(net); return Err(s.error.share()) }
  }

  val r = conn.recvMessageAsync(net, rng)
  conn.close(net)
  when (r) {
    is Ok -> when (r.value) {
      is WsMessage.Text -> Ok(r.value.text.share())
      else -> Err("unexpected message kind")
    }
    is Err -> Err(r.error.share())
  }
}

suspend fun asyncAcceptOne(server: &WsServer, net: &mut Net, rng: &mut Rng) {
  val accRes = wsAcceptAsync(server, net)
  when (accRes) {
    is Ok -> {
      var conn = accRes.value.share()
      val r = conn.recvMessageAsync(net, rng)
      when (r) {
        is Ok -> when (r.value) {
          is WsMessage.Text -> { conn.sendTextAsync(net, rng, r.value.text) }
          is WsMessage.Binary -> { conn.sendBinaryAsync(net, rng, r.value.bytes) }
          else -> {}
        }
        is Err -> {}
      }
      conn.close(net)
    }
    is Err -> {}
  }
}
```

## Verification

```powershell
$env:CLEVER_CACHE = "$HOME\.clever"
clever lock --accept
clever check src/conn.clvr
clever check src/hub.clvr
clever check src/async_conn.clvr
clever check src/builder.clvr
clever check examples/loopback_test.clvr
clever check examples/hub_multi_client_test.clvr
clever test src/laws.clvr --n 100
```

### Windows / Linux Notes

- **Linux / macOS**: `clever c examples/loopback_test.clvr --exe -o loopback_test` links directly against CleverLang's bundled POSIX `Net` runtime.
- **Windows**: Set `$env:CLEVER_CACHE = "$HOME\.clever"` when calling `clever`. `clever check`, `clever test`, and `clever c --caps=host` run natively on Windows; because CleverLang 0.4.3's bundled `clever_io.c` targets POSIX (`arpa/inet.h`), use **WSL2 / Linux / macOS** for `clever c --exe`, or link `--caps=host` C output against a Winsock2 host harness.

## Module Layout

| File | Responsibility |
|---|---|
| `src/clever_ws.clvr` | Root package overview |
| `src/sha1.clvr` | RFC 3174 SHA-1 (`sha1Bytes`, `sha1Hex`) and RFC 6455 `computeAcceptKey` |
| `src/frame.clvr` | RFC 6455 opcodes, close codes, `applyMask`, `encodeFrame`, `tryDecodeFrame`, `WsFragmentAssembler` |
| `src/handshake.clvr` | `parseWsUrl`, client & server HTTP/1.1 Upgrade codecs and validators |
| `src/transport.clvr` | `WsStream` over plain TCP, TLS 1.3 (`wss://`), and accepted server sockets |
| `src/conn.clvr` | `WsConfig`, `WsConn`, `WsServer`, `wsConnect`/`wsConnectUrl`, `wsListen`/`wsAccept`, `recvFrameTimeout`/`recvMessageTimeout` |
| `src/hub.clvr` | Concurrent non-blocking `WsHub` over `Net.poller()`, rooms, broadcast, 512 KiB slow-consumer backpressure (`peerPendingTxBytes`), and sans-I/O peer state machine |
| `src/async_conn.clvr` | `suspend` async API (`wsConnectAsync`, `wsAcceptAsync`, `sendTextAsync`, `sendBinaryAsync`, `recvMessageAsync`, `recvFrameAsyncTimeout`, `recvMessageAsyncTimeout`) |
| `src/builder.clvr` | Fluent `WsClientBuilder` (`wsClient`, `caAnchor`, `caAnchors`, `nowSecs`) and `WsServerBuilder` (`wsServer`) |
| `src/laws.clvr` | 41 custom property-based & deterministic RFC 3174 / RFC 6455 / `WsHub` / builder laws |
| `examples/loopback_test.clvr` | End-to-end TCP loopback client <-> server test suite |
| `examples/hub_multi_client_test.clvr` | 3-client concurrent `WsHub` rooms/broadcast/auto-Pong/close TCP loopback test |

## License

Licensed under the [MIT License](LICENSE).
