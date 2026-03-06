
# Amount

*This model accepts additional fields of type unknown.*

## Structure

`Amount`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `currency` | [`CurrencyCode1 \| undefined`](../../doc/models/currency-code-1.md) | Optional | 3 letter alpha code for the ISO-4217 currency code, e.g. USD, AUD. |
| `value` | `number \| undefined` | Optional | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "currency": "AUD",
  "value": 1.0,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

