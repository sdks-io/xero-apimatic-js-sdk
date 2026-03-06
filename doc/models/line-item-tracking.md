
# Line Item Tracking

Find out more here: [https://developer.xero.com/documentation/api/invoices#post](https://developer.xero.com/documentation/api/invoices#post)

*This model accepts additional fields of type unknown.*

## Structure

`LineItemTracking`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `trackingCategoryId` | `string \| undefined` | Optional | The Xero identifier for a tracking category |
| `trackingOptionId` | `string \| undefined` | Optional | The Xero identifier for a tracking category option |
| `name` | `string \| undefined` | Optional | The name of the tracking category<br><br>**Constraints**: *Maximum Length*: `100` |
| `option` | `string \| undefined` | Optional | See Tracking Options |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "TrackingCategoryID": "00000000-0000-0000-0000-000000000000",
  "TrackingOptionID": "00000000-0000-0000-0000-000000000000",
  "Name": "Region",
  "Option": "North",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

