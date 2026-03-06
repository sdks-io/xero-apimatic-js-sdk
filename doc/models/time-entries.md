
# Time Entries

Find out more here: [https://developer.xero.com/documentation/projects/time](https://developer.xero.com/documentation/projects/time)

*This model accepts additional fields of type unknown.*

## Structure

`TimeEntries`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `pagination` | [`Pagination \| undefined`](../../doc/models/pagination.md) | Optional | - |
| `items` | [`TimeEntry[] \| undefined`](../../doc/models/time-entry.md) | Optional | - |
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
  "items": [
    {
      "timeEntryId": "000021f8-0000-0000-0000-000000000000",
      "userId": "0000009e-0000-0000-0000-000000000000",
      "projectId": "000003dc-0000-0000-0000-000000000000",
      "taskId": "00000c66-0000-0000-0000-000000000000",
      "dateUtc": "2016-03-13T12:52:32.123Z",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "timeEntryId": "000021f8-0000-0000-0000-000000000000",
      "userId": "0000009e-0000-0000-0000-000000000000",
      "projectId": "000003dc-0000-0000-0000-000000000000",
      "taskId": "00000c66-0000-0000-0000-000000000000",
      "dateUtc": "2016-03-13T12:52:32.123Z",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "timeEntryId": "000021f8-0000-0000-0000-000000000000",
      "userId": "0000009e-0000-0000-0000-000000000000",
      "projectId": "000003dc-0000-0000-0000-000000000000",
      "taskId": "00000c66-0000-0000-0000-000000000000",
      "dateUtc": "2016-03-13T12:52:32.123Z",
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

