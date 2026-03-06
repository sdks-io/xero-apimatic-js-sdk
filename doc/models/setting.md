
# Setting

*This model accepts additional fields of type unknown.*

## Structure

`Setting`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `assetNumberPrefix` | `string \| undefined` | Optional | The prefix used for fixed asset numbers (“FA-” by default) |
| `assetNumberSequence` | `string \| undefined` | Optional | The next available sequence number |
| `assetStartDate` | `string \| undefined` | Optional | The date depreciation calculations started on registered fixed assets in Xero |
| `lastDepreciationDate` | `string \| undefined` | Optional | The last depreciation date |
| `defaultGainOnDisposalAccountId` | `string \| undefined` | Optional | Default account that gains are posted to |
| `defaultLossOnDisposalAccountId` | `string \| undefined` | Optional | Default account that losses are posted to |
| `defaultCapitalGainOnDisposalAccountId` | `string \| undefined` | Optional | Default account that capital gains are posted to |
| `optInForTax` | `boolean \| undefined` | Optional | opt in for tax calculation |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "assetNumberPrefix": "FA-",
  "assetNumberSequence": "0022",
  "assetStartDate": "07/31/2015 00:00:00",
  "lastDepreciationDate": "07/01/2015 00:00:00",
  "defaultGainOnDisposalAccountId": "346ddb97-739a-4274-b43b-66aa3218d17c",
  "defaultLossOnDisposalAccountId": "1b798541-24e2-4855-9309-c023a0b576f3",
  "defaultCapitalGainOnDisposalAccountId": "6d6a0bdb-e118-45d8-a023-2ad617ec1cb7",
  "optInForTax": false,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

