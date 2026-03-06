
# Prepayment

Find out more here: [http://developer.xero.com/documentation/api/prepayments/](http://developer.xero.com/documentation/api/prepayments/)

*This model accepts additional fields of type unknown.*

## Structure

`Prepayment`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `type` | [`Type4 \| undefined`](../../doc/models/type-4.md) | Optional | See Prepayment Types |
| `contact` | [`Contact \| undefined`](../../doc/models/contact.md) | Optional | Find out more here: [http://developer.xero.com/documentation/api/contacts/](http://developer.xero.com/documentation/api/contacts/)<br><br>Find out more here: [http://developer.xero.com/documentation/api/contacts/](http://developer.xero.com/documentation/api/contacts/) |
| `date` | `string \| undefined` | Optional | The date the prepayment is created YYYY-MM-DD |
| `status` | [`Status4 \| undefined`](../../doc/models/status-4.md) | Optional | See Prepayment Status Codes |
| `lineAmountTypes` | [`LineAmountTypes \| undefined`](../../doc/models/line-amount-types.md) | Optional | Line amounts are exclusive of tax by default if you don’t specify this element. See Line Amount Types |
| `lineItems` | [`LineItem[] \| undefined`](../../doc/models/line-item.md) | Optional | See Prepayment Line Items |
| `subTotal` | `number \| undefined` | Optional | The subtotal of the prepayment excluding taxes |
| `totalTax` | `number \| undefined` | Optional | The total tax on the prepayment |
| `total` | `number \| undefined` | Optional | The total of the prepayment(subtotal + total tax) |
| `reference` | `string \| undefined` | Optional | Returns Invoice number field. Reference field isn't available. |
| `updatedDateUtc` | `string \| undefined` | Optional | UTC timestamp of last update to the prepayment |
| `currencyCode` | [`CurrencyCode \| undefined`](../../doc/models/currency-code.md) | Optional | 3 letter alpha code for the currency – see list of currency codes |
| `prepaymentId` | `string \| undefined` | Optional | Xero generated unique identifier |
| `currencyRate` | `number \| undefined` | Optional | The currency rate for a multicurrency prepayment. If no rate is specified, the XE.com day rate is used |
| `remainingCredit` | `number \| undefined` | Optional | The remaining credit balance on the prepayment |
| `allocations` | [`Allocation[] \| undefined`](../../doc/models/allocation.md) | Optional | See Allocations |
| `payments` | [`Payment[] \| undefined`](../../doc/models/payment.md) | Optional | See Payments |
| `appliedAmount` | `number \| undefined` | Optional | The amount of applied to an invoice |
| `hasAttachments` | `boolean \| undefined` | Optional | boolean to indicate if a prepayment has an attachment<br><br>**Default**: `false` |
| `attachments` | [`Attachment[] \| undefined`](../../doc/models/attachment.md) | Optional | See Attachments |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "UpdatedDateUTC": "11/14/2019 18:10:38",
  "AppliedAmount": 2,
  "HasAttachments": false,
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
}
```

