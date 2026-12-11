# Product

A tariff product that covers a [journey](journey.md). Listed in `Journey.products`.

## Fields

| Field | Type | Description |
|---|---|---|
| `id` | string | Product key, equals the tariff level so far |
| `name` | string | Display name |
| `price` | integer | Smallest currency unit, apparently euro cents |
| `attributes` | object | String values, see below |

### Attributes

| Key | Description |
|---|---|
| `tariffLevel` | VRS price level, for example `K` or `1b` |
| `firstZone`, `lastZone` | Tariff zones of origin and destination |
| `zones` | Number of zones travelled |

## Example

```json
{
  "id": "K",
  "price": 290,
  "name": "Preisstufe K",
  "attributes": { "tariffLevel": "K", "firstZone": "2100", "lastZone": "2100", "zones": "1" }
}
```

## Open questions

- Which ticket type the price refers to. The product catalogue is a separate [asset](asset.md).
- Whether more than one product per journey occurs.
