# nats

English | [简体中文](README.zh-CN.md)

Pure-Lin NATS text protocol client library built on `std.net` and `lin-community/tls`, featuring a decoupled streaming protocol codec, `NATS/1.0` headers (`HPUB`/`HMSG`), publish/subscribe, request-reply, `Flush` support, and a unified plaintext / TLS 1.3 transport.

## Features

- **Decoupled Pure In-Memory Protocol Codec**
  - Supports all 12 NATS text protocol operations: `INFO`, `CONNECT`, `PUB`, `HPUB`, `SUB`, `UNSUB`, `MSG`, `HMSG`, `PING`, `PONG`, `+OK`, `-ERR`.
  - Complete `NATS/1.0` header parsing and formatting (`Headers`, multi-value keys, case-insensitive lookup, status & description lines such as `NATS/1.0 503 No Responders`).
  - Streaming buffered `Decoder` (server-to-client `ServerOp`) and `ClientDecoder` (client-to-server `ClientOp`) handling arbitrary partial/chunked frames, with in-place `mem.Move` buffer compaction.
- **TCP / TLS 1.3 Client over `std.net`**
  - Unified `Transport { Plain(TcpStream); Tls(TlsStream) }` layer with zero-copy plaintext reads/writes and pure-Lin TLS 1.3 encryption.
  - NATS `tls://` / STARTTLS upgrade after the initial `INFO` frame via `Options.tlsEnabled`; servers advertising `tls_required: true` reject plaintext clients and clients never downgrade to plaintext when TLS fails.
  - TLS certificate chain and hostname verification are enabled by default; supply `Options.tlsRootCaPem` for a custom CA bundle, `Options.tlsServerName` for an explicit SNI/hostname check.
  - Full `INFO` / `CONNECT` / `PING` / `PONG` handshake with optional token/user/password auth and `verbose` (`+OK`) mode.
  - High-level API: `Connect`, `ConnectWithOptions`, `Publish`, `PublishRequest`, `PublishWithHeaders`, `PublishRequestWithHeaders`, `PublishMsg`, `Subscribe`, `QueueSubscribe`, `Unsubscribe`, `UnsubscribeAfter`, `NextMsg`, `NextMsgFor`, `Request`, `RequestWithHeaders`, `Flush`, `Ping`, `Close`.
  - Automatic `PONG` response to server-initiated `PING` frames and FIFO buffering of interleaved messages during `Flush` / `NextMsgFor`.
  - IPv4 and IPv6 loopback/remote connections via `net.Resolve` + `TcpStream.ConnectWith`.
- **Pure-Lin Boundary**
  - Pure Lin packages only (`std` + pure-Lin `lin-community/tls` + `lin-community/smart-socket`); full offline test suite including in-process loopback TCP and TLS 1.3 mock NATS server tests.
- **`smart-socket ^0.2.3` High-Performance Transport Adapter** (`src/smart_transport.lin`, `@file:When(BuildTarget.HAS_NET)`)
  - `NatsServerProtocol` (`Protocol[ServerOp]`) and `NatsClientProtocol` (`Protocol[ClientOp]`) using SIMD `ReadBuffer` `\r\n` scanning and zero-copy payload probing.
  - Immutable `SharedBytes` zero-copy `PUB`/`HPUB`/`MSG` encoding, batching, and multi-session fan-out (`EncodeNatsPubShared`, `EncodeNatsHPubShared`, `EncodeNatsMsgShared`, `EncodeNatsBatchShared`, `BroadcastNatsShared`).
  - Idle `PING\r\n` heartbeat plugins (`NatsHeartbeatPlugin` / `NatsServerHeartbeatPlugin`), bounded backpressure (`SmartTransportOptions`), TLS 1.3 `CustomTransport` hooks (`WrapTlsCustomTransport`, `WithNatsTlsServer`), and `SmartNatsServer` / `SmartNatsClient`.

## Recent Changes (`0.1.6`)

