# Monitoring API

Everything on the `Pingflux` object besides `watch()`, `on()` and `stop()`, which [[Getting-Started]] and [[Events]] cover.

```ts
import { Pingflux } from "pingflux";

const pf = new Pingflux({ threshold: 500, retry: 2, historySize: 100 });
pf.watch({ protocol: "https", url: "amirvoid12.ir/projects", interval: 10000 });
```

## Constructor options

| Option | Default | Meaning |
|---|---|---|
| `threshold` | `1000` | Latency in ms above which a probe is `slow` |
| `retry` | `1` | Retries before a failure is reported |
| `retryDelay` | `500` | Wait between retries in ms |
| `historySize` | `50` | Events kept per target. `0` turns the history off |

A target can override `threshold`, `retry` and `retryDelay`.

## Methods

| Method | Returns | What it does |
|---|---|---|
| `probeOnce(target)` | `Promise<PingfluxEvent>` | One probe, with retries. Adds no watcher and emits no event |
| `history(protocol, url, limit?)` | `PingfluxEvent[]` | Recent results of a watched target, oldest first. A copy, safe to change |
| `stats(protocol, url)` | `LatencyStats` | Uptime and latency percentiles over the kept history |
| `snapshot()` | `MonitorSnapshot` | JSON-serializable view of every watched target |
| `metrics()` | `string` | The snapshot in the Prometheus text format |
| `waitFor(protocol, url, status, options?)` | `Promise<PingfluxEvent>` | Resolves when the target reaches a status |
| `status(protocol, url)` | `ProbeStatus \| null` | Last known status, `null` before the first probe finished |
| `list()` | `Target[]` | Everything being watched |
| `stop(protocol, url)` / `stopAll()` | | Stop one target or all of them |

`probeOnce` throws `Probe was cancelled` only if the probe is abandoned; a failed probe is a normal result with `status: "down"` or `"probe_error"`.

### `stats()`

```ts
pf.stats("https", "amirvoid12.ir/projects");
// { samples: 50, uptimePercent: 98, min: 41.2, max: 380.5, avg: 63.4,
//   p50: 55.1, p95: 120.3, p99: 380.5, jitter: 9.8 }
```

Percentiles use the nearest-rank method and look only at probes that succeeded. `jitter` is the mean difference between consecutive latencies. Fields are `null` while there is no data.

### `snapshot()`

```ts
{
  generatedAt: 1765700000000,
  total: 2,
  byStatus: { up: 1, down: 1, slow: 0, probe_error: 0 },
  targets: [{
    target: { protocol: "https", url: "amirvoid12.ir/projects", ... },
    status: "up",
    last: { ...PingfluxEvent },
    history: [ ...PingfluxEvent ],
    checks: 120, successes: 118, failures: 2,
    lastChangedAt: 1765699000000   // null if the status never changed
  }]
}
```

### `waitFor()`

```ts
await pf.waitFor("https", "amirvoid12.ir/projects", "up");
await pf.waitFor("tcp", "db:5432", ["up", "slow"], { timeout: 10_000, signal: controller.signal });
```

It resolves at once if the last result already has one of the statuses. Otherwise it waits for the next matching probe. It rejects when the target is not being watched, when it is stopped while waiting, on timeout (default 30000 ms, `0` = no timeout) and when the `AbortSignal` fires (`AbortError`).

## Prometheus

`pf.metrics()` returns text you can serve on `/metrics`:

| Metric | Type | Meaning |
|---|---|---|
| `pingflux_up` | gauge | `1` if the last probe reached the target (`up` or `slow`), else `0` |
| `pingflux_latency_ms` | gauge | Latency of the last probe |
| `pingflux_checks_total` | counter | Completed probe cycles |
| `pingflux_failures_total` | counter | Failed probe cycles |
| `pingflux_cert_days_left` | gauge | Days until the TLS certificate expires |

Each series has the labels `target` and `protocol`. A target that has not finished its first probe has no `pingflux_up` and no latency yet.

```ts
http.createServer((req, res) => {
  if (req.url === "/metrics") return res.end(pf.metrics());
  res.statusCode = 404;
  res.end();
});
```

## HTTP targets

```ts
pf.watch({
  protocol: "https",
  url: "amirvoid12.ir/projects",
  http: { method: "POST", headers: { "x-key": "k" }, body: "{}", expectStatus: [200, 204],
          expectBody: /ok/, timeout: 5000, minCertDays: 14 },
});
```

| Option | Default | Meaning |
|---|---|---|
| `method`, `headers`, `body` | `GET`, none, none | The request |
| `timeout` | `10000` | Deadline for the whole request in ms |
| `expectStatus` | any code below 400 | Accepted status codes |
| `expectBody` | none | Text or pattern the body must contain |
| `maxBodyBytes` | 1 MiB | How much of the body is read for `expectBody` |
| `rejectUnauthorized` | `true` | Set `false` to accept self-signed certificates |
| `minCertDays` | none | Fail when the certificate expires sooner than this |

Events of an HTTP target carry `statusCode`, and `certDaysLeft` for HTTPS. Every probe opens a new connection, so a result never comes from a reused one.
