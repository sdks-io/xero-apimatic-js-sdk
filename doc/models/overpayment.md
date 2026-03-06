
# Overpayment

Find out more here: [http://developer.xero.com/documentation/api/overpayments/](http://developer.xero.com/documentation/api/overpayments/)

*This model accepts additional fields of type unknown.*

## Structure

`Overpayment`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `type` | [`Type5 \| undefined`](../../doc/models/type-5.md) | Optional | See Overpayment Types |
| `contact` | [`Contact \| undefined`](../../doc/models/contact.md) | Optional | Find out more here: [http://developer.xero.com/documentation/api/contacts/](http://developer.xero.com/documentation/api/contacts/)<br><br>Find out more here: [http://developer.xero.com/documentation/api/contacts/](http://developer.xero.com/documentation/api/contacts/) |
| `date` | `string \| undefined` | Optional | The date the overpayment is created YYYY-MM-DD |
| `status` | [`Status5 \| undefined`](../../doc/models/status-5.md) | Optional | See Overpayment Status Codes |
| `lineAmountTypes` | [`LineAmountTypes \| undefined`](../../doc/models/line-amount-types.md) | Optional | Line amounts are exclusive of tax by default if you don’t specify this element. See Line Amount Types |
| `lineItems` | [`LineItem[] \| undefined`](../../doc/models/line-item.md) | Optional | See Overpayment Line Items |
| `subTotal` | `number \| undefined` | Optional | The subtotal of the overpayment excluding taxes |
| `totalTax` | `number \| undefined` | Optional | The total tax on the overpayment |
| `total` | `number \| undefined` | Optional | The total of the overpayment (subtotal + total tax) |
| `updatedDateUtc` | `string \| undefined` | Optional | UTC timestamp of last update to the overpayment |
| `currencyCode` | [`CurrencyCode \| undefined`](../../doc/models/currency-code.md) | Optional | 3 letter alpha code for the currency – see list of currency codes |
| `overpaymentId` | `string \| undefined` | Optional | Xero generated unique identifier |
| `currencyRate` | `number \| undefined` | Optional | The currency rate for a multicurrency overpayment. If no rate is specified, the XE.com day rate is used |
| `remainingCredit` | `number \| undefined` | Optional | The remaining credit balance on the overpayment |
| `allocations` | [`Allocation[] \| undefined`](../../doc/models/allocation.md) | Optional | See Allocations |
| `appliedAmount` | `number \| undefined` | Optional | The amount of applied to an invoice |
| `payments` | [`Payment[] \| undefined`](../../doc/models/payment.md) | Optional | See Payments |
| `hasAttachments` | `boolean \| undefined` | Optional | boolean to indicate if a overpayment has an attachment<br><br>**Default**: `false` |
| `reference` | `string \| undefined` | Optional | An optional description for Overpayment |
| `attachments` | [`Attachment[] \| undefined`](../../doc/models/attachment.md) | Optional | See Attachments |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "UpdatedDateUTC": "11/14/2019 18:10:38",
  "AppliedAmount": 2,
  "HasAttachments": false,
  "Reference": "Ref for payment",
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
}
```

