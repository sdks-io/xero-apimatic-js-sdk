
# Book Depreciation Detail

*This model accepts additional fields of type unknown.*

## Structure

`BookDepreciationDetail`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `currentCapitalGain` | `number \| undefined` | Optional | When an asset is disposed, this will be the sell price minus the purchase price if a profit was made. |
| `currentGainLoss` | `number \| undefined` | Optional | When an asset is disposed, this will be the lowest one of sell price or purchase price, minus the current book value. |
| `depreciationStartDate` | `string \| undefined` | Optional | YYYY-MM-DD |
| `costLimit` | `number \| undefined` | Optional | The value of the asset you want to depreciate, if this is less than the cost of the asset. |
| `residualValue` | `number \| undefined` | Optional | The value of the asset remaining when you've fully depreciated it. |
| `priorAccumDepreciationAmount` | `number \| undefined` | Optional | All depreciation prior to the current financial year. |
| `currentAccumDepreciationAmount` | `number \| undefined` | Optional | All depreciation occurring in the current financial year. |
| `businessUseCapitalGain` | `number \| undefined` | Optional | (New Zealand Orgs Only) The portion of capital gain realised from the disposal of a fixed asset that is attributable to its business use. |
| `businessUseCurrentGainLoss` | `number \| undefined` | Optional | (New Zealand Orgs Only) Represents the gain or loss from the disposal of the business use portion of a fixed asset. This value records the financial result (profit or loss) related specifically to the asset’s business use. |
| `privateUseCapitalGain` | `number \| undefined` | Optional | (New Zealand Orgs Only) The portion of capital gain realised from the disposal of a fixed asset that is attributable to its private (non-business) use. |
| `privateUseCurrentGainLoss` | `number \| undefined` | Optional | (New Zealand Orgs Only) Represents the gain or loss from the disposal of the private use portion of a fixed asset. This value records the financial result (profit or loss) related specifically to the asset’s private use. |
| `initialDeductionPercentage` | `number \| undefined` | Optional | (New Zealand Orgs Only) The Investment Boost deduction percentage. |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "currentCapitalGain": 5.25,
  "currentGainLoss": 10.5,
  "depreciationStartDate": "07/01/2015 00:00:00",
  "costLimit": 9000.0,
  "residualValue": 10000.0,
  "priorAccumDepreciationAmount": 0.45,
  "currentAccumDepreciationAmount": 5,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

