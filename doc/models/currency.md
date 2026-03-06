
# Currency

Find out more here: [http://developer.xero.com/documentation/api/currencies/](http://developer.xero.com/documentation/api/currencies/)

*This model accepts additional fields of type unknown.*

## Structure

`Currency`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `code` | [`CurrencyCode \| undefined`](../../doc/models/currency-code.md) | Optional | 3 letter alpha code for the currency – see list of currency codes |
| `description` | `string \| undefined` | Optional | Name of Currency |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "Code": "THB",
  "Description": "Description2",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

