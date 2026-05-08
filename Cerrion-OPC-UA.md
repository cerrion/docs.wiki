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
│   ├── CountsLast5m            ← rolling count variables, one per (label, ROI)
│   │   ├── <label>|<roi>  : UInt32
│   │   └── ...
│   └── Active                  ← live boolean variables, one per (label, ROI)
│       ├── <label>|<roi>  : Boolean
│       └── ...
└── Activation                  ← event source
```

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

## Rolling anomaly counts

Under `Objects/Anomaly/CountsLast5m/` there is one `UInt32` variable per
`(LabelName, RoiName)` pair that has been observed, named
`<label>|<roi>`. Each variable holds the number of `Anomaly` events
received for that pair in the **trailing 5-minute window**.

- Nodes appear the first time a pair is seen — they do not exist upfront.
- Values decay automatically: a pair that stops appearing will drop to
  `0` within ~30 seconds of its last event aging out of the window.
- Nodes persist (at value `0`) for the lifetime of the Watchtower process
  once created.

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
