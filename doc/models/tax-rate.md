
# Tax Rate

Find out more here: [http://developer.xero.com/documentation/api/tax-rates/](http://developer.xero.com/documentation/api/tax-rates/)

*This model accepts additional fields of type unknown.*

## Structure

`TaxRate`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `name` | `string \| undefined` | Optional | Name of tax rate |
| `taxType` | `string \| undefined` | Optional | The tax type |
| `taxComponents` | [`TaxComponent[] \| undefined`](../../doc/models/tax-component.md) | Optional | See TaxComponents |
| `status` | [`Status19 \| undefined`](../../doc/models/status-19.md) | Optional | See Status Codes |
| `reportTaxType` | [`ReportTaxType \| undefined`](../../doc/models/report-tax-type.md) | Optional | See ReportTaxTypes |
| `canApplyToAssets` | `boolean \| undefined` | Optional | Boolean to describe if tax rate can be used for asset accounts i.e.  true,false |
| `canApplyToEquity` | `boolean \| undefined` | Optional | Boolean to describe if tax rate can be used for equity accounts i.e true,false |
| `canApplyToExpenses` | `boolean \| undefined` | Optional | Boolean to describe if tax rate can be used for expense accounts  i.e. true,false |
| `canApplyToLiabilities` | `boolean \| undefined` | Optional | Boolean to describe if tax rate can be used for liability accounts  i.e. true,false |
| `canApplyToRevenue` | `boolean \| undefined` | Optional | Boolean to describe if tax rate can be used for revenue accounts i.e. true,false |
| `displayTaxRate` | `number \| undefined` | Optional | Tax Rate (decimal to 4dp) e.g 12.5000 |
| `effectiveRate` | `number \| undefined` | Optional | Effective Tax Rate (decimal to 4dp) e.g 12.5000 |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "Name": "Name4",
  "TaxType": "TaxType8",
  "TaxComponents": [
    {
      "Name": "Name2",
      "Rate": 89.26,
      "IsCompound": false,
      "IsNonRecoverable": false,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "Name": "Name2",
      "Rate": 89.26,
      "IsCompound": false,
      "IsNonRecoverable": false,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "Name": "Name2",
      "Rate": 89.26,
      "IsCompound": false,
      "IsNonRecoverable": false,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "Status": "ACTIVE",
  "ReportTaxType": "SROVRLVG",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

