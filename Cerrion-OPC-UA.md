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
│   ├── CountsLast5m/<label>|<roi>  : UInt32   anomalies per 5-min window
│   └── Active/<label>|<roi>        : Boolean  anomaly happening right now
├── Activation                  ← event source
├── Objects
│   └── CountsLast5m/<label>|<roi>  : UInt32   objects per 5-min window
└── Lines
    └── <line_id>/Enabled       : Boolean (writeable)  line running?
```

Count and flag variables are named `<label>|<roi>`. A missing label or ROI
shows as `<unknown>`. Nodes appear the first time their pair is seen and
stay for the rest of the session.

## Events

Two event types are emitted, both inheriting `BaseEventType` (so standard
fields like `EventId`, `Time`, `Message`, `Severity` are always present).
Subscribe to events on the matching source object.

### `Anomaly` — one per anomaly detected

| Field       | Type     | Description                                          |
|-------------|----------|------------------------------------------------------|
| `EventId`   | String   | Stable identifier of the anomaly                     |
| `LabelName` | String   | Classifier label (e.g. `operator_resolving_anomaly`) |
| `RoiName`   | String   | Region of interest                                   |
| `LineId`    | String   | Production line                                      |
| `CameraId`  | String   | Camera that produced the frame                       |
| `StartTime` | DateTime | Anomaly start (UTC)                                  |
| `EndTime`   | DateTime | Anomaly end (UTC)                                    |

### `Activation` — one per device activation decision

| Field            | Type   | Description                        |
|------------------|--------|------------------------------------|
| `DeviceId`       | String | Target device                      |
| `TriggerId`      | String | Rule that matched                  |
| `ActivationType` | String | Device activation category         |
| `LineId`         | String | Production line                    |
| `CameraId`       | String | Camera                             |
| `EventId`        | String | Originating anomaly's event ID     |
| `LabelName`      | String | Originating anomaly's label        |
| `RoiName`        | String | Originating anomaly's ROI          |

## Counts (5-minute windows)

`Anomaly/CountsLast5m/<label>|<roi>` holds the number of anomalies for that
pair in a 5-minute window; `Objects/CountsLast5m/<label>|<roi>` holds the
number of objects counted for that pair in the same window.

Windows are fixed 5-minute blocks aligned to the clock (not a sliding
window). Each value updates once at the end of its window and stays put
until the next boundary — expect it to step every 5 minutes, not change
continuously. Read once or subscribe to data changes.

## Active anomaly flags

`Anomaly/Active/<label>|<roi>` is `True` while an anomaly of that pair is
happening and flips back to `False` about 5 seconds after the last sighting.
A simple "is anomaly X happening right now?" signal without consuming the
event stream.

## Line enable flags (writeable)

`Lines/<line_id>/Enabled` is a writeable Boolean telling Watchtower whether a
line is running. Write `True` to enable a line, `False` to pause Watchtower's
processing for it. This is the only inbound node — a PLC/SCADA client writes
it; Watchtower applies the new value immediately. Lines default to enabled.
