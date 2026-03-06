
# End Balance

The StartBalance plus all the Statement Line Amounts should be equal to the EndBalance Amount.

*This model accepts additional fields of type unknown.*

## Structure

`EndBalance`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `amount` | `number \| undefined` | Optional | - |
| `creditDebitIndicator` | [`CreditDebitIndicator \| undefined`](../../doc/models/credit-debit-indicator.md) | Optional | If the statement balances are credit or debit, the CreditDebitIndicator should be specified from the perspective of the Customer. |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "amount": 10.134,
  "creditDebitIndicator": "CREDIT",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

