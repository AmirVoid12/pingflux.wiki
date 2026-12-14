# Platform Support

pingflux runs on Linux, macOS and Windows. Every protocol works everywhere Node.js runs; only `ping` (ICMP) needs the native addon, and that addon is built for all three systems.

## Matrix

| | Linux | macOS | Windows |
|---|---|---|---|
| `http`, `https`, `tcp`, `udp`, `dns` | yes | yes | yes |
| `ping` (ICMP) | yes | yes | yes |
| Architectures with prebuilt binary | `x64`, `arm64` | `arm64` (Apple Silicon), `x64` (Intel) | `x64` |
| Privileges for `ping` | none on most systems, see [[ICMP-Ping]] | **none, always** | none |
| ICMP backend | `SOCK_DGRAM` ICMP socket, `SOCK_RAW` fallback | `SOCK_DGRAM` ICMP socket, `SOCK_RAW` when root | `IcmpSendEcho` / `Icmp6SendEcho2` |
| Source file | `ping_posix.c` | `ping_posix.c` | `ping_win.c` |
| Reply TTL / hops | IPv6 only on datagram sockets | IPv4 and IPv6 | IPv4 |
| `interface` option of [[Ping-API]] | `SO_BINDTODEVICE` | `IP_BOUND_IF` / `IPV6_BOUND_IF` | not supported |
| Tested in CI | Node 18, 20, 22, 24 | Node 20, 22, 24 (arm64) and 22 (Intel) | Node 22, 24 |

Minimum Node.js is 16. The addon uses N-API, so a binary built with a newer Node loads on older ones.

## macOS

The macOS backend shares its code with Linux and isolates the Apple differences in `socket.c` and `icmp.c`.

**No root.** Apple lets every user open a datagram ICMP socket, exactly like the system `ping(8)`. When pingflux runs as root it uses a raw socket instead.

**The IP header is included.** On Linux a datagram ICMP socket strips the IPv4 header before the data reaches the program. On macOS it does not: the reply starts with the IPv4 header. The addon detects the layout at compile time (`ICMP_V4_DGRAM_HAS_IP_HEADER`) and, as a side effect, reads the **TTL** from byte 8 of that header, so `ttl` and `hops` work for IPv4 on macOS.

**Replies are matched by type, sequence and payload.** The kernel rewrites the echo identifier on datagram sockets, and macOS delivers *every* ICMP message on the machine to *every* datagram ICMP socket. So the sequence number alone is a weak filter. An echo reply counts only if it also carries pingflux's own payload, and an error such as "host unreachable" counts only if it quotes the request that was just sent.

**ICMPv6.** The kernel computes the ICMPv6 checksum itself, so `IPV6_CHECKSUM` is not set on Apple platforms (RFC 3542 forbids it on ICMPv6 sockets).

**Sandboxes.** An App Sandbox, a container or a security tool can still block ICMP sockets. The error then says so, see [[Troubleshooting]].

**Interface binding.** `ping("1.1.1.1", { interface: "en0" })` sets Apple's `IP_BOUND_IF` (`IPV6_BOUND_IF` for IPv6) with the index from `if_nametoindex()`. It needs no privileges. Apple documents one caveat in its developer forums: a VPN that sets `includeAllNetworks` can still send the packet through the tunnel.

Build requirements when no prebuilt binary matches: Xcode Command Line Tools (`xcode-select --install`) and `python3`. The deployment target is macOS 10.15.

## Windows

`IcmpSendEcho` and `Icmp6SendEcho2` from `iphlpapi` need no Administrator rights. Compiling needs the Visual Studio Build Tools ("Desktop development with C++"). Windows arm64 has no prebuilt binary and builds from source.

## Linux

Works as a normal user when `net.ipv4.ping_group_range` covers your group (the default on most modern distributions). Otherwise root or `CAP_NET_RAW` is needed. Details and fixes: [[ICMP-Ping]]. Alpine (musl) needs a build from source because the prebuilt Linux binaries are built for glibc.

## iOS

Two ways to use pingflux on iOS 14+ (and macOS 11+ for the Swift package). Neither needs root.

**Swift package.** Add the repository as a Swift package and use `PingFluxKit`. It compiles the same C sources as the Node addon (`native/src/core` and `native/src/posix`) and exposes one async call:

```swift
let replies = try await PingFlux.ping("amirvoid12.ir", count: 4)
let viaWifi = try await PingFlux.ping("1.1.1.1", ttl: 64, interface: "en0")
```

Each `PingReply` has `sequence`, `ok`, `latencyMs`, `from`, `ttl` and `error`. Pinging devices on the local network needs `NSLocalNetworkUsageDescription` in the app's Info.plist.

**Node on iOS.** The addon also builds for [nodejs-mobile](https://github.com/nodejs-mobile/nodejs-mobile), so `require("pingflux")` works inside an iOS app like on Linux, macOS and Windows. No Swift code is needed on top of it. iOS suspends a backgrounded app together with its Node.js thread, so monitors pause until the app runs again.

iOS support is new and has not been tested on a device; CI builds the addon for the device and the simulator.

