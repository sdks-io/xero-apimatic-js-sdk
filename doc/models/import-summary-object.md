
# Import Summary Object

Find out more here: [https://developer.xero.com/documentation/api-guides/conversions](https://developer.xero.com/documentation/api-guides/conversions)

*This model accepts additional fields of type unknown.*

## Structure

`ImportSummaryObject`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `importSummary` | [`ImportSummary \| undefined`](../../doc/models/import-summary.md) | Optional | A summary of the import from setup endpoint<br><br>Find out more here: [https://developer.xero.com/documentation/api-guides/conversions](https://developer.xero.com/documentation/api-guides/conversions)<br><br>Find out more here: [https://developer.xero.com/documentation/api-guides/conversions](https://developer.xero.com/documentation/api-guides/conversions) |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "ImportSummary": {
    "Accounts": {
      "Total": 246,
      "New": 208,
      "Updated": 200,
      "Deleted": 136,
      "Locked": 106,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    "Organisation": {
      "Present": false,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

