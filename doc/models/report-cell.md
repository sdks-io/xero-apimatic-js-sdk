
# Report Cell

*This model accepts additional fields of type unknown.*

## Structure

`ReportCell`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `value` | `string \| undefined` | Optional | - |
| `attributes` | [`ReportAttribute[] \| undefined`](../../doc/models/report-attribute.md) | Optional | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "Value": "Value6",
  "Attributes": [
    {
      "Id": "Id4",
      "Value": "Value6",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "Id": "Id4",
      "Value": "Value6",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "Id": "Id4",
      "Value": "Value6",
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

