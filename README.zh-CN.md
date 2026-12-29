# nats

[English](README.md) | 简体中文

基于 `std.net` 与 `lin-community/tls` 的纯 [Lin](https://github.com/linlang-dev/lin) NATS 文本协议客户端库，提供解耦的流式协议编解码器、`NATS/1.0` 消息头（`HPUB`/`HMSG`）、发布/订阅、请求-响应（Request/Reply）、`Flush` 支持，以及统一的明文 / TLS 1.3 传输层。

## 特性

- **解耦的纯内存协议编解码器**
  - 支持全部 12 种 NATS 文本协议指令：`INFO`、`CONNECT`、`PUB`、`HPUB`、`SUB`、`UNSUB`、`MSG`、`HMSG`、`PING`、`PONG`、`+OK`、`-ERR`。
  - 完整的 `NATS/1.0` 消息头解析与格式化（`Headers`、多值键、大小写不敏感查找、状态与描述行如 `NATS/1.0 503 No Responders`）。
  - 流式缓冲 `Decoder`（服务端到客户端 `ServerOp`）与 `ClientDecoder`（客户端到服务端 `ClientOp`），支持任意分片/粘包帧，并使用原地 `mem.Move` 压缩读缓冲。
- **基于 `std.net` 的 TCP / TLS 1.3 客户端**
  - 统一 `Transport { Plain(TcpStream); Tls(TlsStream) }` 传输层，明文零拷贝读写并支持纯 Lin TLS 1.3 加密。
  - 通过 `Options.tlsEnabled` 在初始 `INFO` 帧后升级为 NATS `tls://` / STARTTLS；服务端声明 `tls_required: true` 时拒绝明文连接，TLS 失败绝不降级回明文。
  - 默认开启 TLS 证书链与主机名校验；可通过 `Options.tlsRootCaPem` 传入自定义 CA 证书包，通过 `Options.tlsServerName` 覆盖 SNI/主机名校验。
  - 完整 `INFO` / `CONNECT` / `PING` / `PONG` 握手，支持可选 token/用户名密码认证与 `verbose`（`+OK`）模式。
  - 高层 API：`Connect`、`ConnectWithOptions`、`Publish`、`PublishRequest`、`PublishWithHeaders`、`PublishRequestWithHeaders`、`PublishMsg`、`Subscribe`、`QueueSubscribe`、`Unsubscribe`、`UnsubscribeAfter`、`NextMsg`、`NextMsgFor`、`Request`、`RequestWithHeaders`、`Flush`、`Ping`、`Close`。
  - 对服务端 `PING` 自动回复 `PONG`，并在 `Flush` / `NextMsgFor` 期间以 FIFO 方式缓冲交错到达的消息。
  - 通过 `net.Resolve` + `TcpStream.ConnectWith` 支持 IPv4 与 IPv6 连接。
- **纯 Lin 边界**
  - 仅依赖标准库与纯 Lin 包 `lin-community/tls`、`lin-community/smart-socket`；提供完整的离线测试套件，含进程内回环 TCP 与 TLS 1.3 Mock NATS 服务端测试。
- **`smart-socket ^0.2.3` 高性能传输适配器**（`src/smart_transport.lin`，`@file:When(BuildTarget.HAS_NET)`）
  - `NatsServerProtocol`（`Protocol[ServerOp]`）与 `NatsClientProtocol`（`Protocol[ClientOp]`），基于 `ReadBuffer` SIMD `\r\n` 扫描与零拷贝载荷探测。
  - 提供基于 `SharedBytes` 的零拷贝 `PUB`/`HPUB`/`MSG` 编码、批量合并与多会话扇出广播（`EncodeNatsPubShared`、`EncodeNatsHPubShared`、`EncodeNatsMsgShared`、`EncodeNatsBatchShared`、`BroadcastNatsShared`）。
  - 内置空闲 `PING\r\n` 心跳插件（`NatsHeartbeatPlugin` / `NatsServerHeartbeatPlugin`）、有界背压配置（`SmartTransportOptions`）、TLS 1.3 `CustomTransport` 钩子（`WrapTlsCustomTransport`、`WithNatsTlsServer`）及 `SmartNatsServer` / `SmartNatsClient`。

## 近期变更（`0.1.6`）

- 新增零分配协议编解码 API（`0 breaking`）：`MsgSpan`、`DecodeMsgSpan`、`DecodeMsgSpanWithLimit`、`EncodePubInto`、`EncodeHPubInto`、`EncodeMsgInto` 与 `FormatHeadersInto`。
- `Decoder.ParseServerOp` 与 `NatsServerProtocol.decode` 切换为零中间分配的 `MSG`/`HMSG` 切片快速路径（消除每帧控制行 `String`/`SplitFields` 分配）；`EncodeNatsPubShared`/`EncodeNatsHPubShared` 改为单缓冲 `SharedBytes.FromOwned`；`Headers.Get`/`GetAll`/`Del` 实现零分配大小写不敏感匹配；`Client` 新增可复用 `writeBuf`。

## 基准测试（`0.1.5` → `0.1.6`，Apple M6 `aarch64-macos`，`Lin 0.22.0-rc.1`）

测试命令：`lin bench . --samples 5 --time 200ms`：

| 基准项 | `0.1.5` 基线 | `0.1.6` | 吞吐（`0.1.6`） | 分配（`0.1.6`） | 加速比 |
| --- | ---: | ---: | ---: | ---: | ---: |
| `BenchDecodeMsgSpan1KB` 对比 `BenchDecodeMsg1KB` | 1.1 us（4 allocs） | **135.0 ns** | **7.26 GB/s** | **0 B / 0** | **8.15×** |
| `BenchDecodeHMsgSpan1KB` 对比 `BenchDecodeHMsgHeaders1KB` | 2.0 us（6 allocs） | **266.8 ns** | **3.99 GB/s** | **0 B / 0** | **7.50×** |
| `BenchEncodePubInto1KB` 对比 `BenchEncodePub1KB` | 351.2 ns（1 alloc） | **208.9 ns** | **4.57 GB/s** | **0 B / 0** | **1.68×** |
| `readbuffer_decode`（`NatsServerProtocol`） | 1.0 us（4 allocs） | **603.9 ns** | **90.0 MB/s** | 63 B / 3 | **1.66×** |
| `BenchDecodeMsg1KB`（`Decoder`） | 1.1 us（4 allocs） | **757.2 ns** | **1.29 GB/s** | 1.0 KB / 3 | **1.45×** |
| `BenchEncodeHPubInto1KB` 对比 `BenchEncodeHPubHeaders1KB` | 1.0 us（4 allocs） | **718.7 ns** | **1.33 GB/s** | **0 B / 0** | **1.39×** |
| `BenchEncodeHPubHeaders1KB` | 1.0 us（4 allocs） | **788.5 ns** | **1.21 GB/s** | 2.1 KB / 2 | **1.27×** |
| `shared_bytes_pub`（`EncodeNatsPubShared`） | 537.6 ns（4 allocs） | **457.7 ns** | **66.7 MB/s** | 128 B / 3 | **1.17×** |
| `BenchDecodeHMsgHeaders1KB`（`Decoder`） | 2.0 us | **1.8 us** | **603.6 MB/s** | 1.3 KB / 6 | **1.11×** |
| `BenchEncodePub1KB` | 351.2 ns | **321.5 ns** | **2.97 GB/s** | 2.0 KB / 1 | **1.09×** |

## 安装

在 `lin.toml` 中添加依赖：

```toml
[dependencies]
"lin-community/nats" = "0.1.6"
```

要求 Lin `>=0.22.0`。依赖：`lin-community/tls >=0.5.0`。

然后拉取并构建：

```bash
lin fetch
lin build
```

## 快速开始

### 发布、订阅与请求-响应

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

### TLS 1.3（STARTTLS / `tls://`）

```lin
import nats

pub fun ConnectTls(pemPath: String) -> Unit ! String {
	var opts = nats.Options.Default()
	opts.host = "broker.internal"
	opts.port = 4222
	opts.tlsEnabled = true
	opts.tlsServerName = "broker.internal" // 可选 SNI/主机名覆盖
	opts.tlsRootCaPem = readRootCa(pemPath) // 可选自定义 CA 证书包
	let client = try nats.Client.ConnectWithOptions(opts)
	// ... 通过加密连接发布/订阅
}
```

全部 TLS 选项（`tlsEnabled`、`tlsServerName`、`tlsRootCaPem`）均提供向后兼容默认值，既有 `Options{ ... }` 结构体字面量仍可默认以明文编译运行。

### 流式协议编解码

```lin
import nats

pub fun ParseChunks() {
	var dec = nats.Decoder.New()
	dec.FeedString("MSG demo 1 5\r\nhe")
	// 帧未完整 -> 返回 .Ok(.None) 且保留缓冲数据
	dec.FeedString("llo\r\n")
	if let .Ok(.Some(.Msg(msg))) = dec.DecodeNext() {
		Println("${msg.subject}: ${msg.payload}")
	}
}
```

## 限制

- **TLS 客户端双向认证**：`lin-community/tls` 当前仅支持服务端认证的 TLS 1.3，暂不支持客户端证书（mTLS）。
- **接收安全上限**：控制行上限 4096 字节，消息头块上限 65536 字节，载荷上限 64 MiB；超限帧返回 `NatsError.kind == .Protocol`。
- **严格 subject 校验**：编码阶段拒绝空段、控制/空白字符以及发布/回复 subject 中的通配符（`SUB` 仅允许整段 `*` 与末尾 `>`）。

## 开发与测试

```bash
lin fetch .
lin fmt --check .
lin check --deny-warnings .
lin test --no-cache -v .
lin test --no-cache --race .
lin bench . --samples 5 --time 200ms
```

## 许可证

[Apache-2.0](LICENSE)
