
# Conversion Balances

Balance supplied for each account that has a value as at the conversion date.

*This model accepts additional fields of type unknown.*

## Structure

`ConversionBalances`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `accountCode` | `string \| undefined` | Optional | The account code for a account |
| `balance` | `number \| undefined` | Optional | The opening balances of the account. Debits are positive, credits are negative values |
| `balanceDetails` | [`BalanceDetails[] \| undefined`](../../doc/models/balance-details.md) | Optional | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "AccountCode": "AccountCode6",
  "Balance": 44.3,
  "BalanceDetails": [
    {
      "Balance": 162.9,
      "CurrencyCode": "CurrencyCode2",
      "CurrencyRate": 208.22,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "Balance": 162.9,
      "CurrencyCode": "CurrencyCode2",
      "CurrencyRate": 208.22,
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

