
# Sales Tracking Category

Find out more here: [http://developer.xero.com/documentation/api/tracking-categories/](http://developer.xero.com/documentation/api/tracking-categories/)

*This model accepts additional fields of type unknown.*

## Structure

`SalesTrackingCategory`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `trackingCategoryName` | `string \| undefined` | Optional | The default sales tracking category name for contacts |
| `trackingOptionName` | `string \| undefined` | Optional | The default purchase tracking category name for contacts |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "TrackingCategoryName": "TrackingCategoryName8",
  "TrackingOptionName": "TrackingOptionName6",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

