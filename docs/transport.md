# Transport

The line or mode used on a [leg](journey.md#leg) or a [departure](board.md#departure).

## Fields

| Field | Type | Description |
|---|---|---|
| `motType` | string | Mode of transport, empty on footpaths |
| `name` | string | Line name, `Fußweg` on footpaths |
| `lineNumber` | string | Line number, empty on footpaths |
| `direction` | string | Destination of the vehicle |
| `headsign` | string | Text on the vehicle. Absent on footpaths |
| `icon` | string | Icon key |
| `color` | string | Hex colour of the line |
| `type` | string | Only on footpaths, value `100`. Meaning unknown |

## Observed values

| `motType` | `icon` | Seen for |
|---|---|---|
| `tram` | `TRAM` | Stadtbahn lines |
| `bus` | `CITYBUS` | Bus lines |
| `suburbanRailway` | `CITYRAIL` | S-Bahn |
| `regionalRail` | not recorded | Regional trains |
| empty | `WALK` | Footpaths |

Both sets are open. The request parameter `ptrans` uses a third vocabulary (`citybus`, `regionalbus`) whose full list is unknown.

## Example

```json
{
  "motType": "tram",
  "name": "1",
  "direction": "Weiden West",
  "headsign": "Weiden West",
  "lineNumber": "1",
  "icon": "TRAM",
  "color": "#143e74"
}
```
