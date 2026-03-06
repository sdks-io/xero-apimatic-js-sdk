
# History Records

*This model accepts additional fields of type unknown.*

## Structure

`HistoryRecords`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `historyRecords` | [`HistoryRecord[] \| undefined`](../../doc/models/history-record.md) | Optional | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "HistoryRecords": [
    {
      "Details": "Details4",
      "Changes": "Changes6",
      "User": "User2",
      "DateUTC": "DateUTC8",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "Details": "Details4",
      "Changes": "Changes6",
      "User": "User2",
      "DateUTC": "DateUTC8",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "Details": "Details4",
      "Changes": "Changes6",
      "User": "User2",
      "DateUTC": "DateUTC8",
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

