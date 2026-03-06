
# Balances

The raw AccountsReceivable(sales invoices) and AccountsPayable(bills) outstanding and overdue amounts, not converted to base currency (read only)

*This model accepts additional fields of type unknown.*

## Structure

`Balances`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `accountsReceivable` | [`AccountsReceivable \| undefined`](../../doc/models/accounts-receivable.md) | Optional | - |
| `accountsPayable` | [`AccountsPayable \| undefined`](../../doc/models/accounts-payable.md) | Optional | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "AccountsReceivable": {
    "Outstanding": 82.0,
    "Overdue": 213.02,
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "AccountsPayable": {
    "Outstanding": 161.92,
    "Overdue": 36.94,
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

