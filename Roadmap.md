# Roadmap

## Done

- [x] `http`, `https`, `tcp`, `udp`, `dns` probes
- [x] Event system: `up`, `down`, `slow`, `probe_error`
- [x] Native ICMP addon in C for Linux
- [x] IPv4 and IPv6 ICMP
- [x] Unprivileged ping through `SOCK_DGRAM`, with `SOCK_RAW` fallback
- [x] Destination Unreachable and Time Exceeded detection

## In progress

- [ ] Prebuilt binaries for Linux (`x64`, `arm64`, musl)
- [ ] Wire the native addon into the public `ping` probe options (`timeout`, `count`, `ttl`)

## Planned

- [ ] macOS support for ICMP
- [ ] Windows support for ICMP
- [ ] Hostname resolution for `ping`
- [ ] Expose `ttl`, `hops` and multi-packet `stats` in the public event

Windows and macOS are blocked at install time (`"os": ["linux"]`) until they are supported.
