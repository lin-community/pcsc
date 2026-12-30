# pcsc

English | [简体中文](README.zh-CN.md)

Cross-platform PC/SC smart card transport for Lin (`>=0.22.0-rc.1`) implementing **`iso7816.CardTransport`** via dynamic library loading (`dynload`) over `PCSC.framework` (macOS), `libpcsclite.so.1` (Linux), and `winscard.dll` (Windows).

## Features

- **Exact `iso7816.CardTransport` implementation**: `PcscTransport` plugs directly into `iso7816.CardSession[PcscTransport]` (`Transmit`, `Atr`, `Reset`).
- **Dynamic loading via `dynload`**: No hard-linked OS libraries; resolves `LIN_PCSC_LIB` or platform defaults cleanly across native and cross-compiled targets.
- **OS-accurate scalar/pointer C ABI**: Per-OS PC/SC scalar typedefs (`DWORD`, `LONG`, `SCARDCONTEXT`, `SCARDHANDLE`) and raw-buffer `SCARD_IO_REQUEST` encoding (zero structs passed by value across FFI).
- **Compliant boundary**: Intended solely for authorized smart card communication, ATR inspection, and standard ISO 7816-4 APDU exchange.

## Installation

```toml
[dependencies]
"lin-community/pcsc" = "^0.1.2"
```

## Benchmarks

Measured with `lin bench --opt speed --samples 5 --time 200ms .` (`Lin 0.22.0-rc.1`, `aarch64-macos`):

| Benchmark | Before (`0.1.1`) | After (`0.1.2`) | Speedup | B/op | allocs/op |
| --- | ---: | ---: | ---: | ---: | ---: |
| `BenchParseMultiString` | 963.6 ns (8a) | 515.6 ns (4a) | 1.87x | 176 B | 4 |
| `BenchEncodeIoRequest` | 242.7 ns (2a) | 209.2 ns (2a) | 1.16x | 64 B | 2 |

## License

Licensed under the Apache License, Version 2.0. See [LICENSE](LICENSE).
