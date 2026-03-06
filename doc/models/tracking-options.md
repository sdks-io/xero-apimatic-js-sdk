
# Tracking Options

*This model accepts additional fields of type unknown.*

## Structure

`TrackingOptions`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `options` | [`TrackingOption[] \| undefined`](../../doc/models/tracking-option.md) | Optional | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "Options": [
    {
      "TrackingOptionID": "000009c8-0000-0000-0000-000000000000",
      "Name": "Name2",
      "Status": "ARCHIVED",
      "TrackingCategoryID": "00000ecc-0000-0000-0000-000000000000",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "TrackingOptionID": "000009c8-0000-0000-0000-000000000000",
      "Name": "Name2",
      "Status": "ARCHIVED",
      "TrackingCategoryID": "00000ecc-0000-0000-0000-000000000000",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "TrackingOptionID": "000009c8-0000-0000-0000-000000000000",
      "Name": "Name2",
      "Status": "ARCHIVED",
      "TrackingCategoryID": "00000ecc-0000-0000-0000-000000000000",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

