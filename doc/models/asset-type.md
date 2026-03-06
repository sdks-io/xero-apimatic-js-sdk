
# Asset Type

*This model accepts additional fields of type unknown.*

## Structure

`AssetType`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `assetTypeId` | `string \| undefined` | Optional | Xero generated unique identifier for asset types |
| `assetTypeName` | `string` | Required | The name of the asset type |
| `fixedAssetAccountId` | `string \| undefined` | Optional | The asset account for fixed assets of this type |
| `depreciationExpenseAccountId` | `string \| undefined` | Optional | The expense account for the depreciation of fixed assets of this type |
| `accumulatedDepreciationAccountId` | `string \| undefined` | Optional | The account for accumulated depreciation of fixed assets of this type |
| `bookDepreciationSetting` | [`BookDepreciationSetting`](../../doc/models/book-depreciation-setting.md) | Required | - |
| `locks` | `number \| undefined` | Optional | All asset types that have accumulated depreciation for any assets that use them are deemed ‘locked’ and cannot be removed. |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "assetTypeId": "5da209c5-5e19-4a43-b925-71b776c49ced",
  "assetTypeName": "Computer Equipment",
  "fixedAssetAccountId": "24e260f1-bfc4-4766-ad7f-8a8ce01de879",
  "depreciationExpenseAccountId": "b23fc79b-d66b-44b0-a240-e138e086fcbc",
  "accumulatedDepreciationAccountId": "ca4c6b39-4f4f-43e8-98da-5e1f350a6694",
  "bookDepreciationSetting": {
    "depreciationMethod": "StraightLine",
    "averagingMethod": "ActualDays",
    "depreciationRate": 0.05,
    "effectiveLifeYears": 5,
    "depreciationCalculationMethod": "None",
    "depreciableObjectId": "68f17094-af97-4f1b-b36b-013b45b6ad3c",
    "depreciableObjectType": "Asset",
    "bookEffectiveDateOfChangeId": "68f17094-af97-4f1b-b36b-013b45b6ad3c",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "locks": 33,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

