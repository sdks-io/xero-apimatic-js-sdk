
# Repeating Invoice

Find out more here: [http://developer.xero.com/documentation/api/repeating-invoices/](http://developer.xero.com/documentation/api/repeating-invoices/)

*This model accepts additional fields of type unknown.*

## Structure

`RepeatingInvoice`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `type` | [`Type10 \| undefined`](../../doc/models/type-10.md) | Optional | See Invoice Types |
| `contact` | [`Contact \| undefined`](../../doc/models/contact.md) | Optional | Find out more here: [http://developer.xero.com/documentation/api/contacts/](http://developer.xero.com/documentation/api/contacts/)<br><br>Find out more here: [http://developer.xero.com/documentation/api/contacts/](http://developer.xero.com/documentation/api/contacts/) |
| `schedule` | [`Schedule \| undefined`](../../doc/models/schedule.md) | Optional | Find out more here: [http://developer.xero.com/documentation/api/repeating-invoices/](http://developer.xero.com/documentation/api/repeating-invoices/)<br><br>Find out more here: [http://developer.xero.com/documentation/api/repeating-invoices/](http://developer.xero.com/documentation/api/repeating-invoices/) |
| `lineItems` | [`LineItem[] \| undefined`](../../doc/models/line-item.md) | Optional | See LineItems |
| `lineAmountTypes` | [`LineAmountTypes \| undefined`](../../doc/models/line-amount-types.md) | Optional | Line amounts are exclusive of tax by default if you don’t specify this element. See Line Amount Types |
| `reference` | `string \| undefined` | Optional | ACCREC only – additional reference number |
| `brandingThemeId` | `string \| undefined` | Optional | See BrandingThemes |
| `currencyCode` | [`CurrencyCode \| undefined`](../../doc/models/currency-code.md) | Optional | 3 letter alpha code for the currency – see list of currency codes |
| `status` | [`Status18 \| undefined`](../../doc/models/status-18.md) | Optional | One of the following - DRAFT or AUTHORISED – See Invoice Status Codes |
| `subTotal` | `number \| undefined` | Optional | Total of invoice excluding taxes |
| `totalTax` | `number \| undefined` | Optional | Total tax on invoice |
| `total` | `number \| undefined` | Optional | Total of Invoice tax inclusive (i.e. SubTotal + TotalTax) |
| `repeatingInvoiceId` | `string \| undefined` | Optional | Xero generated unique identifier for repeating invoice template |
| `id` | `string \| undefined` | Optional | Xero generated unique identifier for repeating invoice template |
| `hasAttachments` | `boolean \| undefined` | Optional | Boolean to indicate if an invoice has an attachment<br><br>**Default**: `false` |
| `attachments` | [`Attachment[] \| undefined`](../../doc/models/attachment.md) | Optional | Displays array of attachments from the API |
| `approvedForSending` | `boolean \| undefined` | Optional | Boolean to indicate whether the invoice has been approved for sending<br><br>**Default**: `false` |
| `sendCopy` | `boolean \| undefined` | Optional | Boolean to indicate whether a copy is sent to sender's email<br><br>**Default**: `false` |
| `markAsSent` | `boolean \| undefined` | Optional | Boolean to indicate whether the invoice in the Xero app displays as "sent"<br><br>**Default**: `false` |
| `includePdf` | `boolean \| undefined` | Optional | Boolean to indicate whether to include PDF attachment<br><br>**Default**: `false` |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "HasAttachments": false,
  "ApprovedForSending": false,
  "SendCopy": false,
  "MarkAsSent": false,
  "IncludePDF": false,
  "Type": "ACCPAY",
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
  "Schedule": {
    "Period": 232,
    "Unit": "WEEKLY",
    "DueDate": 188,
    "DueDateType": "OFCURRENTMONTH",
    "StartDate": "StartDate8",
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
    }
  ],
  "LineAmountTypes": "Inclusive",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

