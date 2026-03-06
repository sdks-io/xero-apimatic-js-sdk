
# Payment

Find out more here: [http://developer.xero.com/documentation/api/payments/](http://developer.xero.com/documentation/api/payments/)

*This model accepts additional fields of type unknown.*

## Structure

`Payment`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `invoice` | [`Invoice \| undefined`](../../doc/models/invoice.md) | Optional | Find out more here: [http://developer.xero.com/documentation/api/invoices/](http://developer.xero.com/documentation/api/invoices/)<br><br>Find out more here: [http://developer.xero.com/documentation/api/invoices/](http://developer.xero.com/documentation/api/invoices/) |
| `creditNote` | [`CreditNote \| undefined`](../../doc/models/credit-note.md) | Optional | Find out more here: [http://developer.xero.com/documentation/api/credit-notes/](http://developer.xero.com/documentation/api/credit-notes/)<br><br>Find out more here: [http://developer.xero.com/documentation/api/credit-notes/](http://developer.xero.com/documentation/api/credit-notes/) |
| `prepayment` | [`Prepayment \| undefined`](../../doc/models/prepayment.md) | Optional | Find out more here: [http://developer.xero.com/documentation/api/prepayments/](http://developer.xero.com/documentation/api/prepayments/)<br><br>Find out more here: [http://developer.xero.com/documentation/api/prepayments/](http://developer.xero.com/documentation/api/prepayments/) |
| `overpayment` | [`Overpayment \| undefined`](../../doc/models/overpayment.md) | Optional | Find out more here: [http://developer.xero.com/documentation/api/overpayments/](http://developer.xero.com/documentation/api/overpayments/)<br><br>Find out more here: [http://developer.xero.com/documentation/api/overpayments/](http://developer.xero.com/documentation/api/overpayments/) |
| `invoiceNumber` | `string \| undefined` | Optional | Number of invoice or credit note you are applying payment to e.g.INV-4003 |
| `creditNoteNumber` | `string \| undefined` | Optional | Number of invoice or credit note you are applying payment to e.g. INV-4003 |
| `batchPayment` | [`BatchPayment \| undefined`](../../doc/models/batch-payment.md) | Optional | Find out more here: [http://developer.xero.com/documentation/api/BatchPayments/](http://developer.xero.com/documentation/api/BatchPayments/)<br><br>Find out more here: [http://developer.xero.com/documentation/api/BatchPayments/](http://developer.xero.com/documentation/api/BatchPayments/) |
| `account` | [`Account \| undefined`](../../doc/models/account.md) | Optional | Find out more here: [http://developer.xero.com/documentation/api/accounts/](http://developer.xero.com/documentation/api/accounts/)<br><br>Find out more here: [http://developer.xero.com/documentation/api/accounts/](http://developer.xero.com/documentation/api/accounts/) |
| `code` | `string \| undefined` | Optional | Code of account you are using to make the payment e.g. 001 (note- not all accounts have a code value) |
| `date` | `string \| undefined` | Optional | Date the payment is being made (YYYY-MM-DD) e.g. 2009-09-06 |
| `currencyRate` | `number \| undefined` | Optional | Exchange rate when payment is received. Only used for non base currency invoices and credit notes e.g. 0.7500 |
| `amount` | `number \| undefined` | Optional | The amount of the payment. Must be less than or equal to the outstanding amount owing on the invoice e.g. 200.00 |
| `bankAmount` | `number \| undefined` | Optional | The amount of the payment in the currency of the bank account. |
| `reference` | `string \| undefined` | Optional | An optional description for the payment e.g. Direct Debit |
| `isReconciled` | `boolean \| undefined` | Optional | An optional parameter for the payment. A boolean indicating whether you would like the payment to be created as reconciled when using PUT, or whether a payment has been reconciled when using GET |
| `status` | [`Status7 \| undefined`](../../doc/models/status-7.md) | Optional | The status of the payment. |
| `paymentType` | [`PaymentType \| undefined`](../../doc/models/payment-type.md) | Optional | See Payment Types. |
| `updatedDateUtc` | `string \| undefined` | Optional | UTC timestamp of last update to the payment |
| `paymentId` | `string \| undefined` | Optional | The Xero identifier for an Payment e.g. 297c2dc5-cc47-4afd-8ec8-74990b8761e9 |
| `batchPaymentId` | `string \| undefined` | Optional | Present if the payment was created as part of a batch. |
| `bankAccountNumber` | `string \| undefined` | Optional | The suppliers bank account number the payment is being made to |
| `particulars` | `string \| undefined` | Optional | The suppliers bank account number the payment is being made to |
| `details` | `string \| undefined` | Optional | The information to appear on the supplier's bank account |
| `hasAccount` | `boolean \| undefined` | Optional | A boolean to indicate if a contact has an validation errors<br><br>**Default**: `false` |
| `hasValidationErrors` | `boolean \| undefined` | Optional | A boolean to indicate if a contact has an validation errors<br><br>**Default**: `false` |
| `statusAttributeString` | `string \| undefined` | Optional | A string to indicate if a invoice status |
| `validationErrors` | [`ValidationError[] \| undefined`](../../doc/models/validation-error.md) | Optional | Displays array of validation error messages from the API |
| `warnings` | [`ValidationError[] \| undefined`](../../doc/models/validation-error.md) | Optional | Displays array of warning messages from the API |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "UpdatedDateUTC": "11/14/2019 18:10:38",
  "PaymentID": "00000000-0000-0000-0000-000000000000",
  "BatchPaymentID": "00000000-0000-0000-0000-000000000000",
  "HasAccount": false,
  "HasValidationErrors": false,
  "Invoice": {
    "Type": "AROVERPAYMENT",
    "Contact": {
      "ContactID": "000004b2-0000-0000-0000-000000000000",
      "MergedToContactID": "00000c6a-0000-0000-0000-000000000000",
      "ContactNumber": "ContactNumber6",
      "AccountNumber": "AccountNumber2",
      "ContactStatus": "ARCHIVED",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    "LineItems": [
      {
        "LineItemID": "0000087e-0000-0000-0000-000000000000",
        "Description": "Description0",
        "Quantity": 154.72,
        "UnitAmount": 81.12,
        "ItemCode": "ItemCode6",
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      {
        "LineItemID": "0000087e-0000-0000-0000-000000000000",
        "Description": "Description0",
        "Quantity": 154.72,
        "UnitAmount": 81.12,
        "ItemCode": "ItemCode6",
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      }
    ],
    "Date": "Date8",
    "DueDate": "DueDate0",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "CreditNote": {
    "Type": "ACCPAYCREDIT",
    "Contact": {
      "ContactID": "000004b2-0000-0000-0000-000000000000",
      "MergedToContactID": "00000c6a-0000-0000-0000-000000000000",
      "ContactNumber": "ContactNumber6",
      "AccountNumber": "AccountNumber2",
      "ContactStatus": "ARCHIVED",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    "Date": "Date4",
    "DueDate": "DueDate6",
    "Status": "DRAFT",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "Prepayment": {
    "Type": "RECEIVE-PREPAYMENT",
    "Contact": {
      "ContactID": "000004b2-0000-0000-0000-000000000000",
      "MergedToContactID": "00000c6a-0000-0000-0000-000000000000",
      "ContactNumber": "ContactNumber6",
      "AccountNumber": "AccountNumber2",
      "ContactStatus": "ARCHIVED",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    "Date": "Date2",
    "Status": "PAID",
    "LineAmountTypes": "NoTax",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "Overpayment": {
    "Type": "AROVERPAYMENT",
    "Contact": {
      "ContactID": "000004b2-0000-0000-0000-000000000000",
      "MergedToContactID": "00000c6a-0000-0000-0000-000000000000",
      "ContactNumber": "ContactNumber6",
      "AccountNumber": "AccountNumber2",
      "ContactStatus": "ARCHIVED",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    "Date": "Date6",
    "Status": "AUTHORISED",
    "LineAmountTypes": "Exclusive",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "InvoiceNumber": "InvoiceNumber0",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

