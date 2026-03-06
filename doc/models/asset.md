
# Asset

*This model accepts additional fields of type unknown.*

## Structure

`Asset`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `assetId` | `string \| undefined` | Optional | The Xero-generated Id for the asset |
| `assetName` | `string` | Required | The name of the asset |
| `assetTypeId` | `string \| undefined` | Optional | The Xero-generated Id for the asset type |
| `assetNumber` | `string \| undefined` | Optional | Must be unique. |
| `purchaseDate` | `string \| undefined` | Optional | The date the asset was purchased YYYY-MM-DD |
| `purchasePrice` | `number \| undefined` | Optional | The purchase price of the asset |
| `disposalDate` | `string \| undefined` | Optional | The date the asset was disposed |
| `disposalPrice` | `number \| undefined` | Optional | The price the asset was disposed at |
| `assetStatus` | [`AssetStatus \| undefined`](../../doc/models/asset-status.md) | Optional | See Asset Status Codes. |
| `warrantyExpiryDate` | `string \| undefined` | Optional | The date the asset’s warranty expires (if needed) YYYY-MM-DD |
| `serialNumber` | `string \| undefined` | Optional | The asset's serial number |
| `bookDepreciationSetting` | [`BookDepreciationSetting \| undefined`](../../doc/models/book-depreciation-setting.md) | Optional | - |
| `bookDepreciationDetail` | [`BookDepreciationDetail \| undefined`](../../doc/models/book-depreciation-detail.md) | Optional | - |
| `canRollback` | `boolean \| undefined` | Optional | Boolean to indicate whether depreciation can be rolled back for this asset individually. This is true if it doesn't have 'legacy' journal entries and if there is no lock period that would prevent this asset from rolling back. |
| `accountingBookValue` | `number \| undefined` | Optional | The accounting value of the asset |
| `isDeleteEnabledForDate` | `boolean \| undefined` | Optional | Boolean to indicate whether delete is enabled |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "assetId": "3b5b3a38-5649-495f-87a1-14a4e5918634",
  "assetName": "Awesome Truck 3",
  "assetTypeId": "3b5b3a38-5649-495f-87a1-14a4e5918634",
  "assetNumber": "FA-0013",
  "purchaseDate": "07/01/2015 00:00:00",
  "purchasePrice": 1000.0,
  "disposalDate": "07/01/2020 00:00:00",
  "disposalPrice": 1.0,
  "assetStatus": "Draft",
  "warrantyExpiryDate": "ca4c6b39-4f4f-43e8-98da-5e1f350a6694",
  "serialNumber": "ca4c6b39-4f4f-43e8-98da-5e1f350a6694",
  "canRollback": true,
  "accountingBookValue": 0,
  "isDeleteEnabledForDate": true,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

