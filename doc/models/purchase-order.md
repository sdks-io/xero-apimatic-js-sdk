
# Purchase Order

Find out more here: [http://developer.xero.com/documentation/api/purchase-orders/](http://developer.xero.com/documentation/api/purchase-orders/)

*This model accepts additional fields of type unknown.*

## Structure

`PurchaseOrder`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `contact` | [`Contact \| undefined`](../../doc/models/contact.md) | Optional | Find out more here: [http://developer.xero.com/documentation/api/contacts/](http://developer.xero.com/documentation/api/contacts/)<br><br>Find out more here: [http://developer.xero.com/documentation/api/contacts/](http://developer.xero.com/documentation/api/contacts/) |
| `lineItems` | [`LineItem[] \| undefined`](../../doc/models/line-item.md) | Optional | See LineItems |
| `date` | `string \| undefined` | Optional | Date purchase order was issued – YYYY-MM-DD. If the Date element is not specified then it will default to the current date based on the timezone setting of the organisation |
| `deliveryDate` | `string \| undefined` | Optional | Date the goods are to be delivered – YYYY-MM-DD |
| `lineAmountTypes` | [`LineAmountTypes \| undefined`](../../doc/models/line-amount-types.md) | Optional | Line amounts are exclusive of tax by default if you don’t specify this element. See Line Amount Types |
| `purchaseOrderNumber` | `string \| undefined` | Optional | Unique alpha numeric code identifying purchase order (when missing will auto-generate from your Organisation Invoice Settings) |
| `reference` | `string \| undefined` | Optional | Additional reference number |
| `brandingThemeId` | `string \| undefined` | Optional | See BrandingThemes |
| `currencyCode` | [`CurrencyCode \| undefined`](../../doc/models/currency-code.md) | Optional | 3 letter alpha code for the currency – see list of currency codes |
| `status` | [`Status17 \| undefined`](../../doc/models/status-17.md) | Optional | See Purchase Order Status Codes |
| `sentToContact` | `boolean \| undefined` | Optional | Boolean to set whether the purchase order should be marked as “sent”. This can be set only on purchase orders that have been approved or billed |
| `deliveryAddress` | `string \| undefined` | Optional | The address the goods are to be delivered to |
| `attentionTo` | `string \| undefined` | Optional | The person that the delivery is going to |
| `telephone` | `string \| undefined` | Optional | The phone number for the person accepting the delivery |
| `deliveryInstructions` | `string \| undefined` | Optional | A free text feild for instructions (500 characters max) |
| `expectedArrivalDate` | `string \| undefined` | Optional | The date the goods are expected to arrive. |
| `purchaseOrderId` | `string \| undefined` | Optional | Xero generated unique identifier for purchase order |
| `currencyRate` | `number \| undefined` | Optional | The currency rate for a multicurrency purchase order. If no rate is specified, the XE.com day rate is used. |
| `subTotal` | `number \| undefined` | Optional | Total of purchase order excluding taxes |
| `totalTax` | `number \| undefined` | Optional | Total tax on purchase order |
| `total` | `number \| undefined` | Optional | Total of Purchase Order tax inclusive (i.e. SubTotal + TotalTax) |
| `totalDiscount` | `number \| undefined` | Optional | Total of discounts applied on the purchase order line items |
| `hasAttachments` | `boolean \| undefined` | Optional | boolean to indicate if a purchase order has an attachment<br><br>**Default**: `false` |
| `updatedDateUtc` | `string \| undefined` | Optional | Last modified date UTC format |
| `statusAttributeString` | `string \| undefined` | Optional | A string to indicate if a invoice status |
| `validationErrors` | [`ValidationError[] \| undefined`](../../doc/models/validation-error.md) | Optional | Displays array of validation error messages from the API |
| `warnings` | [`ValidationError[] \| undefined`](../../doc/models/validation-error.md) | Optional | Displays array of warning messages from the API |
| `attachments` | [`Attachment[] \| undefined`](../../doc/models/attachment.md) | Optional | Displays array of attachments from the API |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "HasAttachments": false,
  "UpdatedDateUTC": "11/14/2019 18:10:38",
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
    }
  ],
  "Date": "Date8",
  "DeliveryDate": "DeliveryDate2",
  "LineAmountTypes": "NoTax",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

