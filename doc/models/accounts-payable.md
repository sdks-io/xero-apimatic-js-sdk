
# Accounts Payable

*This model accepts additional fields of type unknown.*

## Structure

`AccountsPayable`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `outstanding` | `number \| undefined` | Optional | - |
| `overdue` | `number \| undefined` | Optional | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "Outstanding": 161.92,
  "Overdue": 36.94,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

