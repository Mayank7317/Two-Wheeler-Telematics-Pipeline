# Connected Two-Wheeler Telematics Pipeline (simulation)

A software-only simulation of how a connected two-wheeler sends vehicle data to a backend, built to show
**reliable delivery**: the pipeline keeps working, and loses nothing, when the network does not.

```
Vehicle simulator -> CAN bus -> Gateway -> outbox (disk) -> MQTT broker -> Ingest -> SQLite -> REST API + dashboard
 4 scenarios         (DBC)      decode,     survives        Mosquitto     validate,   |          alerts
                                batch,      outages and                   dedupe,     +-> alert engine
                                stale       restarts                      order
                                detection
```

## Status

| Week | Scope | State |
|---|---|---|
| 1 | DBC, vehicle simulator (4 scenarios), signal decoder | Done |
| 2 | MQTT gateway (batching, events, retained status, Last Will), ingest, SQLite, REST API | Done |
| 3 | Persistent outbox, resend and exponential backoff, restart safety, stale-signal detection, fault-injection proxy | Done |
| 4 | Deduplication, schema validation and rejection log, ordering, alert rules | Done |
| 5 | Web dashboard, end-to-end fault-injection suite, traceability report, CI | Done |
| 6 | Benchmarks, one-command demo, retained-message cleanup, write-up guide. **Your measured results go in a Results section.** | Tooling done, results are yours |

`pytest` runs the whole suite (unit, integration and fault-injection tests). Every test is tagged with a requirement ID from `docs/requirements.md`.

## Quick start (Windows, macOS, Linux)

```bash
python -m venv .venv
# Windows (PowerShell):  .venv\Scripts\Activate.ps1
# macOS / Linux:         source .venv/bin/activate
pip install -r requirements-dev.txt
pip install -e .
pytest
```

Without a broker, the 10 tests marked `integration` are skipped. To run them, install Mosquitto
(https://mosquitto.org/download/) and have it listening on localhost:1883 (`mosquitto -v`, or the Windows service).

## Running the whole pipeline

Open one terminal per line, venv active in each:

```bash
mosquitto -v                                                                  # 1. broker
python -m telematics.backend.ingest --db telematics.db                        # 2. MQTT -> SQLite (+ alerts)
python -m telematics.gateway.gateway --vehicle-id TW-001                      # 3. CAN -> outbox -> MQTT
uvicorn telematics.backend.api:create_app --factory --port 8000               # 4. REST API + dashboard
python -m telematics.vehicle_sim.simulator --scenario normal --duration 600   # 5. vehicle traffic
```

Open http://127.0.0.1:8000/dashboard. The API docs are at http://127.0.0.1:8000/docs.
Scenarios: `normal`, `low_battery`, `overheat` (alerts after about 5 min), `sensor_dropout` (frames missing 30-40 s).

### Injecting network faults

```bash
python -m telematics.testing.fault_proxy --listen-port 1884 --target-port 1883
python -m telematics.gateway.gateway --vehicle-id TW-001 --broker-port 1884
```

Type `cut`, `restore`, `latency 0.5` in the proxy terminal. While the link is cut the gateway keeps
buffering to `gateway_outbox.db`; after `restore` it uploads everything oldest-first. Stop the gateway with
Ctrl+C during the outage and start it again: the buffered messages are still sent.

### One-command demo

```bash
python -m telematics.demo --outage 20:45     # needs Mosquitto; overheat scenario, physics 10x faster
```

Starts ingest, the API and dashboard, the gateway (through the fault proxy) and the simulator, and prints the dashboard URL.

### Benchmarks

```bash
python -m telematics.benchmarks.runner --quick     # writes reports/benchmarks.md and .json
```

See `docs/week6.md` for how to run and read them, exercises, and how to write resume bullets from your own numbers.

### Cleaning up test vehicles

Vehicle IDs leave a retained status message on the broker, so test and benchmark IDs can appear in the dashboard:

```bash
python -m telematics.testing.clear_retained --prefix BENCH- --prefix TW-
```

### Traceability report

```bash
python -m telematics.reporting.trace          # runs the suite, writes reports/traceability.{md,html,json}
```

## Key design decisions

| Decision | Why |
|---|---|
| DBC is the single source of truth | Simulator, decoder and stale detection all read the same signal definitions. |
| Outbox on disk, deleted only after the broker acknowledges (QoS 1) | Messages survive outages and gateway restarts. Delivery is at-least-once. |
| Backend deduplicates on (vehicle, epoch, seq) | At-least-once delivery means duplicates happen. The epoch changes only if the gateway database is lost, so a reset sequence is not mistaken for duplicates. |
| One persistent sequence counter for telemetry and events | Gives a single ordering of everything the gateway sent, and survives restarts. |
| Faults and ignition changes bypass batching | They are rare and urgent. Periodic signals are batched to save bandwidth. |
| Alerts use the vehicle's timestamps, not arrival time | A late-arriving batch must not shift when an over-temperature began. |
| Topic, not payload, identifies the vehicle | Payloads are untrusted. |
| Dashboard writes data with `textContent` only | MQTT data is untrusted, so it must never be inserted as HTML. A test guards this. |

See `docs/design.md` for message formats and the delivery guarantees in detail.

## Layout

```
dbc/two_wheeler.dbc            signal definitions
src/telematics/vehicle_sim/    scenario-driven CAN traffic generator
src/telematics/gateway/        decoder, batcher, outbox, reliable publisher, MQTT client, stale monitor, gateway loop
src/telematics/backend/        validation, storage, alerts, ingest, REST API, dashboard.html
src/telematics/testing/        TCP fault-injection proxy
src/telematics/reporting/      traceability report
src/telematics/benchmarks/     latency, outage, resource, ingest and query benchmarks
src/telematics/demo.py         one-command demo
tests/                         unit, integration and fault-injection tests
docs/requirements.md           requirements TEL-001..TEL-024 with verification and status
docs/design.md                 message formats and delivery guarantees
docs/week6.md                  benchmarks, exercises, resume bullets, demo script
docs/explore.md                ideas for extending the project
```

## Limits (state these when presenting the project)

- Simulation only: no real vehicle, ECU, cellular modem or cloud. The vehicle physics are simplified.
- Network faults are injected locally with a TCP proxy, not measured on real networks.
- At-least-once delivery, not exactly-once on the wire: exactly-once is achieved by deduplication in the backend.
- Up to one batch interval of samples that were still in the gateway's memory (not yet in the outbox) is lost
  if the process is killed.
- Alert state for the temperature rule is kept in memory, so it resets if the ingest service restarts
  (an already-open alert is not duplicated).
- Security is out of scope: no TLS, no per-device credentials or broker access control, and location data is stored in plain form.
- The dashboard's logic was tested against mocked API data in a headless DOM, not in a real browser, so check how the charts look.
- One SQLite file and one ingest process: this is not a scaling design.
