
# Budget Balance

*This model accepts additional fields of type unknown.*

## Structure

`BudgetBalance`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `period` | `string \| undefined` | Optional | Period the amount applies to (e.g. “2019-08”) |
| `amount` | `number \| undefined` | Optional | LineItem Quantity |
| `unitAmount` | `number \| undefined` | Optional | Budgeted amount |
| `notes` | `string \| undefined` | Optional | Any footnotes associated with this balance<br><br>**Constraints**: *Maximum Length*: `255` |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "Period": "Period8",
  "Amount": 14.58,
  "UnitAmount": 144.32,
  "Notes": "Notes8",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

