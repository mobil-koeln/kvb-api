# Location

A place: a stop, an address, a sharing vehicle or station, a taxi stand or a point of interest. Used as search result, as origin and destination of journeys and legs, and as entry in `stopSequence`.

## Fields

| Field | Type | Description |
|---|---|---|
| `id` | string | Identifier, see [formats](#id-formats) |
| `areaId` | string | [Area](areas.md) the location belongs to |
| `name` | string | Full name. Stops include the city: `Kalk Post, Köln` |
| `alias` | string | Short name: `Kalk Post` |
| `type` | string | `Station`, `Address` or `Poi` |
| `lat`, `lon` | number | WGS84 coordinates |
| `city` | string | City name. Area `700` only |
| `platform` | string | Platform or stop position. Only inside journeys |
| `distance` | number | Distance to the search position, apparently metres. Only in position searches |
| `zoomLevel` | integer | Always `0` so far |
| `tags` | string[] | Extra labels. Seen on taxi stands as address hint |
| `attributes` | object | Area-specific string values, see below |

`name` and `alias` are missing on e-scooters (area `753`).

## Id formats

| Kind | Example |
|---|---|
| Stop | `de:05315:18010` |
| Stop with platform, inside journeys | `de:05315:18010:1:12` |
| Legacy stop | `900000041` |
| Address or coordinate | `wgs84:50.937501:6.997922` |
| Sharing, taxi, POI | Provider id, numeric or UUID |

Stop ids follow the German DHID scheme. URL-encode ids in path segments.

## Attributes by area

All attribute values are strings, including numbers and booleans.

| Area | Keys |
|---|---|
| `700` Public transport | `vrsnr` |
| `703` Bike sharing | `owner`, `id`, `status`, `availableBikes`, `availableDocks`, `totalDocks` |
| `708` Taxi | `owner`, `id`, `status`, `phone` |
| `725` POI | `id` |
| `753` E-scooter | `owner`, `id`, `status`, `type`, `reserved`, `disabled`, `rangeInMeters`, `rentaluriios`, `rentaluriandroid` |

## Examples

Stop:

```json
{
  "id": "de:05315:18055",
  "areaId": "700",
  "name": "Kalk-Karree, Köln",
  "alias": "Kalk-Karree",
  "type": "Station",
  "lat": 50.935002,
  "lon": 7.003073,
  "city": "Köln",
  "attributes": { "vrsnr": "18055" },
  "zoomLevel": 0
}
```

Bike from area `703`:

```json
{
  "id": "664375175",
  "areaId": "703",
  "name": "BIKE 220796",
  "alias": "BIKE 220796",
  "type": "Station",
  "lat": 50.936689,
  "lon": 7.002092,
  "attributes": {
    "owner": "nextbike",
    "id": "664375175",
    "status": "true",
    "availableBikes": "1",
    "availableDocks": "0",
    "totalDocks": "1"
  },
  "zoomLevel": 0
}
```

## Open questions

- Unit of `distance` is not confirmed.
- Meaning of `zoomLevel`.
- Further values of `type`.
