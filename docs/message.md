# Message

An in-app message, returned by `GET /v3/notification/api/message/active`. This is the only known endpoint of API version 3.

## Fields

| Field | Type | Description |
|---|---|---|
| `id` | integer | Message id |
| `subject` | string | Title |
| `body` | string | Text, HTML when `htmlTemplate` is true |
| `htmlTemplate` | boolean | Whether `body` is HTML |
| `startDateTime`, `endDateTime` | string | Validity period, UTC |
| `deliveryType` | string | `POP_UP` |
| `marketingType` | string | `ALL` |
| `subscriptionType` | string | `ALL` |
| `channelId` | integer[] | Channels the message is shown in |
| `disabled` | boolean | |
| `frequency` | string | How often it is shown, `DAY` |
| `maxAppearance` | integer | Maximum number of displays |
| `deeplink` | string or null | Target inside the app |

Only one value was observed for each enum-like field.

## Request

| Parameter | Description |
|---|---|
| `channelId` | `2201` for the KVB iOS app |
| `accountId` | Empty when not signed in |

## Example

```json
{
  "id": 111,
  "subject": "Fahrplanwechsel am 13.12.2026",
  "body": "<p>Am <strong>13.12.2026</strong> ändern sich die Fahrpläne.</p>",
  "htmlTemplate": true,
  "startDateTime": "2026-12-10T23:05:00Z",
  "endDateTime": "2026-12-14T22:55:00Z",
  "deliveryType": "POP_UP",
  "marketingType": "ALL",
  "subscriptionType": "ALL",
  "channelId": [2201],
  "disabled": false,
  "frequency": "DAY",
  "maxAppearance": 2,
  "deeplink": null
}
```

## Open questions

- The response when no message is active.
- Whether several active messages are possible. The response is a single object.
