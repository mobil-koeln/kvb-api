# Asset

Versioned static resources the app loads at start. `GET /v2/assets/{assetGroupId}` returns the index, each entry points to its content.

## AssetIndex

| Field | Type | Description |
|---|---|---|
| `assets` | Asset[] | All assets of the group |

## Asset

| Field | Type | Description |
|---|---|---|
| `name` | string | Asset key |
| `version` | integer | Current version, increases on change |
| `href` | string | URL of the content: `…/assets/{assetGroupId}/{name}/{version}` |

The version is part of the URL, so content can be cached indefinitely per version. Fetch the index to detect updates.

## Assets of group 22

Group `22` is the one the KVB app requests.

| Name | Version on 2026-12-11 | Presumed content |
|---|---|---|
| `product-catalog` | 75 | Ticket products |
| `tariffarea` | 11 | Tariff zones |
| `lineNetworkPlan` | 28 | Network map |
| `config` | 68 | App configuration |
| `marketingInfo` | 21 | Marketing content |
| `appUpdate` | 18 | Update hints |
| `AGB` | 16 | Terms and conditions |
| `agb` | 15 | Terms and conditions |
| `imprint` | 8 | Imprint |
| `MORE_IMAGE` | 7 | Image |
| `KVB.1` | 6 | Unknown |
| `IPSI.1` | 3 | Unknown |

The content column is inferred from the names. No asset content has been recorded yet.

## Example

```json
{
  "assets": [
    { "name": "product-catalog", "href": "https://kvb.mobilesticket.de/openapi/v2/assets/22/product-catalog/75", "version": 75 },
    { "name": "tariffarea", "href": "https://kvb.mobilesticket.de/openapi/v2/assets/22/tariffarea/11", "version": 11 }
  ]
}
```
