
# Start Balance

The starting balance of the statement

*This model accepts additional fields of type unknown.*

## Structure

`StartBalance`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `amount` | `number \| undefined` | Optional | decimal(19,4) unsigned Opening/closing balance amount. |
| `creditDebitIndicator` | [`CreditDebitIndicator \| undefined`](../../doc/models/credit-debit-indicator.md) | Optional | If the statement balances are credit or debit, the CreditDebitIndicator should be specified from the perspective of the Customer. |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "amount": 9.0,
  "creditDebitIndicator": "CREDIT",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