- Added zero-allocation wire APIs (`0 breaking`): `MsgSpan`, `DecodeMsgSpan`, `DecodeMsgSpanWithLimit`, `EncodePubInto`, `EncodeHPubInto`, `EncodeMsgInto`, and `FormatHeadersInto`.
- Switched `Decoder.ParseServerOp` and `NatsServerProtocol.decode` to a zero-intermediate-alloc `MSG`/`HMSG` slice fast path (eliminating per-frame control-line `String`/`SplitFields` allocations), switched `EncodeNatsPubShared`/`EncodeNatsHPubShared` to single-buffer `SharedBytes.FromOwned`, added zero-alloc case-insensitive `Headers.Get`/`GetAll`/`Del`, and added reusable `Client.writeBuf`.

## Benchmarks (`0.1.5` → `0.1.6`, Apple M6 `aarch64-macos`, `Lin 0.22.0-rc.1`)

Measured with `lin bench . --samples 5 --time 200ms`:

| Benchmark | `0.1.5` Baseline | `0.1.6` | Throughput (`0.1.6`) | Allocs (`0.1.6`) | Speedup |
| --- | ---: | ---: | ---: | ---: | ---: |
| `BenchDecodeMsgSpan1KB` vs `BenchDecodeMsg1KB` | 1.1 us (4 allocs) | **135.0 ns** | **7.26 GB/s** | **0 B / 0** | **8.15×** |
| `BenchDecodeHMsgSpan1KB` vs `BenchDecodeHMsgHeaders1KB` | 2.0 us (6 allocs) | **266.8 ns** | **3.99 GB/s** | **0 B / 0** | **7.50×** |
| `BenchEncodePubInto1KB` vs `BenchEncodePub1KB` | 351.2 ns (1 alloc) | **208.9 ns** | **4.57 GB/s** | **0 B / 0** | **1.68×** |
| `readbuffer_decode` (`NatsServerProtocol`) | 1.0 us (4 allocs) | **603.9 ns** | **90.0 MB/s** | 63 B / 3 | **1.66×** |
| `BenchDecodeMsg1KB` (`Decoder`) | 1.1 us (4 allocs) | **757.2 ns** | **1.29 GB/s** | 1.0 KB / 3 | **1.45×** |
| `BenchEncodeHPubInto1KB` vs `BenchEncodeHPubHeaders1KB` | 1.0 us (4 allocs) | **718.7 ns** | **1.33 GB/s** | **0 B / 0** | **1.39×** |
| `BenchEncodeHPubHeaders1KB` | 1.0 us (4 allocs) | **788.5 ns** | **1.21 GB/s** | 2.1 KB / 2 | **1.27×** |
| `shared_bytes_pub` (`EncodeNatsPubShared`) | 537.6 ns (4 allocs) | **457.7 ns** | **66.7 MB/s** | 128 B / 3 | **1.17×** |
| `BenchDecodeHMsgHeaders1KB` (`Decoder`) | 2.0 us | **1.8 us** | **603.6 MB/s** | 1.3 KB / 6 | **1.11×** |
| `BenchEncodePub1KB` | 351.2 ns | **321.5 ns** | **2.97 GB/s** | 2.0 KB / 1 | **1.09×** |

## Installation

Add `lin-community/nats` to your `lin.toml`:

```toml
[dependencies]
"lin-community/nats" = "0.1.6"
```

Requires Lin `>=0.22.0`. Dependency: `lin-community/tls >=0.5.0`.

Then fetch and build:

```bash
lin fetch
lin build
```

## Quick Start

### Publish, Subscribe & Request-Reply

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

All TLS options (`tlsEnabled`, `tlsServerName`, `tlsRootCaPem`) carry backward-compatible defaults, so existing `Options{ ... }` struct literals keep compiling with TLS disabled.

### Streaming Protocol Codec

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

## Limitations

- **TLS client authentication**: `lin-community/tls` currently performs server-authenticated TLS 1.3; client certificate (mTLS) presentation is not supported yet.
- **Receive safety limits**: control lines are capped at 4096 bytes, header blocks at 65536 bytes, and payloads at 64 MiB. Frames exceeding these limits fail with `NatsError.kind == .Protocol`.
- **Strict subject validation**: encoding rejects empty tokens, control/whitespace bytes, and wildcards in publish/reply subjects (`SUB` allows whole-token `*` and a final `>` only).

## Development

```bash
lin fetch .
lin fmt --check .
lin check --deny-warnings .
lin test --no-cache -v .
lin test --no-cache --race .
lin bench . --samples 5 --time 200ms
```

## License

[Apache-2.0](LICENSE)
