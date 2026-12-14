# Protocols

| Protocol | `url` format | Example | Success condition |
|---|---|---|---|
| `http` / `https` | hostname or full URL | `amirvoid12.ir/projects` | HTTP status below 400 |
| `tcp` | `host:port` | `amirvoid12.ir:443` | Connection established |
| `udp` | `host:port` | `1.1.1.1:53` | A response is received |
| `dns` | hostname | `amirvoid12.ir` | At least one A/AAAA record found |
| `ping` | plain IP address | `1.1.1.1` | Matching ICMP echo reply received |

## http / https

Sends a GET request. The probe is `ok` when the status code is below 400.

```ts
pf.watch({ protocol: "https", url: "amirvoid12.ir/projects", interval: 10000 });
```

Method, headers, body, accepted status codes, a body check and a minimum certificate lifetime are set per target with the `http` field, see [[Monitoring-API]]. Events carry `statusCode` and, for HTTPS, `certDaysLeft`.
## tcp

Opens a TCP connection and measures the time to connect.

```ts
pf.watch({ protocol: "tcp", url: "amirvoid12.ir:443" });
```

IPv6 targets are written `[::1]:53`. An invalid `host:port` format gives the error `Invalid host:port format`. A connection that does not open in time gives `TCP connection timeout`.

## udp

Sends a small UDP packet and waits for a response.

```ts
pf.watch({ protocol: "udp", url: "1.1.1.1:53" });
```

UDP is connectionless. A target that silently drops the packet looks the same as a target that is down.

## dns

Resolves A/AAAA records for a hostname.

```ts
pf.watch({ protocol: "dns", url: "amirvoid12.ir" });
```

## ping

Raw ICMP echo request, done by a native C addon.

```ts
pf.watch({ protocol: "ping", url: "1.1.1.1" });
```

- Linux, macOS, Windows and iOS (through nodejs-mobile, see [[Apple-Platforms]])
- IPv4, IPv6 or a hostname (resolved with the OS resolver before each probe)
- No root or Administrator rights on macOS and Windows, and on most Linux systems
- For TTL, hops, loss and jitter use the standalone [[Ping-API]]

Full details: [[ICMP-Ping]].
