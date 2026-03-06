
# Budget Line

Find out more here: [http://developer.xero.com/documentation/api/budgets/](http://developer.xero.com/documentation/api/budgets/)

*This model accepts additional fields of type unknown.*

## Structure

`BudgetLine`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `accountId` | `string \| undefined` | Optional | See Accounts |
| `accountCode` | `string \| undefined` | Optional | See Accounts |
| `budgetBalances` | [`BudgetBalance[] \| undefined`](../../doc/models/budget-balance.md) | Optional | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "AccountCode": "090",
  "AccountID": "00001a24-0000-0000-0000-000000000000",
  "BudgetBalances": [
    {
      "Period": "Period8",
      "Amount": 3.28,
      "UnitAmount": 133.02,
      "Notes": "Notes8",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "Period": "Period8",
      "Amount": 3.28,
      "UnitAmount": 133.02,
      "Notes": "Notes8",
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

