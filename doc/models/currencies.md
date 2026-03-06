
# Currencies

*This model accepts additional fields of type unknown.*

## Structure

`Currencies`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `currencies` | [`Currency[] \| undefined`](../../doc/models/currency.md) | Optional | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "Currencies": [
    {
      "Code": "QAR",
      "Description": "Description4",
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

