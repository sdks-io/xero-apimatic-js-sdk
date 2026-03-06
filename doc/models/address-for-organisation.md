
# Address for Organisation

Find out more here: [http://developer.xero.com/documentation/api/types](http://developer.xero.com/documentation/api/types)

*This model accepts additional fields of type unknown.*

## Structure

`AddressForOrganisation`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `addressType` | [`AddressType \| undefined`](../../doc/models/address-type.md) | Optional | define the type of address |
| `addressLine1` | `string \| undefined` | Optional | max length = 500<br><br>**Constraints**: *Maximum Length*: `500` |
| `addressLine2` | `string \| undefined` | Optional | max length = 500<br><br>**Constraints**: *Maximum Length*: `500` |
| `addressLine3` | `string \| undefined` | Optional | max length = 500<br><br>**Constraints**: *Maximum Length*: `500` |
| `addressLine4` | `string \| undefined` | Optional | max length = 500<br><br>**Constraints**: *Maximum Length*: `500` |
| `city` | `string \| undefined` | Optional | max length = 255<br><br>**Constraints**: *Maximum Length*: `255` |
| `region` | `string \| undefined` | Optional | max length = 255<br><br>**Constraints**: *Maximum Length*: `255` |
| `postalCode` | `string \| undefined` | Optional | max length = 50<br><br>**Constraints**: *Maximum Length*: `50` |
| `country` | `string \| undefined` | Optional | max length = 50, [A-Z], [a-z] only<br><br>**Constraints**: *Maximum Length*: `50` |
| `attentionTo` | `string \| undefined` | Optional | max length = 255<br><br>**Constraints**: *Maximum Length*: `255` |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "AddressType": "POBOX",
  "AddressLine1": "AddressLine18",
  "AddressLine2": "AddressLine22",
  "AddressLine3": "AddressLine36",
  "AddressLine4": "AddressLine48",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

