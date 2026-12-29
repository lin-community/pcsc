# pcsc

English | [简体中文](README.zh-CN.md)

Cross-platform PC/SC smart card transport for Lin implementing **`iso7816.CardTransport`** via dynamic library loading (`dynload 0.1.5`) over `PCSC.framework` (macOS), `libpcsclite.so.1` (Linux), and `winscard.dll` (Windows).

## Features

- **Exact `iso7816.CardTransport` implementation**: `PcscTransport` plugs directly into `iso7816.CardSession[PcscTransport]` (`Transmit`, `Atr`, `Reset`).
- **Dynamic loading via `dynload 0.1.5`**: No hard-linked OS libraries; resolves `LIN_PCSC_LIB` or platform defaults cleanly across native and cross-compiled targets.
- **OS-accurate scalar/pointer C ABI**: Per-OS PC/SC scalar typedefs (`DWORD`, `LONG`, `SCARDCONTEXT`, `SCARDHANDLE`) and raw-buffer `SCARD_IO_REQUEST` encoding (zero structs passed by value across FFI).
- **Compliant boundary**: Intended solely for authorized smart card communication, ATR inspection, and standard ISO 7816-4 APDU exchange.

## Installation

```toml
[dependencies]
"lin-community/pcsc" = "^0.1.0"
```

## License

Licensed under the Apache License, Version 2.0. See [LICENSE](LICENSE).
