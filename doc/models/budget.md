
# Budget

Find out more here: [http://developer.xero.com/documentation/api/budgets/](http://developer.xero.com/documentation/api/budgets/)

*This model accepts additional fields of type unknown.*

## Structure

`Budget`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `budgetId` | `string \| undefined` | Optional | Xero identifier |
| `type` | [`Type8 \| undefined`](../../doc/models/type-8.md) | Optional | Type of Budget. OVERALL or TRACKING |
| `description` | `string \| undefined` | Optional | The Budget description<br><br>**Constraints**: *Maximum Length*: `255` |
| `updatedDateUtc` | `string \| undefined` | Optional | UTC timestamp of last update to budget |
| `budgetLines` | [`BudgetLine[] \| undefined`](../../doc/models/budget-line.md) | Optional | - |
| `tracking` | [`TrackingCategory[] \| undefined`](../../doc/models/tracking-category.md) | Optional | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "UpdatedDateUTC": "11/14/2019 18:10:38",
  "BudgetID": "0000229a-0000-0000-0000-000000000000",
  "Type": "OVERALL",
  "Description": "Description0",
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
```

