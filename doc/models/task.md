
# Task

Find out more here: [https://developer.xero.com/documentation/projects/projects](https://developer.xero.com/documentation/projects/projects)

*This model accepts additional fields of type unknown.*

## Structure

`Task`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `taskId` | `string \| undefined` | Optional | Identifier of the task. |
| `name` | `string \| undefined` | Optional | Name of the task. |
| `rate` | [`Amount \| undefined`](../../doc/models/amount.md) | Optional | - |
| `chargeType` | [`ChargeType \| undefined`](../../doc/models/charge-type.md) | Optional | Can be `TIME`, `FIXED` or `NON_CHARGEABLE`, defines how the task will be charged. Use `TIME` when you want to charge per hour and `FIXED` to charge as a fixed amount. If the task will not be charged use `NON_CHARGEABLE`. |
| `estimateMinutes` | `number \| undefined` | Optional | An estimated time to perform the task |
| `projectId` | `string \| undefined` | Optional | Identifier of the project task belongs to. |
| `totalMinutes` | `number \| undefined` | Optional | Total minutes which have been logged against the task. Logged by assigning a time entry to a task |
| `totalAmount` | [`Amount \| undefined`](../../doc/models/amount.md) | Optional | - |
| `minutesInvoiced` | `number \| undefined` | Optional | Minutes on this task which have been invoiced. |
| `minutesToBeInvoiced` | `number \| undefined` | Optional | Minutes on this task which have not been invoiced. |
| `fixedMinutes` | `number \| undefined` | Optional | Minutes logged against this task if its charge type is `FIXED`. |
| `nonChargeableMinutes` | `number \| undefined` | Optional | Minutes logged against this task if its charge type is `NON_CHARGEABLE`. |
| `amountToBeInvoiced` | [`Amount \| undefined`](../../doc/models/amount.md) | Optional | - |
| `amountInvoiced` | [`Amount \| undefined`](../../doc/models/amount.md) | Optional | - |
| `status` | [`Status22 \| undefined`](../../doc/models/status-22.md) | Optional | Status of the task. When a task of ChargeType is `FIXED` and the rate amount is invoiced the status will be set to `INVOICED` and can't be modified. A task with ChargeType of `TIME` or `NON_CHARGEABLE` cannot have a status of `INVOICED`. A `LOCKED` state indicates that the task is currently changing state (for example being invoiced) and can't be modified. |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "taskId": "000020d0-0000-0000-0000-000000000000",
  "name": "name4",
  "rate": {
    "currency": "ARS",
    "value": 34.42,
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "chargeType": "TIME",
  "estimateMinutes": 178,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

