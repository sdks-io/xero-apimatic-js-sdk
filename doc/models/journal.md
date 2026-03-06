
# Journal

Find out more here: [http://developer.xero.com/documentation/api/journals/](http://developer.xero.com/documentation/api/journals/)

*This model accepts additional fields of type unknown.*

## Structure

`Journal`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `journalId` | `string \| undefined` | Optional | Xero identifier |
| `journalDate` | `string \| undefined` | Optional | Date the journal was posted |
| `journalNumber` | `number \| undefined` | Optional | Xero generated journal number |
| `createdDateUtc` | `string \| undefined` | Optional | Created date UTC format |
| `reference` | `string \| undefined` | Optional | reference field for additional indetifying information |
| `sourceId` | `string \| undefined` | Optional | The identifier for the source transaction (e.g. InvoiceID) |
| `sourceType` | [`SourceType \| undefined`](../../doc/models/source-type.md) | Optional | The journal source type. The type of transaction that created the journal |
| `journalLines` | [`JournalLine[] \| undefined`](../../doc/models/journal-line.md) | Optional | See JournalLines |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "CreatedDateUTC": "11/14/2019 18:10:38",
  "JournalID": "000011e8-0000-0000-0000-000000000000",
  "JournalDate": "JournalDate4",
  "JournalNumber": 38,
  "Reference": "Reference2",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

