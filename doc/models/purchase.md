
# Purchase

Find out more here: [http://developer.xero.com/documentation/api/items/](http://developer.xero.com/documentation/api/items/)

*This model accepts additional fields of type unknown.*

## Structure

`Purchase`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `unitPrice` | `number \| undefined` | Optional | Unit Price of the item. By default UnitPrice is rounded to two decimal places. You can use 4 decimal places by adding the unitdp=4 querystring parameter to your request. |
| `accountCode` | `string \| undefined` | Optional | Default account code to be used for purchased/sale. Not applicable to the purchase details of tracked items |
| `cogsAccountCode` | `string \| undefined` | Optional | Cost of goods sold account. Only applicable to the purchase details of tracked items. |
| `taxType` | `string \| undefined` | Optional | The tax type from TaxRates |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "UnitPrice": 119.26,
  "AccountCode": "AccountCode6",
  "COGSAccountCode": "COGSAccountCode4",
  "TaxType": "TaxType6",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

