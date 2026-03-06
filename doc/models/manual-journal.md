
# Manual Journal

Find out more here: [http://developer.xero.com/documentation/api/manual-journals/](http://developer.xero.com/documentation/api/manual-journals/)

*This model accepts additional fields of type unknown.*

## Structure

`ManualJournal`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `narration` | `string` | Required | Description of journal being posted |
| `journalLines` | [`ManualJournalLine[] \| undefined`](../../doc/models/manual-journal-line.md) | Optional | See JournalLines |
| `date` | `string \| undefined` | Optional | Date journal was posted – YYYY-MM-DD |
| `lineAmountTypes` | [`LineAmountTypes \| undefined`](../../doc/models/line-amount-types.md) | Optional | Line amounts are exclusive of tax by default if you don’t specify this element. See Line Amount Types |
| `status` | [`Status15 \| undefined`](../../doc/models/status-15.md) | Optional | See Manual Journal Status Codes |
| `url` | `string \| undefined` | Optional | Url link to a source document – shown as “Go to [appName]” in the Xero app |
| `showOnCashBasisReports` | `boolean \| undefined` | Optional | Boolean – default is true if not specified |
| `hasAttachments` | `boolean \| undefined` | Optional | Boolean to indicate if a manual journal has an attachment<br><br>**Default**: `false` |
| `updatedDateUtc` | `string \| undefined` | Optional | Last modified date UTC format |
| `manualJournalId` | `string \| undefined` | Optional | The Xero identifier for a Manual Journal |
| `statusAttributeString` | `string \| undefined` | Optional | A string to indicate if a invoice status |
| `warnings` | [`ValidationError[] \| undefined`](../../doc/models/validation-error.md) | Optional | Displays array of warning messages from the API |
| `validationErrors` | [`ValidationError[] \| undefined`](../../doc/models/validation-error.md) | Optional | Displays array of validation error messages from the API |
| `attachments` | [`Attachment[] \| undefined`](../../doc/models/attachment.md) | Optional | Displays array of attachments from the API |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "Narration": "Narration4",
  "HasAttachments": false,
  "UpdatedDateUTC": "11/14/2019 18:10:38",
  "StatusAttributeString": "ERROR",
  "JournalLines": [
    {
      "LineAmount": 127.64,
      "AccountCode": "AccountCode2",
      "AccountID": "000025e8-0000-0000-0000-000000000000",
      "Description": "Description2",
      "TaxType": "TaxType2",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "Date": "Date4",
  "LineAmountTypes": "NoTax",
  "Status": "ARCHIVED",
  "Url": "Url6",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

