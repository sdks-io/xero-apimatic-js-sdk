
# Tracking Option

Find out more here: [http://developer.xero.com/documentation/api/tracking-categories/](http://developer.xero.com/documentation/api/tracking-categories/)

*This model accepts additional fields of type unknown.*

## Structure

`TrackingOption`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `trackingOptionId` | `string \| undefined` | Optional | The Xero identifier for a tracking option e.g. ae777a87-5ef3-4fa0-a4f0-d10e1f13073a |
| `name` | `string \| undefined` | Optional | The name of the tracking option e.g. Marketing, East (max length = 100)<br><br>**Constraints**: *Maximum Length*: `100` |
| `status` | [`Status10 \| undefined`](../../doc/models/status-10.md) | Optional | The status of a tracking option |
| `trackingCategoryId` | `string \| undefined` | Optional | Filter by a tracking category e.g. 297c2dc5-cc47-4afd-8ec8-74990b8761e9 |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "TrackingOptionID": "0000171e-0000-0000-0000-000000000000",
  "Name": "Name8",
  "Status": "ACTIVE",
  "TrackingCategoryID": "00000176-0000-0000-0000-000000000000",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

