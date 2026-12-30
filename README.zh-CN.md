# pcsc

[English](README.md) | 简体中文

面向 Lin（`>=0.22.0-rc.1`）的跨平台 PC/SC 智能卡读卡器传输层，基于 `dynload` 动态加载 macOS `PCSC.framework`、Linux `libpcsclite.so.1` 与 Windows `winscard.dll`，完整实现 **`iso7816.CardTransport`**。

## 特性

- **完整实现 `iso7816.CardTransport`**：`PcscTransport` 可直接接入 `iso7816.CardSession[PcscTransport]`（`Transmit`、`Atr`、`Reset`）。
- **基于 `dynload` 动态加载**：无硬链接 OS 库依赖，支持 `LIN_PCSC_LIB` 环境变量覆盖与跨平台交叉编译检查。
- **跨系统精确标量/指针 C ABI**：按 OS 适配 `DWORD`/`LONG`/`SCARDCONTEXT`/`SCARDHANDLE` 与 `SCARD_IO_REQUEST` 字节编码，零值传递结构体跨 FFI。
- **合规边界**：仅用于合法授权的智能卡通信、ATR 读取与标准 ISO 7816-4 APDU 交互。

## 安装

```toml
[dependencies]
"lin-community/pcsc" = "^0.1.2"
```

## 性能基准

在 `lin bench --opt speed --samples 5 --time 200ms .`（`Lin 0.22.0-rc.1`，`aarch64-macos`）下实测：

| 基准测试 | 优化前（`0.1.1`） | 优化后（`0.1.2`） | 加速比 | B/op | allocs/op |
| --- | ---: | ---: | ---: | ---: | ---: |
| `BenchParseMultiString` | 963.6 ns (8a) | 515.6 ns (4a) | 1.87x | 176 B | 4 |
| `BenchEncodeIoRequest` | 242.7 ns (2a) | 209.2 ns (2a) | 1.16x | 64 B | 2 |

## 许可证

采用 Apache License 2.0 许可证，详见 [LICENSE](LICENSE)。
