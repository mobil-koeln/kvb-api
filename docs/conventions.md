# Conventions

## Time formats

The API uses four representations:

| Where | Format | Example |
|---|---|---|
| Request parameters `date`, `time` | ISO 8601 with offset | `2026-12-11T19:00:00+01:00` |
| [Journey](journey.md) and leg times | Epoch milliseconds | `1797010920000` |
| [Departure](board.md) `departureTime`, `arrivalTime` | Local time, offset without colon | `2026-12-11T19:07:00+0100` |
| Departure `schedule`, `realtime`, [Message](message.md) | ISO 8601 in UTC | `2026-12-11T17:57:00.000+00:00` |

The offset without colon is not valid RFC 3339. Strict parsers reject it.

Durations and delays are whole minutes, distances whole metres.

## Encoding

- Encode `+` in request timestamps as `%2B`. Unencoded it is read as a space.
- Location ids contain colons. URL-encode them in path segments. The app sends them unencoded, both forms were accepted.
- `recallId` contains a colon and is sent unencoded by all known clients.
- Responses are UTF-8 JSON, gzip-compressed when requested.

## Request headers

No authentication is needed for the documented endpoints. The KVB app sends two custom headers:

| Header | Example | Description |
|---|---|---|
| `appver` | `KVB/2.4.0-iOS` | App name, version and platform |
| `appinstid` | 32 hex characters | Installation id of the app |

Other clients call the same endpoints without these headers, so they appear to be optional. `appinstid` identifies an installation. Do not publish a real one.

## Responses

- Lists are bare JSON arrays without envelope or paging metadata.
- An empty result is `[]` with status 200.
- Error responses have not been recorded.

## Infrastructure

Responses carry `x-cumo-env: kvb` and `context-path: /openapi/v2` or `/openapi/v3`. The host sits behind a web application firewall that sets session cookies. Clients do not need to send them back.
