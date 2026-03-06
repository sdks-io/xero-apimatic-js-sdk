
# Journal Line

Find out more here: [https://developer.xero.com/documentation/api/journals#JournalLines](https://developer.xero.com/documentation/api/journals#JournalLines)

*This model accepts additional fields of type unknown.*

## Structure

`JournalLine`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `journalLineId` | `string \| undefined` | Optional | Xero identifier for Journal |
| `accountId` | `string \| undefined` | Optional | See Accounts |
| `accountCode` | `string \| undefined` | Optional | See Accounts |
| `accountType` | [`AccountType \| undefined`](../../doc/models/account-type.md) | Optional | See Account Types |
| `accountName` | `string \| undefined` | Optional | See AccountCodes |
| `description` | `string \| undefined` | Optional | The description from the source transaction line item. Only returned if populated. |
| `netAmount` | `number \| undefined` | Optional | Net amount of journal line. This will be a positive value for a debit and negative for a credit |
| `grossAmount` | `number \| undefined` | Optional | Gross amount of journal line (NetAmount + TaxAmount). |
| `taxAmount` | `number \| undefined` | Optional | Total tax on a journal line |
| `taxType` | `string \| undefined` | Optional | The tax type from taxRates |
| `taxName` | `string \| undefined` | Optional | see TaxRates |
| `trackingCategories` | [`TrackingCategory[] \| undefined`](../../doc/models/tracking-category.md) | Optional | Optional Tracking Category – see Tracking. Any JournalLine can have a maximum of 2 <TrackingCategory> elements. |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "JournalLineID": "7be9db36-3598-4755-ba5c-c2dbc8c4a7a2",
  "AccountID": "ceef66a5-a545-413b-9312-78a53caadbc4",
  "AccountCode": "090",
  "AccountName": "Checking Account",
  "Description": "My business checking account",
  "NetAmount": 4130.98,
  "GrossAmount": 4130.98,
  "TaxAmount": 0,
  "TaxName": "Tax Exempt",
  "AccountType": "TERMLIAB",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

