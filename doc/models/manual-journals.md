
# Manual Journals

*This model accepts additional fields of type unknown.*

## Structure

`ManualJournals`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `pagination` | [`Pagination \| undefined`](../../doc/models/pagination.md) | Optional | - |
| `warnings` | [`ValidationError[] \| undefined`](../../doc/models/validation-error.md) | Optional | Displays array of warning messages from the API |
| `manualJournals` | [`ManualJournal[] \| undefined`](../../doc/models/manual-journal.md) | Optional | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "pagination": {
    "page": 222,
    "pageSize": 134,
    "pageCount": 168,
    "itemCount": 216,
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "Warnings": [
    {
      "Message": "Message0",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "Message": "Message0",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "Message": "Message0",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "ManualJournals": [
    {
      "Narration": "Narration6",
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
      "Date": "Date6",
      "LineAmountTypes": "NoTax",
      "Status": "POSTED",
      "Url": "Url4",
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

