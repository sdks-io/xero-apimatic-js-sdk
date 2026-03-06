
# Manual Journal Line

Find out more here: [http://developer.xero.com/documentation/api/manual-journals/](http://developer.xero.com/documentation/api/manual-journals/)

*This model accepts additional fields of type unknown.*

## Structure

`ManualJournalLine`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `lineAmount` | `number \| undefined` | Optional | total for line. Debits are positive, credits are negative value |
| `accountCode` | `string \| undefined` | Optional | See Accounts |
| `accountId` | `string \| undefined` | Optional | See Accounts |
| `description` | `string \| undefined` | Optional | Description for journal line |
| `taxType` | `string \| undefined` | Optional | The tax type from TaxRates |
| `tracking` | [`TrackingCategory[] \| undefined`](../../doc/models/tracking-category.md) | Optional | Optional Tracking Category – see Tracking. Any JournalLine can have a maximum of 2 <TrackingCategory> elements. |
| `taxAmount` | `number \| undefined` | Optional | The calculated tax amount based on the TaxType and LineAmount |
| `isBlank` | `boolean \| undefined` | Optional | is the line blank |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "LineAmount": -2569.0,
  "AccountCode": "720",
  "Description": "Coded incorrectly Office Equipment should be Computer Equipment",
  "TaxAmount": 0,
  "IsBlank": false,
  "AccountID": "0000234c-0000-0000-0000-000000000000",
  "TaxType": "TaxType4",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

