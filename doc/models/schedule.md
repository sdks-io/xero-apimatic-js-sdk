
# Schedule

Find out more here: [http://developer.xero.com/documentation/api/repeating-invoices/](http://developer.xero.com/documentation/api/repeating-invoices/)

*This model accepts additional fields of type unknown.*

## Structure

`Schedule`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `period` | `number \| undefined` | Optional | Integer used with the unit e.g. 1 (every 1 week), 2 (every 2 months) |
| `unit` | [`Unit \| undefined`](../../doc/models/unit.md) | Optional | One of the following - WEEKLY or MONTHLY |
| `dueDate` | `number \| undefined` | Optional | Integer used with due date type e.g 20 (of following month), 31 (of current month) |
| `dueDateType` | [`DueDateType \| undefined`](../../doc/models/due-date-type.md) | Optional | the payment terms |
| `startDate` | `string \| undefined` | Optional | Date the first invoice of the current version of the repeating schedule was generated (changes when repeating invoice is edited) |
| `nextScheduledDate` | `string \| undefined` | Optional | The calendar date of the next invoice in the schedule to be generated |
| `endDate` | `string \| undefined` | Optional | Invoice end date – only returned if the template has an end date set |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "Period": 232,
  "Unit": "WEEKLY",
  "DueDate": 188,
  "DueDateType": "OFCURRENTMONTH",
  "StartDate": "StartDate8",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

