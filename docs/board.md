# Board

Departures of one stop, returned by `location/{locationId}/board`.

## Board

| Field | Type | Description |
|---|---|---|
| `location` | [Location](location.md) | The stop, reduced to `id`, `name`, `alias`, `type`, `zoomLevel` |
| `departures` | Departure[] | Not strictly ordered by `departureTime`, sort on the client |
| `arrivals` | array | Empty for `type=d` |

The query parameter `limit` did not limit the result: a request with `limit=20` returned 645 departures covering the following 24 hours. Plan for large responses.

## Departure

| Field | Type | Description |
|---|---|---|
| `departureTime` | string | Local time, `2026-12-11T19:07:00+0100` |
| `arrivalTime` | string | Same format |
| `platform` | string | Platform or stop position, for example `1` or `B` |
| `schedule.departure` | string | Planned departure, UTC |
| `realtime.departure` | string | Expected departure, UTC. `realtime` is absent without live data |
| `line` | object | `name`, `shortName`, `longName` |
| `route.id` | string | Route identifier |
| `trip` | object | Destination as `headsign` and `headSign`, same value |
| `transport` | [Transport](transport.md) | Line and mode |

### Reading the times

`departureTime` already includes the delay. In the example below the planned departure is 18:57, the expected one 19:07, and `departureTime` shows 19:07. To get the delay, compare `realtime.departure` with `schedule.departure`.

The three time fields use two formats, see [Conventions](conventions.md#time-formats).

## Example

```json
{
  "arrivalTime": "2026-12-11T19:07:00+0100",
  "departureTime": "2026-12-11T19:07:00+0100",
  "trip": { "headSign": "Breslauer Platz/Hbf", "headsign": "Breslauer Platz/Hbf" },
  "route": { "id": "1:2337:22:1:11122026" },
  "line": { "name": "171", "shortName": "171", "longName": "171" },
  "platform": "B",
  "realtime": { "departure": "2026-12-11T18:07:00.000+00:00" },
  "schedule": { "departure": "2026-12-11T17:57:00.000+00:00" },
  "transport": { "motType": "bus", "name": "171", "direction": "Breslauer Platz/Hbf", "headsign": "Breslauer Platz/Hbf", "lineNumber": "171", "icon": "CITYBUS", "color": "#e3000f" }
}
```

## Open questions

- Values of `type` other than `d`, and the structure of `arrivals`.
- Whether any parameter limits the number of departures.
