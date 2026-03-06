
# Invoice Address

*This model accepts additional fields of type unknown.*

## Structure

`InvoiceAddress`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `invoiceAddressType` | [`InvoiceAddressType \| undefined`](../../doc/models/invoice-address-type.md) | Optional | Indicates whether the address is defined as origin (FROM) or destination (TO) |
| `addressLine1` | `string \| undefined` | Optional | First line of a physical address |
| `addressLine2` | `string \| undefined` | Optional | Second line of a physical address |
| `addressLine3` | `string \| undefined` | Optional | Third line of a physical address |
| `addressLine4` | `string \| undefined` | Optional | Fourth line of a physical address |
| `city` | `string \| undefined` | Optional | City of a physical address |
| `region` | `string \| undefined` | Optional | Region or state of a physical address |
| `postalCode` | `string \| undefined` | Optional | Postal code of a physical address |
| `country` | `string \| undefined` | Optional | Country of a physical address |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "InvoiceAddressType": "FROM",
  "AddressLine1": "AddressLine16",
  "AddressLine2": "AddressLine20",
  "AddressLine3": "AddressLine38",
  "AddressLine4": "AddressLine46",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

