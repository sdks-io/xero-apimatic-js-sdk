
# Journals

*This model accepts additional fields of type unknown.*

## Structure

`Journals`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `warnings` | [`ValidationError[] \| undefined`](../../doc/models/validation-error.md) | Optional | Displays array of warning messages from the API |
| `journals` | [`Journal[] \| undefined`](../../doc/models/journal.md) | Optional | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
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
  "Journals": [
    {
      "JournalID": "00002578-0000-0000-0000-000000000000",
      "JournalDate": "JournalDate6",
      "JournalNumber": 166,
      "CreatedDateUTC": "CreatedDateUTC6",
      "Reference": "Reference0",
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

