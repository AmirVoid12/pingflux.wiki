# Ping API

`ping()` is a standalone function for one answer instead of a monitor. It exposes what the `ping` protocol keeps internal: TTL, estimated hop count and, for several packets, loss and latency statistics.

```ts
import { ping } from "pingflux";

const r = await ping("1.1.1.1", { count: 5, timeout: 1000 });

console.log(r.ok, r.address, r.latency, r.ttl, r.hops);
console.log(r.stats); // { sent, received, lossPercent, min, max, avg, jitter }
```

It **never throws**. Every failure comes back as `ok: false` with an `error`.

## Options

| Option | Type | Default | Description |
|---|---|---|---|
| `timeout` | `number` | `2000` | Per-packet timeout in ms (1 to 60000) |
| `count` | `number` | `1` | Packets sent one after the other (1 to 64) |
| `ttl` | `number` | `0` | IP TTL / hop limit of the outgoing packets (1 to 255). `0` keeps the system default. A low value makes a router answer with Time Exceeded |
| `interface` | `string` | routing table | Send through one network interface (`"en0"`, `"eth0"`) |

Out-of-range numbers are clamped; values that are not numbers fall back to the default.

### `interface`

| OS | Mechanism | Privileges |
|---|---|---|
| macOS | `IP_BOUND_IF` / `IPV6_BOUND_IF` with `if_nametoindex()` | none |
| Linux | `SO_BINDTODEVICE` | none from kernel 5.7, otherwise `CAP_NET_RAW` |
| Windows | not supported | returns `ERR_INTERFACE_UNSUPPORTED` |

The name must be 1 to 15 characters of letters, digits and `_ . : @ -`. Anything else is rejected before a packet is sent. Use it to test one link on a machine with several, for example Wi-Fi against a VPN:

```ts
const wifi = await ping("1.1.1.1", { interface: "en0", count: 3 });
const vpn  = await ping("10.0.0.1", { interface: "utun3" });
```

## Result

| Field | Description |
|---|---|
| `ok` | `true` when the **last** packet got a reply |
| `target` | The target exactly as passed in |
| `address` | The IP that was probed after DNS resolution, `null` if resolution failed |
| `latency` | Round trip of the last packet in ms, `null` on failure |
| `ttl` | TTL (IPv4) or hop limit (IPv6) of the last reply, `null` where the OS does not expose it |
| `hops` | Estimated hops: nearest initial TTL of 64, 128 or 255 minus `ttl` |
| `icmpType`, `icmpCode` | ICMP type and code of the last reply, `null` when there was none |
| `error` | Present when `ok` is `false` |
| `stats` | `null` for one packet; with `count > 1` an object with `sent`, `received`, `lossPercent`, `min`, `max`, `avg`, `jitter` |
| `timestamp` | Unix ms |

`jitter` is the standard deviation of the round-trip times. `min`, `max`, `avg` and `jitter` are `null` when nothing was received.

## Targets

Same as the `ping` protocol: IPv4, IPv6 (`::1`, `[::1]`, `[::1]:80`) and hostnames. A port suffix is ignored. Hostnames are resolved with the OS resolver (`/etc/hosts` is honoured), IPv4 first, and the lookup is not part of `latency`.

## Errors

See [[ICMP-Ping]] for the full list. The ones specific to this API:

| Error | Meaning |
|---|---|
| `Invalid network interface name: "..."` | The `interface` value is not a plausible interface name |
| `ERR_BIND_INTERFACE_FAILED:<errno>` | The interface does not exist (`ENXIO` on macOS, `ENODEV` on Linux) or binding was refused |
| `ERR_INTERFACE_UNSUPPORTED` | `interface` used on Windows |
| `DNS lookup failed: <code>` | The hostname did not resolve |

## Timing

The packets of one call are sent one after the other, so a call can take up to `count * timeout` ms. It runs on the libuv threadpool and never blocks the event loop.
