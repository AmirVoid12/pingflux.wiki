# CLI

The package installs a `pingflux` command. It needs nothing beyond the package itself, so `npx` works:

```bash
npx pingflux 1.1.1.1
```

```text
PING 1.1.1.1

  ● seq   1  12.4 ms    ttl 58
  ● seq   2  11.9 ms    ttl 58
  ● seq   3  12.8 ms    ttl 58
  ● seq   4  12.1 ms    ttl 58

1.1.1.1 ping statistics
  4 sent, 4 received, 0% loss
  min 11.9 ms   avg 12.3 ms   p95 12.8 ms   max 12.8 ms   jitter 0.4 ms
```

## Commands

| Command | What it does |
|---|---|
| `pingflux ping [options] <host>` | ICMP echo with latency statistics. `ping` is the default: `pingflux 1.1.1.1` works |
| `pingflux trace [options] <host>` | Route to a host, hop by hop |
| `pingflux scan [options] <host> [ports]` | TCP port scan. Without `ports` it checks 20 common ones |
| `pingflux http [options] <url>` | Status code, latency and TLS certificate lifetime of a URL |
| `pingflux help [command]` | The manual, or the options and examples of one command |

Only scan hosts you own or are allowed to test.

## Options

| Option | Commands | Meaning |
|---|---|---|
| `-c, --count <n>` | ping | Packets to send, `0` runs until Ctrl+C. Default 4 |
| `-i, --interval <ms>` | ping | Pause between packets, 100 to 3600000. Default 1000 |
| `--ttl <n>` | ping | IP time to live / hop limit, 1 to 255 |
| `-I, --interface <name>` | ping | Send through this network interface (`en0`, `eth0`). See [[Ping-API]] |
| `-m, --max-hops <n>` | trace | Give up after this many hops. Default 30 |
| `--all` | scan | List closed and filtered ports too, not only open ones |
| `-t, --timeout <ms>` | all | Timeout per probe |
| `--json` | all | Machine readable output on stdout |
| `--no-color` | all | Plain output. `NO_COLOR` is honoured, `FORCE_COLOR` turns color on when piped |
| `-h, --help`, `-v, --version` | all | Help and version |

Values can be written `-c 5`, `-c5` or `--count=5`. Putting an option on the wrong command is an error (`--ttl does not apply to "scan"`), and a mistyped command gets a suggestion (`Did you mean "ping"?`).

## Examples

```bash
pingflux ping amirvoid12.ir -c 10 -i 500       # ten packets, half a second apart
pingflux ping ::1 --json                     # IPv6, as JSON
pingflux ping 1.1.1.1 -c 0                   # until Ctrl+C, then the statistics
pingflux trace 8.8.8.8 -m 15 -t 800
pingflux scan 192.168.1.10                   # the common ports
pingflux scan amirvoid12.ir 22,80,443,8000-8100 --all
pingflux http https://amirvoid12.ir
```

## Exit codes

| Code | Meaning |
|---|---|
| `0` | Success: a reply arrived, the route was reached, the scan finished, the URL answered |
| `1` | The target is unreachable or the probe failed (also an unknown host) |
| `2` | Usage error: unknown option, bad number, missing target |

That makes it usable in scripts: `pingflux ping -c 1 host && echo up`.

## JSON output

`--json` prints one JSON document and nothing else on stdout, so it can go straight into `jq`.

- `ping`: `host`, `address`, `sent`, `received`, `lossPercent`, the latency statistics (`min`, `avg`, `p50`, `p95`, `p99`, `max`, `jitter`) and a `replies` array with `seq`, `ok`, `latency`, `ttl`, `from` and, for a failed packet, `error`. `--json` needs a `--count` above 0.
- `trace`: the same object as `traceRoute()`, see [[Network-Tools]].
- `scan`: the array `scanPorts()` returns, including closed and filtered ports.
- `http`: the probe result (`ok`, `statusCode`, `latency`, `certDaysLeft`, `error`, `protocol`, `target`, `timestamp`) without the response headers.

Errors and usage messages go to stderr.

## Notes

- `ping` needs the native addon. If the machine does not allow ICMP sockets, the command says so once and stops instead of printing a failure per packet. See [[ICMP-Ping]] and [[Troubleshooting]].
- Text coming from the network (reply addresses, error strings) is stripped of control characters before it is printed.
- `trace` stops early when a router answers "destination unreachable" or the path is blocked, because further hops would only repeat the answer.
