# Getting Started

## Requirements

| Requirement | Details |
|---|---|
| Node.js | 16 or newer |
| OS | Linux, macOS, Windows (all protocols, including `ping`). See [[Platform-Support]] |
| Prebuilt binaries | `linux-x64`, `linux-arm64`, `darwin-arm64`, `darwin-x64`, `win32-x64` |
| Build tools (only if no prebuilt binary matches) | Linux: `gcc`, `make`, `python3`. macOS: Xcode Command Line Tools, `python3`. Windows: Visual Studio Build Tools (C++), `python3` |

## Install

```bash
npm install pingflux
```

The package includes a small native C addon for ICMP. `node-gyp-build` uses a prebuilt binary when one matches your platform. Otherwise it compiles the addon from source during install.

## Your first monitor

```ts
import { Pingflux } from "pingflux";

const pf = new Pingflux();

pf.watch({ protocol: "https", url: "amirvoid12.ir", interval: 10000 });
pf.watch({ protocol: "tcp",   url: "amirvoid12.ir:443" });
pf.watch({ protocol: "dns",   url: "amirvoid12.ir" });

pf.on("up",          (e) => console.log("UP",    e.target, `${e.latency}ms`));
pf.on("slow",        (e) => console.log("SLOW",  e.target, `${e.latency}ms`));
pf.on("down",        (e) => console.log("DOWN",  e.target));
pf.on("probe_error", (e) => console.log("ERROR", e.target, e.error));
```

## Options

### `new Pingflux(options?)`

| Option | Type | Default | Description |
|---|---|---|---|
| `threshold` | `number` | `1000` | Latency in ms above which a `slow` event is emitted |
| `retry` | `number` | `1` | Retries on failure before emitting `down` or `probe_error` |

### `pf.watch(target)`

| Field | Type | Default | Description |
|---|---|---|---|
| `protocol` | `Protocol` | required | `http`, `https`, `tcp`, `udp`, `dns`, `ping` |
| `url` | `string` | required | Format depends on the protocol, see [[Protocols]] |
| `interval` | `number` | `5000` | Probe interval in ms |
| `threshold` | `number` | global | Per-target override |
| `retry` | `number` | global | Per-target override |

`watch()` returns `true` when monitoring started, and `false` if the same `protocol + url` is already being watched.

## Next steps

- [[Protocols]] for the target format of each protocol
- [[Events]] for the event payload
- [[ICMP-Ping]] if you want to use `ping`
