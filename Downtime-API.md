# Downtime API

The **Downtime API** provides access to automatically detected downtime events for production lines monitored by Cerrion. Each downtime event includes relevant metadata, such as time intervals, line/ROI identifiers, and downtime durations.
Not all downtime events are guaranteed to have a corresponding video.

## Endpoint

```
GET /api/v1/downtime
```

### Base URL

```
https://YOUR-PROJECT.cerrion.com
```

## Authentication

All requests **must** include a valid Bearer token in the `Authorization` header.

Example:
```
-H "Authorization: Bearer <your_token>"
```

---

## Request

### Parameters

| Name    | Type   | Required | Description                                                        |
|---------|--------|----------|--------------------------------------------------------------------|
| since   | string | No       | ISO 8601 UTC timestamp. Returns events detected at or after this time.  |

#### Example Request

```bash
curl -i 'https://<your_project>.cerrion.com/api/v1/downtime?since=2025-05-22T00:00:00Z' \
  -H 'Authorization: Bearer <your_token>'
```

---

## Response

A successful response returns an **array of downtime events** (JSON).

### Example Response

```json
[
  {
    "event_id": "702a81f9-f7ab-41af-b63e-04564257dc2s",
    "line_name": "L25",
    "roi_name": "L25_2",
    "detected_at": "2025-05-22T00:01:09+00:00",
    "updated_at": "2025-05-22T00:16:19+00:00",
    "downtime_seconds": 68.0
  },
  {
    "event_id": "f8d142a2-5abb-4b0e-bbf4-e9fbaf13978k",
    "line_name": "L21",
    "roi_name": "L21_4",
    "detected_at": "2025-05-22T00:01:35+00:00",
    "updated_at": "2025-05-22T00:17:16+00:00",
    "downtime_seconds": 23.67
  }
]
```

---

## Fields

| Field            | Type    | Description                                                                  |
|------------------|---------|------------------------------------------------------------------------------|
| event_id         | string  | Unique identifier for the downtime event.                                     |
| line_name        | string  | Name of the production line.                                                  |
| roi_name         | string  | Name of the region of interest (ROI) where the downtime was detected.         |
| detected_at      | string  | ISO 8601 UTC timestamp when the downtime started.                             |
| updated_at       | string  | ISO 8601 UTC timestamp when the downtime event was last updated.              |
| downtime_seconds | float   | Duration of the downtime event, in seconds.                                   |

---

## Changelog

- **2025-05-26** – Initial documentation.