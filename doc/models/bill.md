
# Bill

Find out more here: [http://developer.xero.com/documentation/api/organisation/](http://developer.xero.com/documentation/api/organisation/)

*This model accepts additional fields of type unknown.*

## Structure

`Bill`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `day` | `number \| undefined` | Optional | Day of Month (0-31) |
| `type` | [`PaymentTermType \| undefined`](../../doc/models/payment-term-type.md) | Optional | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "Day": 184,
  "Type": "DAYSAFTERBILLDATE",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

