
# Invoice

Find out more here: [http://developer.xero.com/documentation/api/invoices/](http://developer.xero.com/documentation/api/invoices/)

*This model accepts additional fields of type unknown.*

## Structure

`Invoice`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `type` | [`Type3 \| undefined`](../../doc/models/type-3.md) | Optional | See Invoice Types |
| `contact` | [`Contact \| undefined`](../../doc/models/contact.md) | Optional | Find out more here: [http://developer.xero.com/documentation/api/contacts/](http://developer.xero.com/documentation/api/contacts/)<br><br>Find out more here: [http://developer.xero.com/documentation/api/contacts/](http://developer.xero.com/documentation/api/contacts/) |
| `lineItems` | [`LineItem[] \| undefined`](../../doc/models/line-item.md) | Optional | See LineItems |
| `date` | `string \| undefined` | Optional | Date invoice was issued – YYYY-MM-DD. If the Date element is not specified it will default to the current date based on the timezone setting of the organisation |
| `dueDate` | `string \| undefined` | Optional | Date invoice is due – YYYY-MM-DD |
| `lineAmountTypes` | [`LineAmountTypes \| undefined`](../../doc/models/line-amount-types.md) | Optional | Line amounts are exclusive of tax by default if you don’t specify this element. See Line Amount Types |
| `invoiceNumber` | `string \| undefined` | Optional | ACCREC – Unique alpha numeric code identifying invoice (when missing will auto-generate from your Organisation Invoice Settings) (max length = 255)<br><br>**Constraints**: *Maximum Length*: `255` |
| `reference` | `string \| undefined` | Optional | ACCREC only – additional reference number |
| `brandingThemeId` | `string \| undefined` | Optional | See BrandingThemes |
| `url` | `string \| undefined` | Optional | URL link to a source document – shown as “Go to [appName]” in the Xero app |
| `currencyCode` | [`CurrencyCode \| undefined`](../../doc/models/currency-code.md) | Optional | 3 letter alpha code for the currency – see list of currency codes |
| `currencyRate` | `number \| undefined` | Optional | The currency rate for a multicurrency invoice. If no rate is specified, the XE.com day rate is used. (max length = [18].[6]) |
| `status` | [`Status3 \| undefined`](../../doc/models/status-3.md) | Optional | See Invoice Status Codes |
| `sentToContact` | `boolean \| undefined` | Optional | Boolean to set whether the invoice in the Xero app should be marked as “sent”. This can be set only on invoices that have been approved |
| `expectedPaymentDate` | `string \| undefined` | Optional | Shown on sales invoices (Accounts Receivable) when this has been set |
| `plannedPaymentDate` | `string \| undefined` | Optional | Shown on bills (Accounts Payable) when this has been set |
| `cisDeduction` | `number \| undefined` | Optional | CIS deduction for UK contractors |
| `cisRate` | `number \| undefined` | Optional | CIS Deduction rate for the organisation |
| `subTotal` | `number \| undefined` | Optional | Total of invoice excluding taxes |
| `totalTax` | `number \| undefined` | Optional | Total tax on invoice |
| `total` | `number \| undefined` | Optional | Total of Invoice tax inclusive (i.e. SubTotal + TotalTax). This will be ignored if it doesn’t equal the sum of the LineAmounts |
| `totalDiscount` | `number \| undefined` | Optional | Total of discounts applied on the invoice line items |
| `invoiceId` | `string \| undefined` | Optional | Xero generated unique identifier for invoice |
| `repeatingInvoiceId` | `string \| undefined` | Optional | Xero generated unique identifier for repeating invoices |
| `hasAttachments` | `boolean \| undefined` | Optional | boolean to indicate if an invoice has an attachment<br><br>**Default**: `false` |
| `isDiscounted` | `boolean \| undefined` | Optional | boolean to indicate if an invoice has a discount |
| `payments` | [`Payment[] \| undefined`](../../doc/models/payment.md) | Optional | See Payments |
| `prepayments` | [`Prepayment[] \| undefined`](../../doc/models/prepayment.md) | Optional | See Prepayments |
| `overpayments` | [`Overpayment[] \| undefined`](../../doc/models/overpayment.md) | Optional | See Overpayments |
| `amountDue` | `number \| undefined` | Optional | Amount remaining to be paid on invoice |
| `amountPaid` | `number \| undefined` | Optional | Sum of payments received for invoice |
| `fullyPaidOnDate` | `string \| undefined` | Optional | The date the invoice was fully paid. Only returned on fully paid invoices |
| `amountCredited` | `number \| undefined` | Optional | Sum of all credit notes, over-payments and pre-payments applied to invoice |
| `updatedDateUtc` | `string \| undefined` | Optional | Last modified date UTC format |
| `creditNotes` | [`CreditNote[] \| undefined`](../../doc/models/credit-note.md) | Optional | Details of credit notes that have been applied to an invoice |
| `attachments` | [`Attachment[] \| undefined`](../../doc/models/attachment.md) | Optional | Displays array of attachments from the API |
| `hasErrors` | `boolean \| undefined` | Optional | A boolean to indicate if a invoice has an validation errors<br><br>**Default**: `false` |
| `statusAttributeString` | `string \| undefined` | Optional | A string to indicate if a invoice status |
| `validationErrors` | [`ValidationError[] \| undefined`](../../doc/models/validation-error.md) | Optional | Displays array of validation error messages from the API |
| `warnings` | [`ValidationError[] \| undefined`](../../doc/models/validation-error.md) | Optional | Displays array of warning messages from the API |
| `invoiceAddresses` | [`InvoiceAddress[] \| undefined`](../../doc/models/invoice-address.md) | Optional | An array of addresses used to auto calculate sales tax |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "HasAttachments": false,
  "UpdatedDateUTC": "11/14/2019 18:10:38",
  "HasErrors": false,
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
}
```

