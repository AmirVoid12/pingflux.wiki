# Events

Register listeners with `pf.on(event, callback)`. Several listeners can be registered for the same event.

| Event | Fired when |
|---|---|
| `up` | Target is reachable and latency is within the threshold |
| `slow` | Target is reachable but latency is above the threshold |
| `down` | Target is unreachable, with no specific error message |
| `probe_error` | The probe failed with a specific error message |
| `change` | The status differs from the previous probe of the same target (for example `up` to `down`). Fires **in addition to** the status event and never on the first probe |

`up`, `down`, `slow` and `probe_error` fire on **every** probe. Subscribe to `change` to alert once when a service goes down and once when it recovers.

## Payload

Every callback receives a `PingfluxEvent`:

```ts
interface PingfluxEvent {
  target: string;
  protocol: Protocol;
  latency: number | null;
  error?: string;        // only on probe_error
  status: ProbeStatus;   // "up" | "down" | "slow" | "probe_error"
  previous?: ProbeStatus; // only on change: the status before this probe
  timestamp: number;     // Date.now()
}
```

## Example

```ts
import { Pingflux, PingfluxEvent } from "pingflux";

const pf = new Pingflux({ threshold: 300 });

pf.watch({ protocol: "ping", url: "8.8.8.8", interval: 3000 });

pf.on("up", (e: PingfluxEvent) => {
  console.log(`${e.protocol}://${e.target} ${e.latency?.toFixed(1)}ms`);
});

pf.on("probe_error", (e: PingfluxEvent) => {
  console.error(`${e.target}: ${e.error}`);
});
```

## Watching transitions

```ts
pf.on("change", (e) => {
  if (e.status === "down") alert(`${e.target} went down (was ${e.previous})`);
  if (e.previous === "down" && e.status === "up") notify(`${e.target} recovered`);
});
```

You can also read the last known state at any time with `pf.status(protocol, url)`, and list everything being watched with `pf.list()`.

## Retries

On failure a probe is retried up to `retry` times before `down` or `probe_error` is emitted. Set it globally in the constructor or per target in `watch()`. `retryDelay` (default 500 ms) controls the wait between attempts.
