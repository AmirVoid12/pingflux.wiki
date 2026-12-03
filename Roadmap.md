# Roadmap

## Done

- [x] `http`, `https`, `tcp`, `udp`, `dns` probes
- [x] Events: `up`, `down`, `slow`, `probe_error`, `change`
- [x] Native ICMP addon in C: IPv4 and IPv6
- [x] Unprivileged ping through `SOCK_DGRAM`, with `SOCK_RAW` fallback
- [x] Destination Unreachable and Time Exceeded detection
- [x] **Windows** backend (`IcmpSendEcho`)
- [x] **macOS** backend: Apple's unprivileged datagram ICMP socket, TTL from the IP header, strict reply matching
- [x] Hostname resolution for `ping`
- [x] Standalone `ping()` with ttl, hops and loss / jitter statistics, see [[Ping-API]]
- [x] `interface` option: Apple `IP_BOUND_IF` / Linux `SO_BINDTODEVICE`
- [x] Prebuilt binaries for Linux, macOS and Windows
- [x] CI on Linux, macOS and Windows; tag-driven release to npm

## Planned

- [ ] Interface binding on Windows
- [ ] Prebuilt binaries for Linux musl (Alpine) and Windows arm64
- [ ] Expose `ttl`, `hops` and multi-packet `stats` in the monitor events
- [ ] Traceroute built on the `ttl` option
