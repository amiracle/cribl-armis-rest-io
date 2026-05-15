# Armis Security REST Collector IO

A Cribl Stream pack that collects security data from the [Armis](https://www.armis.com/) platform via the Armis REST API.

## Overview

Armis is an agentless IoT/OT/XIoT security platform that discovers and monitors every managed and unmanaged device on the network. This pack collects the following data types:

| Collector | Data Type | Schedule | Sourcetype |
|-----------|-----------|----------|------------|
| `in_armis_alerts` | Security alerts | Every 5 min | `armis:alert` |
| `in_armis_devices` | Device inventory | Every 6 hours | `armis:device` |
| `in_armis_vulnerabilities` | CVE/vulnerability matches | Every 15 min | `armis:vulnerability` |
| `in_armis_activities` | Network activity | Every 5 min | `armis:activity` |
| `in_armis_policies` | Security policies | Every 6 hours | `armis:policy` |

## Prerequisites

- Cribl Stream 4.17.0 or later
- An active Armis tenant
- An Armis API Secret Key (Settings > API Management > Integrations)

## Authentication

This pack uses short-lived Bearer tokens obtained via `POST /api/v1/access_token/`. At the start of each collector run, Cribl submits your `armis_api_secret_key` to the token endpoint and automatically injects the returned `data.access_token` as an `Authorization: Bearer <token>` header on every subsequent request. No manual token management is required.

## Installation

1. In Cribl Stream, navigate to **Packs > Add Pack > Install from File**.
2. Upload the `.crbl` pack file.
3. Open the pack and configure the required variables (see below).
4. Enable the collectors you need.

## Configuration

### Required Variables

Navigate to **Packs > cribl-armis-rest-io > Variables** and set:

| Variable | Description |
|----------|-------------|
| `armis_api_secret_key` | **REQUIRED** — Your Armis API Secret Key. Generate one at **Settings > API Management**. |
| `armis_tenant_hostname` | **REQUIRED** — Your Armis tenant hostname, e.g. `acme.armis.com`. Do not include `https://`. |

### Optional Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `default_splunk_index` | `armis` | Splunk index for all Armis events. |
| `default_splunk_sourcetype` | `armis:security` | Fallback sourcetype. Each collector overrides this per data type. |

### Enabling Collectors

All collectors are **disabled by default**. To enable a collector:

1. Navigate to **Data > Sources > Collector Jobs** in Cribl Stream.
2. Locate the desired `in_armis_*` job.
3. Click **Edit** and toggle **Enabled** to `on`.
4. Save the configuration.

### Routing Data

All collectors send data to Worker Group Routes (`sendToRoutes: true`). Configure your Cribl Stream pipeline to forward data to Splunk HEC, Elastic, S3, or any other output.

## API Endpoints Used

All requests target `https://<armis_tenant_hostname>`:

| Collector | Endpoint | Method |
|-----------|----------|--------|
| Alerts | `/api/v1/alerts/` | GET |
| Devices | `/api/v1/devices/` | GET |
| Vulnerabilities | `/api/v1/vulnerability-matches/` | GET |
| Activities | `/api/v1/activities/` | GET |
| Policies | `/api/v1/policies/` | GET |

## Pagination

Armis responses wrap records in a `data.results` array and provide a `data.next` cursor URL for subsequent pages. The collectors follow `data.next` up to 100 pages per run with a page size of 500 records. `stopOnEmptyResults` is enabled so runs terminate cleanly when no further data exists.

## State Tracking

Time-series collectors (alerts, vulnerabilities, activities) record the latest event timestamp in Cribl job state. On the next run the time-range query parameter is set to `state.latestTime`, so only new records are fetched. Snapshot collectors (devices, policies) perform a full pull on every scheduled run.

The default lookback on a first run (no saved state) is **7 days**.

## Data Schema

### Alert (`armis:alert`)
```json
{
  "alertId": 12345,
  "type": "Policy Violation",
  "title": "Unencrypted Protocol Used",
  "description": "Device used an unencrypted protocol",
  "severity": "High",
  "status": "UNHANDLED",
  "time": "2024-01-15T10:30:00+00:00",
  "deviceIds": [67890],
  "site": "HQ",
  "activityIds": [111213]
}
```

### Device (`armis:device`)
```json
{
  "id": 67890,
  "name": "Medical-Device-01",
  "type": "Medical Device",
  "category": "IoT",
  "operatingSystem": "VxWorks",
  "operatingSystemVersion": "6.9",
  "manufacturer": "Acme Medical",
  "model": "Infusion Pump X",
  "macAddress": "aa:bb:cc:dd:ee:ff",
  "ipAddress": "192.168.1.100",
  "site": "Hospital Floor 3",
  "zone": "Clinical Network",
  "riskLevel": 75,
  "firstSeen": "2023-06-01T08:00:00+00:00",
  "lastSeen": "2024-01-15T10:28:00+00:00"
}
```

### Vulnerability (`armis:vulnerability`)
```json
{
  "deviceId": 67890,
  "cveUid": "CVE-2021-44228",
  "cvss2Score": 9.3,
  "cvss3Score": 10.0,
  "title": "Log4Shell Remote Code Execution",
  "risk": "Critical",
  "patchAvailable": true,
  "firstDetected": "2024-01-10T00:00:00+00:00",
  "lastDetected": "2024-01-15T10:00:00+00:00"
}
```

### Activity (`armis:activity`)
```json
{
  "activityUUID": "abc123",
  "type": "Connection",
  "time": "2024-01-15T10:25:00+00:00",
  "deviceId": 67890,
  "remoteDeviceId": 11111,
  "protocol": "HTTP",
  "port": 80,
  "direction": "Outbound"
}
```

### Policy (`armis:policy`)
```json
{
  "id": 999,
  "name": "No Unencrypted Protocols",
  "description": "Alert when devices use unencrypted network protocols",
  "enabled": true,
  "severity": "High",
  "action": "Alert"
}
```

## Rate Limiting

The collectors use exponential backoff for `429` and `503` responses:

- Initial interval: 1 second
- Multiplier: 2×
- Maximum interval: 20 seconds
- Maximum retries: 5
- Respects the `retry-after` response header

## Troubleshooting

| Symptom | Likely Cause | Fix |
|---------|-------------|-----|
| `401 Unauthorized` | Invalid secret key | Regenerate the API Secret Key in Armis Settings and update `armis_api_secret_key`. |
| `403 Forbidden` | Insufficient API permissions | Ensure the API key has read access to the required data types in Armis. |
| No data collected | Wrong tenant hostname | Verify `armis_tenant_hostname` matches your Armis tenant URL exactly (no `https://`). |
| Duplicate events | State reset or clock skew | Check job state. Collectors deduplicate via timestamp; slight overlap is expected after a restart. |
| Empty `data.results` | AQL timeframe out of range | Clear job state so collectors fall back to the 7-day default lookback. |

## License

Apache 2.0 — see [LICENSE](LICENSE).

## Support

- [Armis API Documentation](https://developer.armis.com/)
- [Cribl Community](https://community.cribl.io/)
- [GitHub Issues](https://github.com/criblpacks/cribl-armis-rest-io/issues)
