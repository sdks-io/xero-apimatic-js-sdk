
# Book Depreciation Setting

*This model accepts additional fields of type unknown.*

## Structure

`BookDepreciationSetting`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `depreciationMethod` | [`DepreciationMethod \| undefined`](../../doc/models/depreciation-method.md) | Optional | The method of depreciation applied to this asset. See Depreciation Methods |
| `averagingMethod` | [`AveragingMethod \| undefined`](../../doc/models/averaging-method.md) | Optional | The method of averaging applied to this asset. See Averaging Methods |
| `depreciationRate` | `number \| undefined` | Optional | The rate of depreciation (e.g. 0.05) |
| `effectiveLifeYears` | `number \| undefined` | Optional | Effective life of the asset in years (e.g. 5) |
| `depreciationCalculationMethod` | [`DepreciationCalculationMethod \| undefined`](../../doc/models/depreciation-calculation-method.md) | Optional | See Depreciation Calculation Methods |
| `depreciableObjectId` | `string \| undefined` | Optional | Unique Xero identifier for the depreciable object |
| `depreciableObjectType` | `string \| undefined` | Optional | The type of asset object |
| `bookEffectiveDateOfChangeId` | `string \| undefined` | Optional | Unique Xero identifier for the effective date change |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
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
}
```

