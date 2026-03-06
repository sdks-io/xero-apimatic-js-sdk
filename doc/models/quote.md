
# Quote

Find out more here: [http://developer.xero.com/documentation/api/Quotes/](http://developer.xero.com/documentation/api/Quotes/)

*This model accepts additional fields of type unknown.*

## Structure

`Quote`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `quoteId` | `string \| undefined` | Optional | QuoteID GUID is automatically generated and is returned after create or GET. |
| `quoteNumber` | `string \| undefined` | Optional | Unique alpha numeric code identifying a quote (Max Length = 255)<br><br>**Constraints**: *Maximum Length*: `255` |
| `reference` | `string \| undefined` | Optional | Additional reference number<br><br>**Constraints**: *Maximum Length*: `4000` |
| `terms` | `string \| undefined` | Optional | Terms of the quote<br><br>**Constraints**: *Maximum Length*: `4000` |
| `contact` | [`Contact \| undefined`](../../doc/models/contact.md) | Optional | Find out more here: [http://developer.xero.com/documentation/api/contacts/](http://developer.xero.com/documentation/api/contacts/)<br><br>Find out more here: [http://developer.xero.com/documentation/api/contacts/](http://developer.xero.com/documentation/api/contacts/) |
| `lineItems` | [`LineItem[] \| undefined`](../../doc/models/line-item.md) | Optional | See LineItems |
| `date` | `string \| undefined` | Optional | Date quote was issued – YYYY-MM-DD. If the Date element is not specified it will default to the current date based on the timezone setting of the organisation |
| `dateString` | `string \| undefined` | Optional | Date the quote was issued (YYYY-MM-DD) |
| `expiryDate` | `string \| undefined` | Optional | Date the quote expires – YYYY-MM-DD. |
| `expiryDateString` | `string \| undefined` | Optional | Date the quote expires – YYYY-MM-DD. |
| `status` | [`QuoteStatusCodes \| undefined`](../../doc/models/quote-status-codes.md) | Optional | The status of the quote. |
| `currencyCode` | [`CurrencyCode \| undefined`](../../doc/models/currency-code.md) | Optional | 3 letter alpha code for the currency – see list of currency codes |
| `currencyRate` | `number \| undefined` | Optional | The currency rate for a multicurrency quote |
| `subTotal` | `number \| undefined` | Optional | Total of quote excluding taxes. |
| `totalTax` | `number \| undefined` | Optional | Total tax on quote |
| `total` | `number \| undefined` | Optional | Total of Quote tax inclusive (i.e. SubTotal + TotalTax). This will be ignored if it doesn’t equal the sum of the LineAmounts |
| `totalDiscount` | `number \| undefined` | Optional | Total of discounts applied on the quote line items |
| `title` | `string \| undefined` | Optional | Title text for the quote<br><br>**Constraints**: *Maximum Length*: `100` |
| `summary` | `string \| undefined` | Optional | Summary text for the quote<br><br>**Constraints**: *Maximum Length*: `3000` |
| `brandingThemeId` | `string \| undefined` | Optional | See BrandingThemes |
| `updatedDateUtc` | `string \| undefined` | Optional | Last modified date UTC format |
| `lineAmountTypes` | [`QuoteLineAmountTypes \| undefined`](../../doc/models/quote-line-amount-types.md) | Optional | Line amounts are exclusive of tax by default if you don’t specify this element. See Line Amount Types |
| `statusAttributeString` | `string \| undefined` | Optional | A string to indicate if a invoice status |
| `validationErrors` | [`ValidationError[] \| undefined`](../../doc/models/validation-error.md) | Optional | Displays array of validation error messages from the API |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "UpdatedDateUTC": "11/14/2019 18:10:38",
  "QuoteID": "00000706-0000-0000-0000-000000000000",
  "QuoteNumber": "QuoteNumber4",
  "Reference": "Reference8",
  "Terms": "Terms2",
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
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

