# Testing

```bash
npm test
```

`npm test` builds the TypeScript and then runs the `node:test` suite in `test/`.

## Suites

| Suite | What it covers |
|---|---|
| `test/icmp.test.js` + `test/native/icmp_test.c` | Compiles the C reply parser and runs it once for **each IPv4 datagram layout**: Linux (reply starts at the ICMP header) and macOS (reply starts with the IP header). Both run on every OS, so the macOS parsing path is exercised on Linux CI too. Checks packet building, IPv4 and IPv6 echo replies, malformed packets, ICMP error replies and the error-reason mapping. Skipped when no C compiler exists |
| `test/native.test.js` | `rawPing` against the real addon, `ping()` statistics, error humanizing for Linux, macOS and Windows |
| `test/interface.test.js` | The `interface` option: invalid names, unknown interface, loopback binding |
| `test/ping.test.js` | The `ping` protocol: IPv4, hostnames, port suffix, DNS failure |
| `test/monitor.test.js` | The monitor: events, retries, `change`, `stop()` discarding in-flight probes, protocols against local servers |

Tests that need ICMP skip themselves when the machine does not allow it (for example a container without `NET_RAW`) instead of failing. A skip is reported, not hidden.

## Manual check on a real network

The CLI is the quickest way to try the addon against the real network:

```bash
npx pingflux ping 1.1.1.1
npx pingflux ping amirvoid12.ir -c 10 -i 500
npx pingflux ping ::1
```

## CI

| Workflow | Trigger | What it does |
|---|---|---|
| `CI` | push to `main` and `release/**`, pull requests | Matrix: Ubuntu, Windows and macOS (arm64 plus one Intel runner). Compiles the addon, builds, runs `npm test`. Also builds the Swift package (`swift build`, `xcodebuild` for iOS), the standalone C library and the iOS addon, and checks that `npm pack` ships the native sources and no tests |
| `Prebuilds` | release branches, called by `Release`, manual | Builds `linux-x64`, `linux-arm64`, `win32-x64`, `darwin-arm64`, `darwin-x64` |
| `Release` | tag `vX.Y.Z` | Verifies the tag, runs CI as a gate, builds prebuilds, publishes to npm with provenance, creates the GitHub Release |

Linux CI sets `net.ipv4.ping_group_range` so the ping tests run. macOS and Windows need no setup.

## Verify a platform yourself

```bash
git clone https://github.com/AmirVoid12/pingflux.git && cd pingflux
npm install --include=dev
npm test
npx pingflux ping 1.1.1.1
```

If the ping tests skip, the reason is printed; see [[Troubleshooting]].
