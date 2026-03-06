
# Task Create or Update

Find out more here: [https://developer.xero.com/documentation/projects/projects](https://developer.xero.com/documentation/projects/projects)

*This model accepts additional fields of type unknown.*

## Structure

`TaskCreateOrUpdate`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `name` | `string` | Required | Name of the task. Max length 100 characters. |
| `rate` | [`Amount`](../../doc/models/amount.md) | Required | - |
| `chargeType` | [`ChargeType`](../../doc/models/charge-type.md) | Required | Can be `TIME`, `FIXED` or `NON_CHARGEABLE`, defines how the task will be charged. Use `TIME` when you want to charge per hour and `FIXED` to charge as a fixed amount. If the task will not be charged use `NON_CHARGEABLE`. |
| `estimateMinutes` | `number \| undefined` | Optional | An estimated time to perform the task |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "name": "name4",
  "rate": {
    "currency": "AUD",
    "value": 1.0,
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "chargeType": "FIXED",
  "estimateMinutes": 116,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

