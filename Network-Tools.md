# Network Tools

Two helpers that are not part of the monitor: a traceroute and a TCP port scanner. Both never block the event loop, and both are also available from the command line, see [[CLI]].

```ts
import { traceRoute, scanPorts, parsePorts } from "pingflux";
```

## `traceRoute(target, options?)`

Sends ICMP echo requests with a growing TTL. Every router that drops the packet answers with Time Exceeded, which reveals the hop. It never throws; problems come back in `error`.

```ts
const r = await traceRoute("1.1.1.1", { maxHops: 20, timeout: 800 });
// { target: "1.1.1.1", address: "1.1.1.1", reached: true,
//   hops: [{ ttl: 1, address: "192.168.1.1", latency: 1.2 }, ...] }
```

| Option | Default | Meaning |
|---|---|---|
| `maxHops` | `30` | Give up after this many hops (1 to 255) |
| `timeout` | `1000` | Wait per hop in ms |

| Result field | Meaning |
|---|---|
| `address` | The IP address that was probed after DNS resolution, `null` if the name did not resolve |
| `reached` | `true` when the destination itself answered |
| `hops[].address` | The router (or destination) that answered, `null` for a silent hop |
| `hops[].latency` | Round trip to that hop in ms, `null` for a silent hop |
| `hops[].error` | Why a hop did not answer normally, for example `ERR_TIMEOUT` |
| `error` | Set when the trace could not run at all (no ICMP socket, unknown host) |

The trace ends early when a router says the destination is unreachable, and at once when the probe cannot be sent at all, so a broken setup shows one error and not thirty lines. It needs the same ICMP access as `ping`, see [[ICMP-Ping]].

## `scanPorts(host, ports, options?)`

A TCP connect scan: a port is **open** when the connection succeeds, **closed** when it is refused and **filtered** when nothing answers within the timeout.

```ts
const results = await scanPorts("127.0.0.1", "22,80,8000-8010", { timeout: 500 });
// [{ port: 22, state: "open", latency: 1.1 }, { port: 80, state: "closed", latency: null }, ...]
```

`ports` is a string (`"22,80,8000-8010"`) or an array of numbers. The host is resolved once, so an unknown host is an error and not a list of filtered ports.

| Option | Default | Meaning |
|---|---|---|
| `timeout` | `1000` | Wait per port in ms |
| `concurrency` | `100` | Connections in flight at once (1 to 1000) |

`parsePorts("22,80,8000-8010")` is the parser on its own. It returns the sorted, unique ports and throws a `RangeError` for anything outside 1 to 65535 or a malformed list.

Only scan hosts you own or are allowed to test.
