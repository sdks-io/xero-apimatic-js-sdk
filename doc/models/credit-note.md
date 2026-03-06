
# Credit Note

Find out more here: [http://developer.xero.com/documentation/api/credit-notes/](http://developer.xero.com/documentation/api/credit-notes/)

*This model accepts additional fields of type unknown.*

## Structure

`CreditNote`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `type` | [`Type6 \| undefined`](../../doc/models/type-6.md) | Optional | See Credit Note Types |
| `contact` | [`Contact \| undefined`](../../doc/models/contact.md) | Optional | Find out more here: [http://developer.xero.com/documentation/api/contacts/](http://developer.xero.com/documentation/api/contacts/)<br><br>Find out more here: [http://developer.xero.com/documentation/api/contacts/](http://developer.xero.com/documentation/api/contacts/) |
| `date` | `string \| undefined` | Optional | The date the credit note is issued YYYY-MM-DD. If the Date element is not specified then it will default to the current date based on the timezone setting of the organisation |
| `dueDate` | `string \| undefined` | Optional | Date invoice is due – YYYY-MM-DD |
| `status` | [`Status6 \| undefined`](../../doc/models/status-6.md) | Optional | See Credit Note Status Codes |
| `lineAmountTypes` | [`LineAmountTypes \| undefined`](../../doc/models/line-amount-types.md) | Optional | Line amounts are exclusive of tax by default if you don’t specify this element. See Line Amount Types |
| `lineItems` | [`LineItem[] \| undefined`](../../doc/models/line-item.md) | Optional | See Invoice Line Items |
| `subTotal` | `number \| undefined` | Optional | The subtotal of the credit note excluding taxes |
| `totalTax` | `number \| undefined` | Optional | The total tax on the credit note |
| `total` | `number \| undefined` | Optional | The total of the Credit Note(subtotal + total tax) |
| `cisDeduction` | `number \| undefined` | Optional | CIS deduction for UK contractors |
| `cisRate` | `number \| undefined` | Optional | CIS Deduction rate for the organisation |
| `updatedDateUtc` | `string \| undefined` | Optional | UTC timestamp of last update to the credit note |
| `currencyCode` | [`CurrencyCode \| undefined`](../../doc/models/currency-code.md) | Optional | 3 letter alpha code for the currency – see list of currency codes |
| `fullyPaidOnDate` | `string \| undefined` | Optional | Date when credit note was fully paid(UTC format) |
| `creditNoteId` | `string \| undefined` | Optional | Xero generated unique identifier |
| `creditNoteNumber` | `string \| undefined` | Optional | ACCRECCREDIT – Unique alpha numeric code identifying credit note (when missing will auto-generate from your Organisation Invoice Settings) |
| `reference` | `string \| undefined` | Optional | ACCRECCREDIT only – additional reference number |
| `sentToContact` | `boolean \| undefined` | Optional | Boolean to set whether the credit note in the Xero app should be marked as “sent”. This can be set only on credit notes that have been approved |
| `currencyRate` | `number \| undefined` | Optional | The currency rate for a multicurrency invoice. If no rate is specified, the XE.com day rate is used |
| `remainingCredit` | `number \| undefined` | Optional | The remaining credit balance on the Credit Note |
| `allocations` | [`Allocation[] \| undefined`](../../doc/models/allocation.md) | Optional | See Allocations |
| `appliedAmount` | `number \| undefined` | Optional | The amount of applied to an invoice |
| `payments` | [`Payment[] \| undefined`](../../doc/models/payment.md) | Optional | See Payments |
| `brandingThemeId` | `string \| undefined` | Optional | See BrandingThemes |
| `statusAttributeString` | `string \| undefined` | Optional | A string to indicate if a invoice status |
| `hasAttachments` | `boolean \| undefined` | Optional | boolean to indicate if a credit note has an attachment<br><br>**Default**: `false` |
| `hasErrors` | `boolean \| undefined` | Optional | A boolean to indicate if a credit note has an validation errors<br><br>**Default**: `false` |
| `validationErrors` | [`ValidationError[] \| undefined`](../../doc/models/validation-error.md) | Optional | Displays array of validation error messages from the API |
| `warnings` | [`ValidationError[] \| undefined`](../../doc/models/validation-error.md) | Optional | Displays array of warning messages from the API |
| `invoiceAddresses` | [`InvoiceAddress[] \| undefined`](../../doc/models/invoice-address.md) | Optional | An array of addresses used to auto calculate sales tax |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "UpdatedDateUTC": "11/14/2019 18:10:38",
  "AppliedAmount": 2,
  "HasAttachments": false,
  "HasErrors": false,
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
}
```

