# Cerrion Count MQTT Topic Structure and Payload Schema

## MQTT Topic Structure

Cerrion uses a hierarchical topic tree so that the relevant data can be easily filtered.

```
cerrion/<customer_name>/<plant_name>/<line_name>/<roi>/<metric_type>
```

- **cerrion**: fixed prefix.
- **customer_name**: customer identifier (e.g. `plantA`).
- **plant_name**: plant identifier (e.g. `plantA`).
- **line_name**: production line identifier (e.g. `L1`).
- **roi**: region of interest identifier (e.g. `lehrReject`).
- **metric_type**: either `count` or `downtime`.

**Examples**  
- Count:  
  ```
  cerrion/worldGlass/plantA/L1/hotEndReject/count
  ```  
- Downtime:  
  ```
  cerrion/worldGlass/plantA/L1/Section2/downtime
  ```

## Message Payload Schema

Both metrics share a common envelope; the only difference is the final field.

| Field         | Type     | Description                                                            |
|---------------|----------|------------------------------------------------------------------------|
| `timestamp`   | string   | ISO 8601 UTC end of interval, e.g. `2025-04-30T14:05:00Z`               |
| `interval_s`  | integer  | Length of the interval in seconds (30, 60, …, 300)                     |
| **Either**    |          |                                                                        |
| `count`       | integer  | Number of objects detected in the interval (for `/count`)             |
| **Or**        |          |                                                                        |
| `downtime_s`  | integer  | Total downtime in seconds during the interval (for `/downtime`)        |

### Full JSON Schema (Count)
```json
{
  "timestamp": "2025-04-30T14:05:00Z",
  "interval_s": 60,
  "count": 17
}
```

### Full JSON Schema (Downtime)
```json
{
  "timestamp": "2025-04-30T14:05:00Z",
  "interval_s": 60,
  "downtime_s": 12
}
```

## Quality of Service & Retention

- **QoS**:  
  - Recommended **1** (at least once) to balance reliability and throughput.  
  - Use **2** if you absolutely cannot tolerate duplicates.
- **Retain flag**:  
  - Usually **false** for time-series pushes.  
  - If set **retain=true**, late subscribers will receive the latest interval.

## Example Publish Calls

Below are example commands using `mosquitto_pub`. Adjust host, port, client ID, and credentials as needed.

```bash
# Publish a count of 17 for the 14:04–14:05 UTC interval
mosquitto_pub \
  -h mqtt.example.com \
  -p 1883 \
  -t "cerrion/worldGlass/plantA/L1/hotEndReject/count" \
  -q 1 \
  -m '{
        "timestamp":"2025-04-30T14:05:00Z",
        "interval_s":60,
        "count":17
      }'
```

```bash
# Publish 12 s of downtime for the same interval
mosquitto_pub \
  -h mqtt.example.com \
  -p 1883 \
  -t "cerrion/worldGlass/plantA/L1/Section2/downtime" \
  -q 1 \
  -m '{
        "timestamp":"2025-04-30T14:05:00Z",
        "interval_s":60,
        "downtime_s":12
      }'
```