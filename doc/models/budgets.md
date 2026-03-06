
# Budgets

*This model accepts additional fields of type unknown.*

## Structure

`Budgets`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `budgets` | [`Budget[] \| undefined`](../../doc/models/budget.md) | Optional | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "Budgets": [
    {
      "BudgetID": "0000124e-0000-0000-0000-000000000000",
      "Type": "OVERALL",
      "Description": "Description2",
      "UpdatedDateUTC": "UpdatedDateUTC0",
      "BudgetLines": [
        {
          "AccountID": "00001488-0000-0000-0000-000000000000",
          "AccountCode": "AccountCode6",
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
        },
        {
          "AccountID": "00001488-0000-0000-0000-000000000000",
          "AccountCode": "AccountCode6",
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
      ],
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

