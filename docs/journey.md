# Journey

One connection from origin to destination. Journey endpoints return a bare JSON array of journeys, three per request in all recorded responses, or `[]` when nothing is found.

## Journey

| Field | Type | Description |
|---|---|---|
| `id` | string | `{areaId}:0:{recallId}` |
| `recallId` | string | `{searchId}:{index}`, handle for `journey/next`, `journey/previous` and `journey/last` |
| `areaId` | string | [Area](areas.md), `700` |
| `origin`, `destination` | [Location](location.md) | Start and end, with `platform` |
| `departure`, `arrival` | integer | Epoch milliseconds |
| `legs` | Leg[] | Sections of the journey in travel order |
| `products` | [Product](product.md)[] | Tariff products covering the journey |
| `priceCategory` | string | Meaning unknown, `1` so far |
| `info` | array | Always empty so far |

### Paging

Take `recallId` from a journey of the current result and call:

| Endpoint | Returns |
|---|---|
| `journey/next/{recallId}` | Later connections |
| `journey/previous/{recallId}` | Earlier connections |
| `journey/last/{recallId}` | Last connections of the service day |

A `recallId` has the form `{searchId}:{index}`, where `index` is the position of the journey in its result (`0`, `1`, `2`). Each response belongs to a new `searchId`. The app pages with the `recallId` of the first journey.

## Leg

A leg is either a ride or a footpath. They differ in the fields they carry:

| Field | Type | Ride | Footpath | Description |
|---|---|---|---|---|
| `departure`, `arrival` | integer | yes | yes | Epoch milliseconds |
| `origin`, `destination` | [Location](location.md) | yes | yes | |
| `transport` | [Transport](transport.md) | yes | yes | Footpaths have `icon` = `WALK` |
| `stopSequence` | Location[] | yes | yes | Stops after the origin. Footpaths list the destination only |
| `shape` | string[] | yes | yes | Geometry as `lat,lon` strings |
| `schedule` | LegSchedule | yes | no | Planned times |
| `realtime` | LegRealtime | yes | no | Live times, `{}` without live data |
| `duration` | integer | no | yes | Minutes |
| `distance` | integer | no | yes | Metres |

### LegSchedule

| Field | Type | Description |
|---|---|---|
| `departure`, `arrival` | integer | Planned times, epoch milliseconds |

### LegRealtime

| Field | Type | Description |
|---|---|---|
| `departure`, `arrival` | integer | Expected times, epoch milliseconds |
| `departureDelay`, `arrivalDelay` | integer | Delay in minutes |

An empty object means no live data. Check for the keys before reading them.

## Example

Shortened: one stop per `stopSequence`, two points per `shape`.

```json
{
  "id": "700:0:46287ef1-82e1-4366-802c-2e5a5018b025:0",
  "recallId": "46287ef1-82e1-4366-802c-2e5a5018b025:0",
  "areaId": "700",
  "origin": { "id": "de:05315:18010:1:12", "alias": "Kalk Post", "platform": "1" },
  "destination": { "id": "de:05315:11907:1:12", "alias": "Bf Deutz/Messe LANXESS arena", "platform": "1" },
  "departure": 1797010920000,
  "arrival": 1797011280000,
  "legs": [
    {
      "departure": 1797010920000,
      "arrival": 1797011100000,
      "schedule": { "departure": 1797010920000, "arrival": 1797011100000 },
      "realtime": { "departure": 1797010920000, "arrival": 1797011220000, "departureDelay": 0, "arrivalDelay": 2 },
      "origin": { "id": "de:05315:18010:1:12", "alias": "Kalk Post" },
      "destination": { "id": "de:05315:11907:1:12", "alias": "Bf Deutz/Messe LANXESS arena" },
      "transport": { "motType": "tram", "name": "1", "direction": "Weiden West", "headsign": "Weiden West", "lineNumber": "1", "icon": "TRAM", "color": "#143e74" },
      "stopSequence": [ { "id": "de:05315:11914:1:12", "alias": "Köln Deutz Technische Hochschule" } ],
      "shape": [ "50.937500,6.997920", "50.937140,6.993690" ]
    },
    {
      "departure": 1797011100000,
      "arrival": 1797011280000,
      "origin": { "id": "de:05315:11907:1:12", "alias": "Bf Deutz/Messe LANXESS arena" },
      "destination": { "id": "de:05315:11901:7:71", "alias": "Köln Messe/Deutz Bf" },
      "transport": { "type": "100", "motType": "", "name": "Fußweg", "direction": "", "lineNumber": "", "icon": "WALK", "color": "#000000" },
      "stopSequence": [ { "id": "de:05315:11901:7:71", "alias": "Köln Messe/Deutz Bf" } ],
      "shape": [ "50.939880,6.977410", "50.939820,6.977940" ],
      "duration": 3,
      "distance": 227
    }
  ],
  "products": [
    { "id": "K", "price": 290, "name": "Preisstufe K", "attributes": { "tariffLevel": "K", "firstZone": "2100", "lastZone": "2100", "zones": "1" } }
  ],
  "priceCategory": "1",
  "info": []
}
```

## Open questions

- Meaning of the query parameters `flags` and `ptrans`.
- A search from a `wgs84:` origin returned `[]`, so routing from addresses is unverified.
- Structure of `info` items and meaning of `priceCategory`.
