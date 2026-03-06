
# Tracking Category

Find out more here: [http://developer.xero.com/documentation/api/tracking-categories/](http://developer.xero.com/documentation/api/tracking-categories/)

*This model accepts additional fields of type unknown.*

## Structure

`TrackingCategory`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `trackingCategoryId` | `string \| undefined` | Optional | The Xero identifier for a tracking category e.g. 297c2dc5-cc47-4afd-8ec8-74990b8761e9 |
| `trackingOptionId` | `string \| undefined` | Optional | The Xero identifier for a tracking option e.g. dc54c220-0140-495a-b925-3246adc0075f |
| `name` | `string \| undefined` | Optional | The name of the tracking category e.g. Department, Region (max length = 100)<br><br>**Constraints**: *Maximum Length*: `100` |
| `option` | `string \| undefined` | Optional | The option name of the tracking option e.g. East, West (max length = 100)<br><br>**Constraints**: *Maximum Length*: `100` |
| `status` | [`Status9 \| undefined`](../../doc/models/status-9.md) | Optional | The status of a tracking category |
| `options` | [`TrackingOption[] \| undefined`](../../doc/models/tracking-option.md) | Optional | See Tracking Options |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "TrackingCategoryID": "0000106e-0000-0000-0000-000000000000",
  "TrackingOptionID": "00000826-0000-0000-0000-000000000000",
  "Name": "Name0",
  "Option": "Option0",
  "Status": "ARCHIVED",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

