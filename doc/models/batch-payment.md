
# Batch Payment

Find out more here: [http://developer.xero.com/documentation/api/BatchPayments/](http://developer.xero.com/documentation/api/BatchPayments/)

*This model accepts additional fields of type unknown.*

## Structure

`BatchPayment`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `account` | [`Account \| undefined`](../../doc/models/account.md) | Optional | Find out more here: [http://developer.xero.com/documentation/api/accounts/](http://developer.xero.com/documentation/api/accounts/)<br><br>Find out more here: [http://developer.xero.com/documentation/api/accounts/](http://developer.xero.com/documentation/api/accounts/) |
| `reference` | `string \| undefined` | Optional | (NZ Only) Optional references for the batch payment transaction. It will also show with the batch payment transaction in the bank reconciliation Find & Match screen. Depending on your individual bank, the detail may also show on the bank statement you import into Xero.<br><br>**Constraints**: *Maximum Length*: `255` |
| `particulars` | `string \| undefined` | Optional | (NZ Only) Optional references for the batch payment transaction. It will also show with the batch payment transaction in the bank reconciliation Find & Match screen. Depending on your individual bank, the detail may also show on the bank statement you import into Xero.<br><br>**Constraints**: *Maximum Length*: `12` |
| `code` | `string \| undefined` | Optional | (NZ Only) Optional references for the batch payment transaction. It will also show with the batch payment transaction in the bank reconciliation Find & Match screen. Depending on your individual bank, the detail may also show on the bank statement you import into Xero.<br><br>**Constraints**: *Maximum Length*: `12` |
| `details` | `string \| undefined` | Optional | (Non-NZ Only) These details are sent to the org’s bank as a reference for the batch payment transaction. They will also show with the batch payment transaction in the bank reconciliation Find & Match screen. Depending on your individual bank, the detail may also show on the bank statement imported into Xero. Maximum field length = 18 |
| `narrative` | `string \| undefined` | Optional | (UK Only) Only shows on the statement line in Xero. Max length =18<br><br>**Constraints**: *Maximum Length*: `18` |
| `batchPaymentId` | `string \| undefined` | Optional | The Xero generated unique identifier for the bank transaction (read-only) |
| `dateString` | `string \| undefined` | Optional | Date the payment is being made (YYYY-MM-DD) e.g. 2009-09-06 |
| `date` | `string \| undefined` | Optional | Date the payment is being made (YYYY-MM-DD) e.g. 2009-09-06 |
| `amount` | `number \| undefined` | Optional | The amount of the payment. Must be less than or equal to the outstanding amount owing on the invoice e.g. 200.00 |
| `payments` | [`Payment[] \| undefined`](../../doc/models/payment.md) | Optional | An array of payments |
| `type` | [`Type7 \| undefined`](../../doc/models/type-7.md) | Optional | PAYBATCH for bill payments or RECBATCH for sales invoice payments (read-only) |
| `status` | [`Status8 \| undefined`](../../doc/models/status-8.md) | Optional | AUTHORISED or DELETED (read-only). New batch payments will have a status of AUTHORISED. It is not possible to delete batch payments via the API. |
| `totalAmount` | `number \| undefined` | Optional | The total of the payments that make up the batch (read-only) |
| `updatedDateUtc` | `string \| undefined` | Optional | UTC timestamp of last update to the payment |
| `isReconciled` | `boolean \| undefined` | Optional | Booelan that tells you if the batch payment has been reconciled (read-only) |
| `validationErrors` | [`ValidationError[] \| undefined`](../../doc/models/validation-error.md) | Optional | Displays array of validation error messages from the API |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "UpdatedDateUTC": "11/14/2019 18:10:38",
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
  "Reference": "Reference0",
  "Particulars": "Particulars6",
  "Code": "Code8",
  "Details": "Details0",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

