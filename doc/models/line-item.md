
# Line Item

Find out more here: [https://developer.xero.com/documentation/api/invoices#post](https://developer.xero.com/documentation/api/invoices#post)

*This model accepts additional fields of type unknown.*

## Structure

`LineItem`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `lineItemId` | `string \| undefined` | Optional | LineItem unique ID |
| `description` | `string \| undefined` | Optional | Description needs to be at least 1 char long. A line item with just a description (i.e no unit amount or quantity) can be created by specifying just a <Description> element that contains at least 1 character |
| `quantity` | `number \| undefined` | Optional | LineItem Quantity |
| `unitAmount` | `number \| undefined` | Optional | LineItem Unit Amount |
| `itemCode` | `string \| undefined` | Optional | See Items |
| `accountCode` | `string \| undefined` | Optional | See Accounts |
| `accountId` | `string \| undefined` | Optional | The associated account ID related to this line item |
| `taxType` | `string \| undefined` | Optional | The tax type from TaxRates |
| `taxAmount` | `number \| undefined` | Optional | The tax amount is auto calculated as a percentage of the line amount (see below) based on the tax rate. This value can be overriden if the calculated <TaxAmount> is not correct. |
| `item` | [`LineItemItem \| undefined`](../../doc/models/line-item-item.md) | Optional | - |
| `lineAmount` | `number \| undefined` | Optional | If you wish to omit either the Quantity or UnitAmount you can provide a LineAmount and Xero will calculate the missing amount for you. The line amount reflects the discounted price if either a DiscountRate or DiscountAmount has been used i.e. LineAmount = Quantity * Unit Amount * ((100 - DiscountRate)/100) or LineAmount = (Quantity * UnitAmount) - DiscountAmount |
| `tracking` | [`LineItemTracking[] \| undefined`](../../doc/models/line-item-tracking.md) | Optional | Optional Tracking Category – see Tracking.  Any LineItem can have a  maximum of 2 <TrackingCategory> elements. |
| `discountRate` | `number \| undefined` | Optional | Percentage discount being applied to a line item (only supported on  ACCREC invoices – ACC PAY invoices and credit notes in Xero do not support discounts |
| `discountAmount` | `number \| undefined` | Optional | Discount amount being applied to a line item. Only supported on ACCREC invoices and quotes. ACCPAY invoices and credit notes in Xero do not support discounts. |
| `repeatingInvoiceId` | `string \| undefined` | Optional | The Xero identifier for a Repeating Invoice |
| `taxability` | [`Taxability \| undefined`](../../doc/models/taxability.md) | Optional | The type of taxability |
| `salesTaxCodeId` | `number \| undefined` | Optional | The ID of the sales tax code |
| `taxBreakdown` | [`TaxBreakdownComponent[] \| undefined`](../../doc/models/tax-breakdown-component.md) | Optional | An array of tax components defined for this line item |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "LineItemID": "00000000-0000-0000-0000-000000000000",
  "AccountID": "00000000-0000-0000-0000-000000000000",
  "RepeatingInvoiceID": "00000000-0000-0000-0000-000000000000",
  "Description": "Description0",
  "Quantity": 143.52,
  "UnitAmount": 69.92,
  "ItemCode": "ItemCode6",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

