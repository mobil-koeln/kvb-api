# Areas

The second path segment after `journey` is an area id: `/v2/journey/{areaId}/…`. An area is a data set. Every [`Location`](location.md) names its area in `areaId`.

| Area | Content | Recognised by |
|---|---|---|
| `700` | Public transport stops and addresses | `attributes.vrsnr`, `city` |
| `703` | Bike sharing (KVB-Rad) | `attributes.owner` = `nextbike` |
| `708` | Taxi stands | `attributes.owner` = `taxi` |
| `725` | Points of interest | `type` = `Poi` |
| `753` | E-scooters | `attributes.owner` = `dott` |
| `717` | Aggregator across several areas | Takes the query parameter `areaIds` |
| `732` | Unknown | Returned an empty list |

## Usage

- Journey search, paging and departure boards were only observed with area `700`.
- `locations` works with every area listed above.
- The app queries `717` with `areaIds=703,708,710,713,719,725,736,738,741,749,752,753` and receives locations from the areas that have data nearby. Areas `710`, `713`, `719`, `736`, `738`, `741`, `749` and `752` returned nothing in the recorded region, so their content is unknown.
