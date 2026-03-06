
# Bank Transaction

Find out more here: [http://developer.xero.com/documentation/api/banktransactions/](http://developer.xero.com/documentation/api/banktransactions/)

*This model accepts additional fields of type unknown.*

## Structure

`BankTransaction`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `type` | [`Type`](../../doc/models/type.md) | Required | See Bank Transaction Types |
| `contact` | [`Contact \| undefined`](../../doc/models/contact.md) | Optional | Find out more here: [http://developer.xero.com/documentation/api/contacts/](http://developer.xero.com/documentation/api/contacts/)<br><br>Find out more here: [http://developer.xero.com/documentation/api/contacts/](http://developer.xero.com/documentation/api/contacts/) |
| `lineItems` | [`LineItem[]`](../../doc/models/line-item.md) | Required | See LineItems |
| `bankAccount` | [`Account`](../../doc/models/account.md) | Required | Find out more here: [http://developer.xero.com/documentation/api/accounts/](http://developer.xero.com/documentation/api/accounts/)<br><br>Find out more here: [http://developer.xero.com/documentation/api/accounts/](http://developer.xero.com/documentation/api/accounts/) |
| `isReconciled` | `boolean \| undefined` | Optional | Boolean to show if transaction is reconciled |
| `date` | `string \| undefined` | Optional | Date of transaction – YYYY-MM-DD |
| `reference` | `string \| undefined` | Optional | Reference for the transaction. Only supported for SPEND and RECEIVE transactions. |
| `currencyCode` | [`CurrencyCode \| undefined`](../../doc/models/currency-code.md) | Optional | 3 letter alpha code for the currency – see list of currency codes |
| `currencyRate` | `number \| undefined` | Optional | Exchange rate to base currency when money is spent or received. e.g.0.7500 Only used for bank transactions in non base currency. If this isn’t specified for non base currency accounts then either the user-defined rate (preference) or the XE.com day rate will be used. Setting currency is only supported on overpayments. |
| `url` | `string \| undefined` | Optional | URL link to a source document – shown as “Go to App Name” |
| `status` | [`Status2 \| undefined`](../../doc/models/status-2.md) | Optional | See Bank Transaction Status Codes |
| `lineAmountTypes` | [`LineAmountTypes \| undefined`](../../doc/models/line-amount-types.md) | Optional | Line amounts are exclusive of tax by default if you don’t specify this element. See Line Amount Types |
| `subTotal` | `number \| undefined` | Optional | Total of bank transaction excluding taxes |
| `totalTax` | `number \| undefined` | Optional | Total tax on bank transaction |
| `total` | `number \| undefined` | Optional | Total of bank transaction tax inclusive |
| `bankTransactionId` | `string \| undefined` | Optional | Xero generated unique identifier for bank transaction |
| `prepaymentId` | `string \| undefined` | Optional | Xero generated unique identifier for a Prepayment. This will be returned on BankTransactions with a Type of SPEND-PREPAYMENT or RECEIVE-PREPAYMENT |
| `overpaymentId` | `string \| undefined` | Optional | Xero generated unique identifier for an Overpayment. This will be returned on BankTransactions with a Type of SPEND-OVERPAYMENT or RECEIVE-OVERPAYMENT |
| `updatedDateUtc` | `string \| undefined` | Optional | Last modified date UTC format |
| `hasAttachments` | `boolean \| undefined` | Optional | Boolean to indicate if a bank transaction has an attachment<br><br>**Default**: `false` |
| `statusAttributeString` | `string \| undefined` | Optional | A string to indicate if a invoice status |
| `validationErrors` | [`ValidationError[] \| undefined`](../../doc/models/validation-error.md) | Optional | Displays array of validation error messages from the API |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "Type": "RECEIVE-TRANSFER",
  "LineItems": [
    {
      "LineItemID": "00000000-0000-0000-0000-000000000000",
      "AccountID": "00000000-0000-0000-0000-000000000000",
      "RepeatingInvoiceID": "00000000-0000-0000-0000-000000000000",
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
  "BankAccount": {
    "Code": "4400",
    "Name": "Food Sales",
    "AccountID": "00000000-0000-0000-0000-000000000000",
    "HasAttachments": false,
    "UpdatedDateUTC": "11/14/2019 18:10:38",
    "Type": "OVERHEADS",
    "BankAccountNumber": "BankAccountNumber2",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "BankTransactionID": "00000000-0000-0000-0000-000000000000",
  "PrepaymentID": "00000000-0000-0000-0000-000000000000",
  "OverpaymentID": "00000000-0000-0000-0000-000000000000",
  "UpdatedDateUTC": "11/14/2019 18:10:38",
  "HasAttachments": false,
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
  "IsReconciled": false,
  "Date": "Date2",
  "Reference": "Reference6",
  "CurrencyCode": "CUC",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

