# API v1

## Overview

This API provides access to detection events. The endpoint retrieves detection events provided by Cerrion. Users can filter events by a timestamp.

## Endpoint

### `GET /api/v1/detections`

Retrieves a list of detection events for a given project. Optionally, results can be filtered using the `since` query parameter.

### Request

- **URL:** `/api/v1/detections`
- **Method:** `GET`
- **Authentication:** Bearer token is required. Include the token in the request header.

#### Query Parameters:

- `since` (optional): A timestamp in ISO 8601 format to filter events created after the specified date. If not provided, events from the last 10 days will be returned.

#### Example Request:

```bash
curl 'https://YOUR-PROJECT.cerrion.com/api/v1/detections?since=2024-10-01T00:00:00Z' \
  -H 'Authorization: Bearer YOUR_ACCESS_TOKEN'
```

### Response

Returns a list of detection events. Each event contains the following fields:

#### Response Fields:

- `event_id` (string): Unique identifier for the event.
- `observation_id` (string): Observation ID related to the event.
- `line_id` (string): Production line identifier.
- `camera_id` (string): Camera identifier.
- `detected_at` (string): The timestamp of when the event was detected (in UTC).
- `duration_seconds` (float): Duration of the event in seconds.
- `roi_name` (string): Region of interest where the event occurred.
- `label` (string): Detailed or general label for the event.

#### Example Response:

```json
[
  {
    "event_id": "878e24eb-bd74-4a3b-b395-cfd8953e24c4",
    "observation_id": "66fc2481164b61fb04c7b576",
    "line_id": "L10",
    "camera_id": "casone",
    "detected_at": "2024-10-01T16:37:01+00:00",
    "duration_seconds": 202.6,
    "roi_name": "L10_6",
    "label": "accumulation_in_mould"
  },
  {
    "event_id": "7f99c334-d468-4cd9-ae95-205eb4a566e6",
    "observation_id": "66fc306b164b61fb04c7b5a2",
    "line_id": "L10",
    "camera_id": "vorto",
    "detected_at": "2024-10-01T17:24:57+00:00",
    "duration_seconds": 22.08,
    "roi_name": "L10_tunnel_entrance",
    "label": "fallen_bottle_conveyor_only"
  }
]
```

### Error Response

If the `since` parameter is invalid, the API returns a `400` error:

```json
{
  "code": 400,
  "message": "Invalid 'since' parameter"
}
```