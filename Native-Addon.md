# Native Addon

The ICMP probe is a small C addon built with N-API. It is ABI-stable, so one compiled binary works across Node.js versions.

## Source layout

| File | Role |
|---|---|
| `native/src/binding/addon.c` | N-API binding, async work, result object, statistics. Platform independent |
| `native/include/platform.h` | The `platform_ping()` interface every OS implements |
| `native/src/posix/ping_posix.c` | Linux, macOS **and** iOS backend: send, wait, match replies |
| `native/src/posix/socket.c`, `native/include/socket.h` | Open socket (DGRAM, then RAW), send, receive, timeout, TTL, interface binding. Holds the Linux / Apple differences |
| `native/src/core/icmp.c`, `native/include/icmp.h` | Build echo packets, parse replies, map ICMP errors to reasons |
| `native/src/win/ping_win.c` | Windows backend (`IcmpSendEcho`, `Icmp6SendEcho2`) |
| `native/Makefile`, `native/examples/ping.c` | Standalone C library and example, no Node.js needed |
| `Package.swift`, `apple/Sources/PingFluxKit/` | Swift package for iOS and macOS, built from the same `core` and `posix` C sources |
| `test/native/icmp_test.c` | Unit test for the reply parser |
| `binding.gyp` | node-gyp build configuration per OS |
| `src/utils/probes/ping.ts` | Loads the addon, detects IP version, humanizes errors |
| `src/probes/ping.ts` | `pingProbe()` for the monitor and the standalone `ping()` |

## Where the platform differences live

| Difference | Where | How |
|---|---|---|
| IPv4 reply starts with the IP header on macOS datagram sockets | `socket.h` | `ICMP_V4_DGRAM_HAS_IP_HEADER`, `__APPLE__` |
| `sockaddr` needs `sin_len` / `sin6_len` | `socket.c` | `#ifdef __APPLE__` |
| ICMPv6 checksum is kernel-computed on Apple | `socket.c` | `IPV6_CHECKSUM` skipped on Apple |
| Interface binding | `socket.c` | `IP_BOUND_IF` on Apple, `SO_BINDTODEVICE` on Linux |
| POSIX feature macros hide BSD types on Darwin | `ping_posix.c` | `_POSIX_C_SOURCE` defined on Linux only |
| RFC 3542 IPv6 API (`IPV6_RECVHOPLIMIT`) is hidden by Apple headers | `socket.c`, `Package.swift` | `__APPLE_USE_RFC_3542`, also set as a compiler flag for SwiftPM |
| macOS delivers all ICMP to every datagram socket | `ping_posix.c`, `icmp.c` | payload and quoted-request checks |

## Installing

`node-gyp-build` looks for a binary in this order:

1. `prebuilds/<platform>-<arch>/*.node`, a prebuilt binary
2. `build/Release/pingflux_icmp.node`, a local build

If neither exists, the install step compiles the addon.

## Building from source

| OS | Requirements |
|---|---|
| Linux | `gcc`, `make`, `python3` |
| macOS | Xcode Command Line Tools (`xcode-select --install`), `python3` |
| Windows | Visual Studio Build Tools (Desktop development with C++), `python3` |

```bash
git clone https://github.com/AmirVoid12/pingflux.git
cd pingflux
npm install --include=dev
npx node-gyp rebuild
npm run build
```

## Testing the addon directly

```bash
npm test                       # includes the C parser unit test (test/icmp.test.js)
npx pingflux ping 1.1.1.1      # real network
```

```js
const addon = require("./build/Release/pingflux_icmp.node");

const result = await addon.pingIcmp(
  "1.1.1.1",          // host
  addon.IP_VERSION_4, // ip version
  1000,               // icmp id
  1,                  // first sequence number
  2000,               // timeout in ms
  5,                  // packet count (1-64)
  0,                  // ttl, 0 = system default
  "en0"               // optional: network interface, "" = routing table
);
```

## Function signature

```
pingIcmp(host, ipVersion, id, seq, timeoutMs, count, ttl, interface?) -> Promise<Result>
```

| Argument | Type | Notes |
|---|---|---|
| `host` | `string` | IPv4 or IPv6 literal, at most 63 characters |
| `ipVersion` | `number` | `IP_VERSION_4` or `IP_VERSION_6` |
| `id` | `number` | ICMP identifier, masked to 16 bits |
| `seq` | `number` | Starting sequence number, masked to 16 bits |
| `timeoutMs` | `number` | Per-packet timeout, default 2000 |
| `count` | `number` | Clamped to 1 through 64, default 1 |
| `ttl` | `number` | `0` keeps the system default |
| `interface` | `string` | Optional, at most 31 characters. Empty or omitted = routing table |

## Prebuilds

Prebuilt binaries are made with `prebuildify` so users do not need a compiler:

```bash
npx prebuildify --napi --strip
```

The `Prebuilds` workflow builds `linux-x64`, `linux-arm64`, `win32-x64`, `darwin-arm64` and `darwin-x64`. glibc and musl (Alpine) binaries are not compatible with each other; the shipped Linux ones are glibc.
