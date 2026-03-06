
# Batch Payments

*This model accepts additional fields of type unknown.*

## Structure

`BatchPayments`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `batchPayments` | [`BatchPayment[] \| undefined`](../../doc/models/batch-payment.md) | Optional | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "BatchPayments": [
    {
      "Account": {
        "Code": "Code8",
        "Name": "Name8",
        "AccountID": "00002304-0000-0000-0000-000000000000",
        "Type": "CURRLIAB",
        "BankAccountNumber": "BankAccountNumber8",
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      "Reference": "Reference6",
      "Particulars": "Particulars2",
      "Code": "Code2",
      "Details": "Details6",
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

