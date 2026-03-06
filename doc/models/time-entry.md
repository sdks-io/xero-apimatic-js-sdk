
# Time Entry

Find out more here: [https://developer.xero.com/documentation/projects/time](https://developer.xero.com/documentation/projects/time)

*This model accepts additional fields of type unknown.*

## Structure

`TimeEntry`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `timeEntryId` | `string \| undefined` | Optional | Identifier of the time entry. |
| `userId` | `string \| undefined` | Optional | The xero user identifier of the person who logged time. |
| `projectId` | `string \| undefined` | Optional | Identifier of the project, that the task (which the time entry is logged against) belongs to. |
| `taskId` | `string \| undefined` | Optional | Identifier of the task that time entry is logged against. |
| `dateUtc` | `string \| undefined` | Optional | The date time that time entry is logged on. UTC Date Time in ISO-8601 format. |
| `dateEnteredUtc` | `string \| undefined` | Optional | The date time that time entry is created. UTC Date Time in ISO-8601 format. By default it is set to server time. |
| `duration` | `number \| undefined` | Optional | The duration of logged minutes. |
| `description` | `string \| undefined` | Optional | A description of the time entry. |
| `status` | [`Status111 \| undefined`](../../doc/models/status-111.md) | Optional | Status of the time entry. By default a time entry is created with status of `ACTIVE`. A `LOCKED` state indicates that the time entry is currently changing state (for example being invoiced). Updates are not allowed when in this state. It will have a status of INVOICED once it is invoiced. |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "timeEntryId": "00001d14-0000-0000-0000-000000000000",
  "userId": "00000582-0000-0000-0000-000000000000",
  "projectId": "000008c0-0000-0000-0000-000000000000",
  "taskId": "0000114a-0000-0000-0000-000000000000",
  "dateUtc": "2016-03-13T12:52:32.123Z",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

