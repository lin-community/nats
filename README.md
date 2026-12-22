# nats

Pure-Lin NATS text protocol client library built on `std.net` and `lin-community/tls`, featuring a decoupled streaming protocol codec, `NATS/1.0` headers (`HPUB`/`HMSG`), publish/subscribe, request-reply, `Flush` support, and a unified plaintext / TLS 1.3 transport.

基于 `std.net` 与 `lin-community/tls` 的纯 [Lin](https://github.com/linlang-dev/lin) NATS 文本协议客户端库，提供解耦的流式协议编解码器、`NATS/1.0` 消息头（`HPUB`/`HMSG`）、发布/订阅、请求-响应（Request/Reply）、`Flush` 支持，以及统一明文 / TLS 1.3 传输层。

---

## Features / 特性

- **Decoupled Pure In-Memory Protocol Codec / 解耦的纯内存协议编解码器**
  - Supports all 12 NATS text protocol operations: `INFO`, `CONNECT`, `PUB`, `HPUB`, `SUB`, `UNSUB`, `MSG`, `HMSG`, `PING`, `PONG`, `+OK`, `-ERR`.
  - Complete `NATS/1.0` header parsing and formatting (`Headers`, multi-value keys, case-insensitive lookup, status & description lines such as `NATS/1.0 503 No Responders`).
  - Streaming buffered `Decoder` (server-to-client `ServerOp`) and `ClientDecoder` (client-to-server `ClientOp`) handling arbitrary partial/chunked frames, with offset compaction of the read buffer.
- **TCP / TLS 1.3 Client over `std.net` / 基于 `std.net` 的 TCP / TLS 1.3 客户端**
  - Unified `Transport { Plain(TcpStream); Tls(TlsStream) }` layer with zero-copy plaintext reads/writes and pure-Lin TLS 1.3 encryption.
  - NATS `tls://` / STARTTLS upgrade after the initial `INFO` frame via `Options.tlsEnabled`; servers advertising `tls_required: true` reject plaintext clients and clients never downgrade to plaintext when TLS fails.
  - TLS certificate chain and hostname verification are enabled by default; supply `Options.tlsRootCaPem` for a custom CA bundle, `Options.tlsServerName` for an explicit SNI/hostname check.
  - Full `INFO` / `CONNECT` / `PING` / `PONG` handshake with optional token/user/password auth and `verbose` (`+OK`) mode.
  - High-level API: `Connect`, `ConnectWithOptions`, `Publish`, `PublishRequest`, `PublishWithHeaders`, `PublishRequestWithHeaders`, `PublishMsg`, `Subscribe`, `QueueSubscribe`, `Unsubscribe`, `UnsubscribeAfter`, `NextMsg`, `NextMsgFor`, `Request`, `RequestWithHeaders`, `Flush`, `Ping`, `Close`.
  - Automatic `PONG` response to server-initiated `PING` frames and FIFO buffering of interleaved messages during `Flush` / `NextMsgFor`.
  - IPv4 and IPv6 loopback/remote connections via `net.Resolve` + `TcpStream.ConnectWith`.
- **Zero External Dependencies / 零外部依赖**
  - Pure Lin packages only (`std` + pure-Lin `lin-community/tls`); full offline test suite including in-process loopback TCP and TLS 1.3 mock NATS server tests.

---

## Installation / 安装

Add `lin-community/nats` to your `lin.toml` / 在 `lin.toml` 中添加依赖：

```toml
[dependencies]
"lin-community/nats" = "^0.1.1"
```

Then fetch and build / 拉取并构建：

```bash
lin fetch
lin build
```

---

## Quick Start / 快速开始

### Publish, Subscribe & Request-Reply / 发布、订阅与请求-响应

```lin
import nats

pub fun Main() -> I64 {
	var client = match nats.Client.Connect("127.0.0.1", 4222) {
		.Ok(c) => c
		.Err(e) => {
			Println("Connect failed: ${e}")
			return 1
		}
	}
	defer { client.Close() }

	let sub = match client.Subscribe("events.*") {
		.Ok(s) => s
		.Err(e) => {
			Println("Subscribe failed: ${e}")
			return 1
		}
	}

	_ = client.Publish("events.hello", "hello from lin")
	if let .Ok(msg) = client.NextMsgFor(sub.sid) {
		Println("${msg.subject}: ${msg.payload}")
	}

	var hdrs = nats.Headers.New()
	hdrs.Add("X-Trace-Id", "abc-123")
	if let .Ok(reply) = client.RequestWithHeaders("svc.echo", hdrs, "ping") {
		Println("Reply: ${reply.payload}")
	}

	_ = client.Unsubscribe(sub.sid)
	_ = client.Flush()
	0
}
```

### TLS 1.3 (STARTTLS / `tls://`)

```lin
import nats

pub fun ConnectTls(pemPath: String) -> Unit ! String {
	var opts = nats.Options.Default()
	opts.host = "broker.internal"
	opts.port = 4222
	opts.tlsEnabled = true
	opts.tlsServerName = "broker.internal" // optional SNI/hostname override
	opts.tlsRootCaPem = readRootCa(pemPath) // optional custom CA bundle
	let client = try nats.Client.ConnectWithOptions(opts)
	// ... publish/subscribe over the encrypted transport
}
```

All new TLS options (`tlsEnabled`, `tlsServerName`, `tlsRootCaPem`) carry backward-compatible defaults, so existing `Options{ ... }` struct literals keep compiling with TLS disabled.

### Streaming Protocol Codec / 流式协议编解码

```lin
import nats

pub fun ParseChunks() {
	var dec = nats.Decoder.New()
	dec.FeedString("MSG demo 1 5\r\nhe")
	// Incomplete frame -> returns .Ok(.None) without losing buffered bytes
	dec.FeedString("llo\r\n")
	if let .Ok(.Some(.Msg(msg))) = dec.DecodeNext() {
		Println("${msg.subject}: ${msg.payload}")
	}
}
```

---

## Limitations / 限制

- **TLS client authentication / 客户端双向认证**: `lin-community/tls` currently performs server-authenticated TLS 1.3; client certificate (mTLS) presentation is not supported yet.
- **Receive safety limits / 接收安全上限**: control lines are capped at 4096 bytes, header blocks at 65536 bytes, and payloads at 64 MiB. Frames exceeding these limits fail with `NatsError.kind == .Protocol`.
- **Strict subject validation / 严格 subject 校验**: encoding rejects empty tokens, control/whitespace bytes, and wildcards in publish/reply subjects (`SUB` allows whole-token `*` and a final `>` only).

## Development / 开发与测试

```bash
lin fetch .
lin fmt --check .
lin check --deny-warnings .
lin test --no-cache -v .
lin test --no-cache --race .
lin bench . --samples 5 --time 200ms
```

## License / 许可证

[Apache-2.0](LICENSE)
