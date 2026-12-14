# ICMP Ping

> **Platform support:** Linux, macOS and Windows. See [[Platform-Support]] for the differences.

The `ping` protocol sends ICMP echo requests using a native C addon (N-API). It does not spawn the `ping` command and it does not use a JavaScript raw-socket library. For TTL, hops and loss statistics use the standalone [[Ping-API]].

## Usage

```ts
import { Pingflux } from "pingflux";

const pf = new Pingflux();

pf.watch({ protocol: "ping", url: "1.1.1.1" });
pf.watch({ protocol: "ping", url: "amirvoid12.ir" });
pf.watch({ protocol: "ping", url: "2606:4700:4700::1111", interval: 3000 });

pf.on("up", (e) => console.log(`${e.target} ${e.latency}ms`));
pf.on("probe_error", (e) => console.error(`${e.target}: ${e.error}`));
```

## Accepted targets

| Format | Example |
|---|---|
| IPv4 | `1.1.1.1` |
| IPv4 with port (port is ignored) | `1.1.1.1:80` |
| IPv6 | `::1` |
| IPv6 in brackets | `[::1]` |
| IPv6 in brackets with port (ignored) | `[::1]:80` |
| Hostname | `amirvoid12.ir`, `localhost` |

Hostnames are resolved with the OS resolver (`dns.lookup`) before every probe, so `/etc/hosts` is honoured. If a name has both A and AAAA records, IPv4 is used. The reported latency is the ICMP round trip only; the lookup is not included. The native addon itself accepts IP literals only.

## How it works

1. `pingProbe()` resolves the target to an IP and detects IPv4 or IPv6.
2. It calls the native `pingIcmp()`. That function runs on the libuv threadpool through `napi_async_work`, so the event loop is never blocked.
3. The addon opens an ICMP socket, sends echo requests, and waits for a reply that matches the request.
4. The result is returned as a Promise and becomes an `up`, `down`, `slow` or `probe_error` event.

```
Pingflux.watch()
   └─ Monitor
       └─ pingProbe(url)              src/probes/ping.ts
           └─ rawPing(host, id, seq)  src/utils/probes/ping.ts
               └─ pingIcmp()          native/src/addon.c   (libuv threadpool)
                   └─ platform_ping()                      platform.h
                       ├─ ping_posix.c   Linux, macOS  (socket.c, icmp.c)
                       └─ ping_win.c     Windows       (IcmpSendEcho)
```

## Permissions

### Linux

The addon tries two socket types in this order:

| Order | Socket type | Needs root? |
|---|---|---|
| 1 | `SOCK_DGRAM` + `IPPROTO_ICMP` | No, when the kernel allows it |
| 2 | `SOCK_RAW` + `IPPROTO_ICMP` | Yes, or the `CAP_NET_RAW` capability |

The kernel setting behind option 1:

```bash
cat /proc/sys/net/ipv4/ping_group_range
```

If your group ID falls inside that range, unprivileged ping works. To allow all groups:

```bash
sudo sysctl -w net.ipv4.ping_group_range="0 2147483647"
```

To keep it after a reboot:

```bash
echo "net.ipv4.ping_group_range = 0 2147483647" | sudo tee /etc/sysctl.d/99-ping.conf
sudo sysctl --system
```

Other options:

```bash
sudo node app.js                              # run as root
sudo setcap cap_net_raw+ep $(which node)      # or give the capability to node
```

### macOS

Nothing to configure. Every user can open a `SOCK_DGRAM` ICMP socket, like the system `ping`. As root the addon uses `SOCK_RAW`. If a sandbox blocks the socket the error says so, see [[Troubleshooting]].

### Windows

`IcmpSendEcho` needs no Administrator rights.

## Errors

| Error | Meaning |
|---|---|
| `Cannot open ICMP socket — permission denied...` | Socket creation failed with `EPERM` or `EACCES`. The message gives the fix for your OS |
| `ERR_TIMEOUT` | No matching reply within the timeout (default 2000 ms) |
| `ERR_SEND_FAILED:<errno>` | The packet could not be sent, for example no route or network down. The message names the errno (`EHOSTUNREACH`, `ENETUNREACH`, ...) |
| `ERR_BIND_INTERFACE_FAILED:<errno>` | The `interface` option of [[Ping-API]] failed |
| `ERR_INTERFACE_UNSUPPORTED` | `interface` used on Windows |
| `DNS lookup failed: <code>` | The hostname did not resolve |
| `Invalid host` | The target was empty or malformed (for example `[::1`) |
| `ping (ICMP) is supported on Linux, macOS and Windows only` | Another operating system |
| `Failed to load native ICMP addon: ...` | The compiled addon was not found. See [[Native-Addon]] |

Destination Unreachable and Time Exceeded replies from routers are reported as errors with a reason:

| Reason | ICMP |
|---|---|
| `ERR_NW_UNREACHABLE`, `ERR_HOST_UNREACHABLE`, `ERR_PROTO_UNREACHABLE`, `ERR_PORT_UNREACHABLE` | Destination Unreachable, codes 0 to 3 |
| `ERR_FRAG_NEEDED`, `ERR_SRC_ROUTE_FAILED` | codes 4 and 5 |
| `ERR_ADMIN_PROHIBITED_NW`, `ERR_ADMIN_PROHIBITED_HOST`, `ERR_ADMIN_PROHIBITED_COMM` | codes 9, 10, 13 |
| `ERR_TTL_EXCEEDED`, `ERR_REASSEMBLY_TIMEOUT` | Time Exceeded, codes 0 and 1 |
| `ERR_DEST_UNREACHABLE`, `ERR_TIME_EXCEEDED` | any other code |

## Native result fields

The native layer returns more than the public event exposes:

| Field | Description |
|---|---|
| `ok` | `true` when a matching echo reply arrived |
| `latency` | Round-trip time in ms, `null` on failure |
| `ttl` | TTL or hop limit of the reply, `null` when the OS does not expose it |
| `hops` | Estimated hop count from the nearest initial TTL of 64, 128 or 255 |
| `icmpType`, `icmpCode` | Raw ICMP type and code of the reply |
| `error`, `errorReason` | Error code, `null` on success |
| `stats` | Only when `count > 1`: `sent`, `received`, `lossPercent`, `min`, `max`, `avg`, `jitter` |

Where `ttl` is available:

| Platform and socket | IPv4 | IPv6 |
|---|---|---|
| Linux `SOCK_DGRAM` | no (the kernel strips the header) | yes, via ancillary data |
| Linux `SOCK_RAW` | yes, from the IP header | yes |
| macOS | yes, the IP header is delivered | yes |
| Windows | yes | no |

## Reply matching

An echo reply is accepted only when all of this matches:

- ICMP type is echo reply (`0` for IPv4, `129` for IPv6)
- sequence number equals the one that was sent
- the payload is the one pingflux sent
- the identifier equals the one that was sent, **only on raw sockets**: on datagram sockets the kernel rewrites it

An ICMP error (unreachable, time exceeded) is accepted only when it quotes the echo request that was just sent. This matters most on macOS, which delivers every ICMP message to every datagram ICMP socket: without the payload and quote checks another program's ping could be mistaken for ours.
