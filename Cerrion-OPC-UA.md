This document describes how to consume real-time data from Watchtower over
OPC UA. It is intended for integrators writing OPC UA clients (PLC code,
SCADA systems, custom scripts).

## Connection

- **Endpoint**: `opc.tcp://<watchtower-host>:4840`
- **Security**: None (anonymous, unencrypted). Use only on a trusted network.
- **Namespace URI**: `urn:cerrion:watchtower:opcua`

## Address space

```
Objects
├── Anomaly                     ← event source
│   ├── CountsLast5m            ← anomaly-count variables, one per (label, ROI)
│   │   ├── <label>|<roi>  : UInt32
│   │   └── ...
│   └── Active                  ← live boolean variables, one per (label, ROI)
│       ├── <label>|<roi>  : Boolean
│       └── ...
├── Activation                  ← event source
├── Objects                     ← container
│   └── CountsLast5m            ← object-count variables, one per (label, ROI)
│       ├── <label>|<roi>  : UInt32
│       └── ...
└── Lines                       ← container
    └── <line_id>
        └── Enabled        : Boolean (writeable)
```

Variable nodes are named `<label>|<roi>`. A missing label or ROI is
rendered as `<unknown>` (e.g. `operator_resolving_anomaly|<unknown>`).

## Events

Two custom event types are emitted. Both inherit from `BaseEventType`, so
the standard fields (`EventId`, `EventType`, `SourceNode`, `Time`,
`Message`, `Severity`, ...) are always present in addition to the
custom fields listed below.

Only customer-visible anomalies produce OPC UA events and variables.
Hidden labels and labels not configured as customer-visible are filtered
out before reaching the OPC UA layer.

### `Anomaly` — one event per customer-visible anomaly received from perception

Fired on every Kafka message Watchtower consumes, once per customer-visible
anomaly in the message. Fires regardless of whether any device activation
is triggered.

| Field       | Type     | Description                                          |
|-------------|----------|------------------------------------------------------|
| `EventId`   | String   | Stable identifier of the anomaly event               |
| `LabelName` | String   | Classifier label (e.g. `operator_resolving_anomaly`) |
| `RoiName`   | String   | Region of interest the anomaly was detected in       |
| `LineId`    | String   | Production line                                      |
| `CameraId`  | String   | Camera that produced the frame                       |
| `StartTime` | DateTime | Anomaly start (UTC)                                  |
| `EndTime`   | DateTime | Anomaly end (UTC)                                    |

### `Activation` — one event per device activation decision

Fired when Watchtower decides to activate a device in response to an
anomaly. Fires before the device is actually triggered, so the event
represents "a decision to activate," not "a successful trigger."

| Field            | Type   | Description                                  |
|------------------|--------|----------------------------------------------|
| `DeviceId`       | String | Target device identifier                     |
| `TriggerId`      | String | Rule (trigger) that matched                  |
| `ActivationType` | String | Device activation category                   |
| `LineId`         | String | Production line                              |
| `CameraId`       | String | Camera that produced the originating frame   |
| `EventId`        | String | Originating anomaly's event ID               |
| `LabelName`      | String | Originating anomaly's label                  |
| `RoiName`        | String | Originating anomaly's ROI                    |

## Anomaly counts

Under `Objects/Anomaly/CountsLast5m/` there is one `UInt32` variable per
`(LabelName, RoiName)` pair that has been observed, named
`<label>|<roi>`. Each variable holds the number of **distinct anomalies**
(counted by `EventId`) seen for that pair in one **tumbling 5-minute
window**.

Window semantics (this is a fixed window, not a trailing one):

- Buckets are aligned to wall-clock multiples of 5 minutes
  (`floor(epoch_seconds / 300)`). They do not slide with "now".
- A bucket's count is published only once it **closes** — i.e. after the
  bucket end plus a ~1-second grace. A publish ticker runs every second,
  so the value updates promptly at each 5-minute boundary.
- Between boundaries the node holds the last closed bucket's value; it
  does **not** update live as anomalies arrive. Expect the value to step
  at each boundary, not decay continuously.
- An anomaly whose `[StartTime, EndTime]` spans multiple buckets is
  counted once in **every** bucket it overlaps.
- The bucket in progress when Watchtower starts never publishes a partial
  count.
- Nodes appear the first time a pair is seen — they do not exist upfront —
  and persist (dropping to `0` on a window with no anomalies) for the
  lifetime of the Watchtower process.

Counter state is persisted across restarts, so closed-bucket values
survive a Watchtower restart.

Read a single value or subscribe to data changes.

## Object counts

Under `Objects/Objects/CountsLast5m/` there is one `UInt32` variable per
`(LabelName, RoiName)` pair, named `<label>|<roi>`. Each variable holds
the number of **objects** counted for that pair in one **tumbling
5-minute window**, using the same window semantics as the anomaly counts
above (fixed 5-minute buckets, published on close).

Object counts come from each anomaly's cumulative `object_count`
(reported in event metadata). Watchtower tracks the per-event baseline and
sums only the **increments** into the window:

- The first observation of an `EventId` sets its baseline and contributes
  `0`; later observations add `max(0, object_count - baseline)`.
- This makes the window value the total number of new objects counted
  during that window, not a running cumulative total.
- Anomalies that carry no `object_count` are ignored here (they still
  count toward the anomaly counts).
- Per-event baselines are dropped once their event has been idle for ~2
  buckets, keeping persisted state bounded.

Read a single value or subscribe to data changes.

## Active anomaly flags

Under `Objects/Anomaly/Active/` there is one `Boolean` variable per
`(LabelName, RoiName)` pair that has been observed, named
`<label>|<roi>`. The value is `True` while an anomaly of that
`(label, ROI)` pair is currently happening, `False` otherwise.

- Nodes appear the first time a pair is seen — they do not exist upfront.
- A pair is considered active while it keeps receiving `Anomaly` events.
  The flag flips back to `False` ~5 seconds after the last event for
  that pair (checked every 1 second).
- Nodes persist (at value `False`) for the lifetime of the Watchtower
  process once created.

Read a single value or subscribe to data changes. Useful for clients that
want a simple "is anomaly X happening right now?" signal without
consuming the event stream.

## Line enable flags (writeable)

Under `Lines/` there is one object per production line, named by its
`LineId`, each holding a single **writeable** `Boolean` variable
`Enabled`. This is the one **inbound** node group: a client (PLC/SCADA)
writes it to tell Watchtower whether a line is currently running.

- `Enabled = True` means the line is active; `False` pauses Watchtower's
  processing/triggering for that line.
- The value seeds from the last persisted state for the line and defaults
  to `True` (enabled) for a line that has none.
- A client write is applied straight into Watchtower's shared state. The
  initial subscription sample asyncua emits at subscribe time is ignored;
  every later write — including writing the same value again — is applied.
- Line nodes are created at startup for known lines and added as new lines
  appear; they are not removed while the process runs.

Write a value or subscribe to data changes.
