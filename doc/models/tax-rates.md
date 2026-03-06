
# Tax Rates

*This model accepts additional fields of type unknown.*

## Structure

`TaxRates`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `taxRates` | [`TaxRate[] \| undefined`](../../doc/models/tax-rate.md) | Optional | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "TaxRates": [
    {
      "Name": "Name0",
      "TaxType": "TaxType4",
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
      "ReportTaxType": "SALESOUTPUT",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

