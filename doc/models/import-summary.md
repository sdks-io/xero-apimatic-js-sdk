
# Import Summary

A summary of the import from setup endpoint

Find out more here: [https://developer.xero.com/documentation/api-guides/conversions](https://developer.xero.com/documentation/api-guides/conversions)

*This model accepts additional fields of type unknown.*

## Structure

`ImportSummary`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `accounts` | [`ImportSummaryAccounts \| undefined`](../../doc/models/import-summary-accounts.md) | Optional | A summary of the accounts changes |
| `organisation` | [`ImportSummaryOrganisation \| undefined`](../../doc/models/import-summary-organisation.md) | Optional | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "Accounts": {
    "Total": 246,
    "New": 208,
    "Updated": 200,
    "Deleted": 136,
    "Locked": 106,
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "Organisation": {
    "Present": false,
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

