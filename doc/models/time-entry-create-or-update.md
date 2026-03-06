
# Time Entry Create or Update

Find out more here: [https://developer.xero.com/documentation/projects/time](https://developer.xero.com/documentation/projects/time)

*This model accepts additional fields of type unknown.*

## Structure

`TimeEntryCreateOrUpdate`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `userId` | `string` | Required | The xero user identifier of the person logging the time. |
| `taskId` | `string` | Required | Identifier of the task that time entry is logged against. |
| `dateUtc` | `string` | Required | Date time entry is logged on. UTC Date Time in ISO-8601 format. |
| `duration` | `number` | Required | Number of minutes to be logged. Duration is between 1 and 59940 inclusively. |
| `description` | `string \| undefined` | Optional | An optional description of the time entry, will be set to null if not provided during update. |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "userId": "00001a06-0000-0000-0000-000000000000",
  "taskId": "000025ce-0000-0000-0000-000000000000",
  "dateUtc": "2016-03-13T12:52:32.123Z",
  "duration": 170,
  "description": "description2",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

