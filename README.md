# nats

Pure-Lin NATS text protocol client library built on `std.net`, featuring a decoupled streaming protocol codec, `NATS/1.0` headers (`HPUB`/`HMSG`), publish/subscribe, request-reply, and `Flush` support.

基于 `std.net` 的纯 [Lin](https://github.com/linlang-dev/lin) NATS 文本协议客户端库，提供解耦的流式协议编解码器、`NATS/1.0` 消息头（`HPUB`/`HMSG`）、发布/订阅、请求-响应（Request/Reply）与 `Flush` 支持。

---

## Features / 特性

- **Decoupled Pure In-Memory Protocol Codec / 解耦的纯内存协议编解码器**
  - Supports all 12 NATS text protocol operations: `INFO`, `CONNECT`, `PUB`, `HPUB`, `SUB`, `UNSUB`, `MSG`, `HMSG`, `PING`, `PONG`, `+OK`, `-ERR`.
  - Complete `NATS/1.0` header parsing and formatting (`Headers`, multi-value keys, case-insensitive lookup, status & description lines such as `NATS/1.0 503 No Responders`).
  - Streaming buffered `Decoder` (server-to-client `ServerOp`) and `ClientDecoder` (client-to-server `ClientOp`) handling arbitrary partial/chunked frames.
- **TCP Client over `std.net` / 基于 `std.net` 的 TCP 客户端**
  - Full `INFO` / `CONNECT` / `PING` / `PONG` handshake with optional token/user/password auth and `verbose` (`+OK`) mode.
  - High-level API: `Connect`, `ConnectWithOptions`, `Publish`, `PublishRequest`, `PublishWithHeaders`, `PublishRequestWithHeaders`, `PublishMsg`, `Subscribe`, `QueueSubscribe`, `Unsubscribe`, `UnsubscribeAfter`, `NextMsg`, `NextMsgFor`, `Request`, `RequestWithHeaders`, `Flush`, `Ping`, `Close`.
  - Automatic `PONG` response to server-initiated `PING` frames and FIFO buffering of interleaved messages during `Flush` / `NextMsgFor`.
- **Zero External Dependencies / 零外部依赖**
  - Pure Lin standard library only; full offline test suite including in-process loopback TCP mock NATS server tests.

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

- **No TLS upgrade / 不支持 TLS 升级**: the client always connects over plain TCP. Even when the server advertises `tls_required: true` in `INFO` or `ConnectOptions.tlsRequired` is set, `Client.ConnectWithOptions` does not perform the NATS TLS handshake; use a TLS-terminating proxy/tunnel or a separate `std.tls` transport when TLS is required.
- **Receive safety limits / 接收安全上限**: control lines are capped at 4096 bytes, header blocks at 65536 bytes, and payloads at 64 MiB. Frames exceeding these limits fail with `NatsError.kind == .Protocol`.
- **Strict subject validation / 严格 subject 校验**: encoding rejects empty tokens, control/whitespace bytes, and wildcards in publish/reply subjects (`SUB` allows whole-token `*` and a final `>` only).

## Development / 开发与测试

```bash
lin fmt --check .
lin check --deny-warnings .
lin test --no-cache -v .
```

## License / 许可证

[Apache-2.0](LICENSE)
