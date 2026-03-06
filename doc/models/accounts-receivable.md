
# Accounts Receivable

*This model accepts additional fields of type unknown.*

## Structure

`AccountsReceivable`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `outstanding` | `number \| undefined` | Optional | - |
| `overdue` | `number \| undefined` | Optional | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "Outstanding": 82.0,
  "Overdue": 213.02,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

