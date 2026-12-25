# clever-ws

Pure CleverLang RFC 6455 WebSocket **client & server** library (`ws://` over plain TCP and `wss://` over pure-CleverLang TLS 1.3 via `tls13`).

- **Zero `unsafe`**, **zero `extern`** in `src/*.clvr`
- **RFC 3174 SHA-1** + **RFC 6455 §1.3** `Sec-WebSocket-Accept` derivation
- **Full RFC 6455 binary framing**: 7-bit, 16-bit (`126`), and 64-bit (`127`) payload lengths, XOR masking/unmasking, strict RSV/control-frame/mask-direction enforcement
- **Fragmented message reassembly** (`WsFragmentAssembler`) including interleaved Ping/Pong/Close control frames mid-fragmentation
- **HTTP/1.1 Upgrade handshake** for both clients (`wsConnect`, `wsConnectUrl`) and servers (`wsListen`, `wsAccept`) with case-insensitive header parsing and subprotocol negotiation
- **TLS 1.3 (`wss://`)** client transport via CleverLang's sans-I/O `tls13` package

## Quickstart

### Client

```clever
import clever_ws.*

fun runClient(net: &mut Net, rng: &mut Rng, out: &mut Out): U64 {
  val connRes = wsConnectUrl(net, rng, "ws://127.0.0.1:8080/chat")
  var conn = when (connRes) {
    is Ok -> connRes.value.share()
    is Err -> {
      out.println("connect failed: ${connRes.error}")
      return 1u64
    }
  }

  val sent = conn.sendText(net, rng, "Hello from clever-ws!")
  when (sent) {
    is Ok -> {}
    is Err -> { conn.close(net); return 1u64 }
  }

  val recvRes = conn.recvMessage(net, rng)
  when (recvRes) {
    is Ok -> {
      val msg = recvRes.value.share()
      when (msg) {
        is WsMessage.Text -> out.println("echo: ${msg.text}")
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

For `wss://`, configure TLS 1.3 CA trust anchors via `WsConfig`:

```clever
var anchors = Buf<Bytes>()
anchors.push(caDerBytes)
val cfg = defaultWsConfig().withCaAnchors(anchors)
val connRes = wsConnectUrlWith(net, rng, "wss://echo.example.com/ws", cfg)
```

### Server

```clever
import clever_ws.*

fun runEchoServer(net: &mut Net, rng: &mut Rng, out: &mut Out): U64 {
  val srvRes = wsListen(net, 8080u64)
  var server = when (srvRes) {
    is Ok -> srvRes.value.share()
    is Err -> {
      out.println("listen failed: ${srvRes.error}")
      return 1u64
    }
  }

  val accRes = wsAccept(server, net)
  var conn = when (accRes) {
    is Ok -> accRes.value.share()
    is Err -> {
      server.close(net)
      out.println("accept failed: ${accRes.error}")
      return 1u64
    }
  }

  // `recvMessage` automatically replies Pong to Ping and echoes Close on shutdown.
  val r = conn.recvMessage(net, rng)
  when (r) {
    is Ok -> {
      val msg = r.value.share()
      when (msg) {
        is WsMessage.Text -> { conn.sendText(net, rng, msg.text) }
        is WsMessage.Binary -> { conn.sendBinary(net, rng, msg.bytes) }
        else -> {}
      }
    }
    is Err -> {}
  }

  conn.close(net)
  server.close(net)
  0u64
}
```

## Verification

```powershell
$env:CLEVER_CACHE = "$HOME\.clever"
clever lock --accept
clever check src/conn.clvr
clever check examples/loopback_test.clvr
clever test src/laws.clvr --n 100
```

## Module Layout

| File | Responsibility |
|---|---|
| `src/clever_ws.clvr` | Root package overview |
| `src/sha1.clvr` | RFC 3174 SHA-1 (`sha1Bytes`, `sha1Hex`) and RFC 6455 `computeAcceptKey` |
| `src/frame.clvr` | RFC 6455 opcodes, close codes, `applyMask`, `encodeFrame`, `tryDecodeFrame`, `WsFragmentAssembler` |
| `src/handshake.clvr` | `parseWsUrl`, client & server HTTP/1.1 Upgrade codecs and validators |
| `src/transport.clvr` | `WsStream` over plain TCP, TLS 1.3 (`wss://`), and accepted server sockets |
| `src/conn.clvr` | `WsConfig`, `WsConn`, `WsServer`, `wsConnect`/`wsConnectUrl`, `wsListen`/`wsAccept` |
| `src/laws.clvr` | Property-based and RFC 3174 / RFC 6455 specification test laws |
| `examples/loopback_test.clvr` | Full end-to-end TCP loopback client <-> server test suite |
