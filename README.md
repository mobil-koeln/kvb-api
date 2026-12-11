# KVB API (unofficial)

OpenAPI description of the API behind `kvb.mobilesticket.de`, the backend used by the app and ticket portal of Kölner Verkehrs-Betriebe (KVB). It covers stop and position search, departure boards, connection search, sharing vehicles, app assets and in-app messages.

> **Unofficial.** This project is not affiliated with, published by or supported by Kölner Verkehrs-Betriebe AG. The API is undocumented and can change or disappear without notice.

[![Lint](https://github.com/mobil-koeln/kvb-api/actions/workflows/lint.yml/badge.svg)](https://github.com/mobil-koeln/kvb-api/actions/workflows/lint.yml)

## Contents

| Path | Purpose |
|---|---|
| [`openapi.yaml`](openapi.yaml) | OpenAPI 3.0.3 description, the single source of truth |
| [`docs/`](docs/README.md) | Type reference with field descriptions, examples and open questions |
| [`requests.http`](requests.http) | Example requests for the VS Code REST Client and JetBrains HTTP Client |
| [`redocly.yaml`](redocly.yaml) | Lint configuration |
| [`CHANGELOG.md`](CHANGELOG.md) | Changes to the description |

## Endpoints

Base URL: `https://kvb.mobilesticket.de/openapi`

### Journey module, API v2

`{areaId}` selects a data set. Use `700` for public transport. See [Areas](docs/areas.md).

| Method | Path | Description | Returns |
|---|---|---|---|
| `GET` | `/v2/journey/{areaId}/locations` | Search locations by name or position | [Location](docs/location.md)[] |
| `GET` | `/v2/journey/{areaId}/locations/nearposition` | Resolve a position to an address | [Location](docs/location.md)[] |
| `GET` | `/v2/journey/{areaId}/location/{locationId}/board` | Departure board of a stop | [Board](docs/board.md) |
| `GET` | `/v2/journey/{areaId}/journey/{originId}/{destinationId}` | Search connections | [Journey](docs/journey.md)[] |
| `GET` | `/v2/journey/{areaId}/journey/next/{recallId}` | Later connections | [Journey](docs/journey.md)[] |
| `GET` | `/v2/journey/{areaId}/journey/previous/{recallId}` | Earlier connections | [Journey](docs/journey.md)[] |
| `GET` | `/v2/journey/{areaId}/journey/last/{recallId}` | Last connections of the day | [Journey](docs/journey.md)[] |

### Assets module, API v2

| Method | Path | Description | Returns |
|---|---|---|---|
| `GET` | `/v2/assets/{assetGroupId}` | List assets with current versions | [AssetIndex](docs/asset.md) |
| `GET` | `/v2/assets/{assetGroupId}/{assetName}/{assetVersion}` | Fetch one asset | Not recorded |

### Notification module, API v3

| Method | Path | Description | Returns |
|---|---|---|---|
| `GET` | `/v3/notification/api/message/active` | Active in-app message | [Message](docs/message.md) |

No authentication is required for these endpoints. See [Conventions](docs/conventions.md) for headers, encoding and time formats.

## Quick start

```bash
BASE=https://kvb.mobilesticket.de/openapi/v2/journey/700

# Find a stop by name
curl -s "$BASE/locations?q=Neumarkt&type=S&limit=10"

# Stops within 2 km of a position
curl -s "$BASE/locations?type=s&radius=2000&lat=50.937501&lon=6.997922"

# Departures of a stop
curl -s "$BASE/location/de:05315:18010/board?type=d&time=2026-12-11T19:00:00%2B01:00"

# Connections between two stops
curl -s "$BASE/journey/de:05315:18010/900000041?via=&date=2026-12-11T19:00:00%2B01:00&ptrans=&flags=00000"

# Later connections, with the recallId of a journey from the previous response
curl -s "$BASE/journey/next/$RECALL_ID"
```

Encode the `+` of the UTC offset as `%2B`.

## Things to know

- **Areas:** `700` is public transport. Bikes (`703`), taxi stands (`708`), points of interest (`725`) and e-scooters (`753`) are separate areas, and `717` aggregates several of them.
- **Three time formats in responses:** epoch milliseconds in journeys, local time with a `+0100` offset on departures, UTC ISO strings in nested `schedule` and `realtime` objects.
- **Large boards:** the departure board ignores `limit` and returned 645 entries for 24 hours.
- **Live data:** legs and departures carry `realtime` next to `schedule`. It is empty or absent when no live data exists.
- **Prices:** journeys include tariff products with a price in cents.

## Status of the description

Version 0.2.0 is based on recorded traffic of the KVB iOS app 2.4.0 from December 2026, in addition to client code. Every recorded response validates against the schemas, and no recorded field is missing from them.

| Part | Confidence |
|---|---|
| Paths, query parameters, response schemas of the journey module | High, recorded |
| Asset index and message schema | High, recorded once |
| Area ids `700`, `703`, `708`, `725`, `753`, `717` | High, recorded |
| Units of `distance` and `radius`, currency unit of `price` | Medium, inferred from values |
| Request parameters `flags` and `ptrans`, further values of `type` | Unknown |
| Content of individual assets | Not recorded |
| Error responses | Not recorded |
| Ticket purchase and account endpoints | Not covered |

Open questions per type are listed at the end of each page in [`docs/`](docs/README.md).

## Working with the description

Requires Node.js 20 or newer.

```bash
# Validate and lint
npx @redocly/cli@2 lint openapi.yaml

# Live preview in the browser
npx @redocly/cli@2 preview

# Build a static HTML page
npx @redocly/cli@2 build-docs openapi.yaml --output dist/index.html
```

Generate a client with [OpenAPI Generator](https://openapi-generator.tech/), for example:

```bash
npx @openapitools/openapi-generator-cli generate -i openapi.yaml -g go -o ./client
```

## Contributing

Corrections and additions are welcome, especially recorded responses that answer the open questions.

1. Change `openapi.yaml`. Document only what a request or response shows, and mark assumptions as such in the `description`.
2. Update the matching page in `docs/` when a type changes.
3. Run the lint command above. The same check runs on every pull request.
4. Add an entry to `CHANGELOG.md` and raise `info.version`: patch for clarifications, minor for additions, major for breaking corrections.

Before sharing recorded traffic, remove positions, addresses, account ids, the `appinstid` header and cookies.
