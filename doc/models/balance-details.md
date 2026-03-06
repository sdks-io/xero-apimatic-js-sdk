
# Balance Details

An array to specify multiple currency balances of an account

*This model accepts additional fields of type unknown.*

## Structure

`BalanceDetails`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `balance` | `number \| undefined` | Optional | The opening balances of the account. Debits are positive, credits are negative values |
| `currencyCode` | `string \| undefined` | Optional | The currency of the balance (Not required for base currency) |
| `currencyRate` | `number \| undefined` | Optional | (Optional) Exchange rate to base currency when money is spent or received. If not specified, XE rate for the day is applied |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "Balance": 162.9,
  "CurrencyCode": "CurrencyCode2",
  "CurrencyRate": 208.22,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

