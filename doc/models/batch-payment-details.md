
# Batch Payment Details

Bank details for use on a batch payment stored with each contact

Find out more here: [http://developer.xero.com/documentation/api/Contact/](http://developer.xero.com/documentation/api/Contact/)

*This model accepts additional fields of type unknown.*

## Structure

`BatchPaymentDetails`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `bankAccountNumber` | `string \| undefined` | Optional | Bank account number for use with Batch Payments |
| `bankAccountName` | `string \| undefined` | Optional | Name of bank for use with Batch Payments |
| `details` | `string \| undefined` | Optional | (Non-NZ Only) These details are sent to the org’s bank as a reference for the batch payment transaction. They will also show with the batch payment transaction in the bank reconciliation Find & Match screen. Depending on your individual bank, the detail may also show on the bank statement imported into Xero. Maximum field length = 18 |
| `code` | `string \| undefined` | Optional | (NZ Only) Optional references for the batch payment transaction. It will also show with the batch payment transaction in the bank reconciliation Find & Match screen. Depending on your individual bank, the detail may also show on the bank statement you import into Xero.<br><br>**Constraints**: *Maximum Length*: `12` |
| `reference` | `string \| undefined` | Optional | (NZ Only) Optional references for the batch payment transaction. It will also show with the batch payment transaction in the bank reconciliation Find & Match screen. Depending on your individual bank, the detail may also show on the bank statement you import into Xero.<br><br>**Constraints**: *Maximum Length*: `12` |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "BankAccountNumber": "123-456-1111111",
  "BankAccountName": "ACME Bank",
  "Details": "Hello World",
  "Code": "ABC",
  "Reference": "Foobar",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

