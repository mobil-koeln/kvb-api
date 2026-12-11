# Changelog

All notable changes to the API description are documented here.
The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and `info.version` in `openapi.yaml` follows [Semantic Versioning](https://semver.org/).

## [0.2.0] - 2026-12-11

Reworked against recorded traffic of the KVB iOS app 2.4.0. All recorded responses validate against the schemas.

### Added

- Position search on `GET /v2/journey/{areaId}/locations` with `lat`, `lon`, `radius`, `dlat`, `dlon` and `areaIds`
- `GET /v2/journey/{areaId}/locations/nearposition`
- `GET /v2/journey/{areaId}/journey/last/{recallId}`
- `GET /v2/assets/{assetGroupId}` and `GET /v2/assets/{assetGroupId}/{assetName}/{assetVersion}`
- `GET /v3/notification/api/message/active`
- `limit` on the departure board
- Schemas `Product`, `LegSchedule`, `LegRealtime`, `AssetIndex`, `Asset`, `Message`, `EpochMillis`
- Fields on `Location`, `Journey`, `Leg`, `Transport`, `Board` and `Departure`
- Type reference in `docs/`

### Changed

- **Breaking:** server URL is now `https://kvb.mobilesticket.de/openapi`. Paths carry the version and module prefix, for example `/v2/journey/{areaId}/locations`.
- **Breaking:** the server variable `tenantId` became the path parameter `areaId`. `700` is the public transport area, not a tenant.
- `Location.lat` and `Location.lon` are numbers.
- Journey responses are a bare array. The object wrapper alternative was removed.
- `q` and `type` on `locations` are optional because position search works without them.

## [0.1.0] - 2026-12-11

### Added

- Stop search: `GET /locations`
- Departure board: `GET /location/{locationId}/board`
- Connection search: `GET /journey/{originId}/{destinationId}`
- Paging: `GET /journey/next/{recallId}` and `GET /journey/previous/{recallId}`
- Schemas for locations, journeys, legs and transports, limited to fields seen in client code
