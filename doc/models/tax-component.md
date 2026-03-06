
# Tax Component

Find out more here: [http://developer.xero.com/documentation/api/tax-rates/](http://developer.xero.com/documentation/api/tax-rates/)

*This model accepts additional fields of type unknown.*

## Structure

`TaxComponent`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `name` | `string \| undefined` | Optional | Name of Tax Component |
| `rate` | `number \| undefined` | Optional | Tax Rate (up to 4dp) |
| `isCompound` | `boolean \| undefined` | Optional | Boolean to describe if Tax rate is compounded. |
| `isNonRecoverable` | `boolean \| undefined` | Optional | Boolean to describe if tax rate is non-recoverable. Non-recoverable rates are only applicable to Canadian organisations |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "Name": "Name6",
  "Rate": 199.48,
  "IsCompound": false,
  "IsNonRecoverable": false,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

