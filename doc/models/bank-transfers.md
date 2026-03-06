
# Bank Transfers

*This model accepts additional fields of type unknown.*

## Structure

`BankTransfers`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `bankTransfers` | [`BankTransfer[] \| undefined`](../../doc/models/bank-transfer.md) | Optional | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "BankTransfers": [
    {
      "FromBankAccount": {
        "Code": "Code8",
        "Name": "Name8",
        "AccountID": "00001364-0000-0000-0000-000000000000",
        "Type": "INVENTORY",
        "BankAccountNumber": "BankAccountNumber8",
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      "ToBankAccount": {
        "Code": "Code6",
        "Name": "Name4",
        "AccountID": "000014a2-0000-0000-0000-000000000000",
        "Type": "CURRLIAB",
        "BankAccountNumber": "BankAccountNumber6",
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      "Amount": 103.7,
      "Date": "Date6",
      "BankTransferID": "00001594-0000-0000-0000-000000000000",
      "CurrencyRate": 15.4,
      "FromBankTransactionID": "00001682-0000-0000-0000-000000000000",
      "ToBankTransactionID": "000015a6-0000-0000-0000-000000000000",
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

