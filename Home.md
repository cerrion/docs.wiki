# Cerrion API Documentation

This wiki provides a concise overview of the APIs available in the Cerrion solution.

## Edge Server APIs

The edge server hosts the following APIs for local / on-premise integration:

- **[OPC UA API](/cerrion/docs/wiki/Cerrion-OPC-UA)**
  - Provides access to machine and process data through standard OPC UA connections.
  - Ideal for industrial devices and SCADA systems that require secure, interoperable data exchange.

- **[MQTT API](/cerrion/docs/wiki/Count-and-downtime-MQTT-API)**
  - Supports lightweight publish/subscribe messaging for real-time telemetry and event data.
  - Commonly used for low-bandwidth, high-frequency edge communication.

## Cloud APIs

These cloud-hosted APIs are used for higher-level analytics and business workflows:

- **[Detections API](/cerrion/docs/wiki/Detections-API)**
  - Offers event and anomaly detection data produced by the cloud service.
  - Use it to retrieve detection summaries, timestamps, categories, and related metadata.

- **[Alerts API](/cerrion/docs/wiki/Alerts-API)**
  - Offers alerts data, containing detections that occur multiple times within a time window.
  - Use it to retrieve alerts data, configurations, timestamps, and actions taken.

- **[Downtime API](/cerrion/docs/wiki/Downtime-API)**
  - Provides access to equipment downtime records and analysis.
  - Designed to support production performance monitoring, root cause analysis, and reporting.

## How to Use This Wiki

Each API has its own page with details about available endpoints, request/response formats, and examples:

- [API-Authentication.md](/cerrion/docs/wiki/API-Authentication) — Request and use the Bearer token required for REST access
- [Cerrion-OPC-UA.md](/cerrion/docs/wiki/Cerrion-OPC-UA) — OPC UA API details
- [Count-and-downtime-MQTT-API.md](/cerrion/docs/wiki/Count-and-downtime-MQTT-API) — MQTT API details
- [Detections-API.md](/cerrion/docs/wiki/Detections-API) — Detections Cloud API details
- [Alerts-API.md](/cerrion/docs/wiki/Alerts-API) — Alerts API details
- [Downtime-API.md](/cerrion/docs/wiki/Downtime-API) — Downtime Cloud API details

If you need a quick overview of the services installed on edge versus cloud, start with the sections above and then open the corresponding API page for implementation details.
