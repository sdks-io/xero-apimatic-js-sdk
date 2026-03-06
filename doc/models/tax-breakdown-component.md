
# Tax Breakdown Component

*This model accepts additional fields of type unknown.*

## Structure

`TaxBreakdownComponent`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `taxComponentId` | `string \| undefined` | Optional | The unique ID number of this component |
| `type` | [`Type2 \| undefined`](../../doc/models/type-2.md) | Optional | The type of the jurisdiction |
| `name` | `string \| undefined` | Optional | The name of the jurisdiction |
| `taxPercentage` | `number \| undefined` | Optional | The percentage of the tax |
| `taxAmount` | `number \| undefined` | Optional | The amount of the tax |
| `taxableAmount` | `number \| undefined` | Optional | The amount that is taxable |
| `nonTaxableAmount` | `number \| undefined` | Optional | The amount that is not taxable |
| `exemptAmount` | `number \| undefined` | Optional | The amount that is exempt |
| `stateAssignedNo` | `string \| undefined` | Optional | The state assigned number of the jurisdiction |
| `jurisdictionRegion` | `string \| undefined` | Optional | Name identifying the region within the country |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "TaxComponentId": "0000125a-0000-0000-0000-000000000000",
  "Type": "SYSGST/USSPECIAL",
  "Name": "Name4",
  "TaxPercentage": 9.06,
  "TaxAmount": 110.86,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

