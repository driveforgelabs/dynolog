# dynolog

Dyno session logging and analysis.

Capture a dyno pull or road session, annotate it, and export it in formats other tools understand. Pairs directly with [`tuneshare`](../tuneshare).

## What it does

- Records time-series telemetry during dyno and road sessions
- Calculates power, torque, and AFR curves from raw sensor data
- Annotates sessions with run conditions (temp, humidity, fuel)
- Exports to tuneshare session format, CSV, and MegaLog Viewer

## Status

`◐` beta — v0.6.2

## Related

- [`tuneshare`](../tuneshare) — attach session logs to tune revisions
- [`canforge`](../canforge) — source of live telemetry during a session
- [`cluster-core`](../cluster-core) — real-time display during a pull

## License

Apache-2.0
