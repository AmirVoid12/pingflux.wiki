# pingflux

A lightweight, event-driven network diagnostics and observability SDK for Node.js.

Point it at a host, pick a protocol, set an interval. It runs probes in the background and emits events when a target is **up**, **down**, **slow**, or **broken**.

> **Platform support:** Linux (x64, arm64), **macOS** (Apple Silicon and Intel) and Windows (x64). `ping` (ICMP) needs no root or Administrator rights on macOS and Windows, and on most Linux systems. See [[Platform-Support]].

## Quick start

```bash
npm install pingflux
```

```ts
import { Pingflux, ping } from "pingflux";

const pf = new Pingflux({ threshold: 500, retry: 2 });

pf.watch({ protocol: "https", url: "amirvoid12.ir" });
pf.watch({ protocol: "ping", url: "1.1.1.1" });

pf.on("up",   (e) => console.log(`${e.target} is up (${e.latency}ms)`));
pf.on("down", (e) => console.log(`${e.target} is down`));

// one-off answer with loss and jitter, optionally through a specific interface
const r = await ping("1.1.1.1", { count: 5, interface: "en0" });
console.log(r.stats);
```

## Pages

| Page | What is inside |
|---|---|
| [[Getting-Started]] | Install, first monitor, requirements |
| [[Protocols]] | `http`, `https`, `tcp`, `udp`, `dns`, `ping` at a glance |
| [[Events]] | `up`, `down`, `slow`, `probe_error`, `change` and the event payload |
| [[Platform-Support]] | What works where, macOS details |
| [[ICMP-Ping]] | How the ICMP backend works, permissions, errors |
| [[Ping-API]] | The standalone `ping()` function, `interface` option |
| [[Native-Addon]] | Building, prebuilds, source layout |
| [[Testing]] | Test suites, CI matrix, verifying a platform |
| [[Troubleshooting]] | Common problems and fixes |
| [[Roadmap]] | What is done and what is planned |

## Links

- [GitHub repository](https://github.com/AmirVoid12/pingflux)
- [npm package](https://www.npmjs.com/package/pingflux)
- [Report an issue](https://github.com/AmirVoid12/pingflux/issues)
