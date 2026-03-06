
# Contact

Find out more here: [http://developer.xero.com/documentation/api/contacts/](http://developer.xero.com/documentation/api/contacts/)

*This model accepts additional fields of type unknown.*

## Structure

`Contact`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `contactId` | `string \| undefined` | Optional | Xero identifier |
| `mergedToContactId` | `string \| undefined` | Optional | ID for the destination of a merged contact. Only returned when using paging or when fetching a contact by ContactId or ContactNumber. |
| `contactNumber` | `string \| undefined` | Optional | This can be updated via the API only i.e. This field is read only on the Xero contact screen, used to identify contacts in external systems (max length = 50). If the Contact Number is used, this is displayed as Contact Code in the Contacts UI in Xero.<br><br>**Constraints**: *Maximum Length*: `50` |
| `accountNumber` | `string \| undefined` | Optional | A user defined account number. This can be updated via the API and the Xero UI (max length = 50)<br><br>**Constraints**: *Maximum Length*: `50` |
| `contactStatus` | [`ContactStatus \| undefined`](../../doc/models/contact-status.md) | Optional | Current status of a contact – see contact status types |
| `name` | `string \| undefined` | Optional | Full name of contact/organisation (max length = 255)<br><br>**Constraints**: *Maximum Length*: `255` |
| `firstName` | `string \| undefined` | Optional | First name of contact person (max length = 255)<br><br>**Constraints**: *Maximum Length*: `255` |
| `lastName` | `string \| undefined` | Optional | Last name of contact person (max length = 255)<br><br>**Constraints**: *Maximum Length*: `255` |
| `companyNumber` | `string \| undefined` | Optional | Company registration number (max length = 50)<br><br>**Constraints**: *Maximum Length*: `50` |
| `emailAddress` | `string \| undefined` | Optional | Email address of contact person (umlauts not supported) (max length  = 255)<br><br>**Constraints**: *Maximum Length*: `255` |
| `contactPersons` | [`ContactPerson[] \| undefined`](../../doc/models/contact-person.md) | Optional | See contact persons |
| `bankAccountDetails` | `string \| undefined` | Optional | Bank account number of contact |
| `taxNumber` | `string \| undefined` | Optional | Tax number of contact – this is also known as the ABN (Australia), GST Number (New Zealand), VAT Number (UK) or Tax ID Number (US and global) in the Xero UI depending on which regionalized version of Xero you are using (max length = 50)<br><br>**Constraints**: *Maximum Length*: `50` |
| `taxNumberType` | [`TaxNumberType \| undefined`](../../doc/models/tax-number-type.md) | Optional | Identifier of the regional type of tax number, such as US, UK, or other regional tax identifiers |
| `accountsReceivableTaxType` | `string \| undefined` | Optional | The tax type from TaxRates |
| `accountsPayableTaxType` | `string \| undefined` | Optional | The tax type from TaxRates |
| `addresses` | [`Address[] \| undefined`](../../doc/models/address.md) | Optional | Store certain address types for a contact – see address types |
| `phones` | [`Phone[] \| undefined`](../../doc/models/phone.md) | Optional | Store certain phone types for a contact – see phone types |
| `isSupplier` | `boolean \| undefined` | Optional | true or false – Boolean that describes if a contact that has any AP  invoices entered against them. Cannot be set via PUT or POST – it is automatically set when an accounts payable invoice is generated against this contact. |
| `isCustomer` | `boolean \| undefined` | Optional | true or false – Boolean that describes if a contact has any AR invoices entered against them. Cannot be set via PUT or POST – it is automatically set when an accounts receivable invoice is generated against this contact. |
| `salesDefaultLineAmountType` | [`SalesDefaultLineAmountType \| undefined`](../../doc/models/sales-default-line-amount-type.md) | Optional | The default sales line amount type for a contact. Only available when summaryOnly parameter or paging is used, or when fetch by ContactId or ContactNumber. |
| `purchasesDefaultLineAmountType` | [`PurchasesDefaultLineAmountType \| undefined`](../../doc/models/purchases-default-line-amount-type.md) | Optional | The default purchases line amount type for a contact Only available when summaryOnly parameter or paging is used, or when fetch by ContactId or ContactNumber. |
| `defaultCurrency` | [`CurrencyCode \| undefined`](../../doc/models/currency-code.md) | Optional | 3 letter alpha code for the currency – see list of currency codes |
| `xeroNetworkKey` | `string \| undefined` | Optional | Store XeroNetworkKey for contacts. |
| `salesDefaultAccountCode` | `string \| undefined` | Optional | The default sales account code for contacts |
| `purchasesDefaultAccountCode` | `string \| undefined` | Optional | The default purchases account code for contacts |
| `salesTrackingCategories` | [`SalesTrackingCategory[] \| undefined`](../../doc/models/sales-tracking-category.md) | Optional | The default sales tracking categories for contacts |
| `purchasesTrackingCategories` | [`SalesTrackingCategory[] \| undefined`](../../doc/models/sales-tracking-category.md) | Optional | The default purchases tracking categories for contacts |
| `trackingCategoryName` | `string \| undefined` | Optional | The name of the Tracking Category assigned to the contact under SalesTrackingCategories and PurchasesTrackingCategories |
| `trackingCategoryOption` | `string \| undefined` | Optional | The name of the Tracking Option assigned to the contact under SalesTrackingCategories and PurchasesTrackingCategories |
| `paymentTerms` | [`PaymentTerm \| undefined`](../../doc/models/payment-term.md) | Optional | Find out more here: [http://developer.xero.com/documentation/api/organisation/](http://developer.xero.com/documentation/api/organisation/)<br><br>Find out more here: [http://developer.xero.com/documentation/api/organisation/](http://developer.xero.com/documentation/api/organisation/) |
| `updatedDateUtc` | `string \| undefined` | Optional | UTC timestamp of last update to contact |
| `contactGroups` | [`ContactGroup[] \| undefined`](../../doc/models/contact-group.md) | Optional | Displays which contact groups a contact is included in |
| `website` | `string \| undefined` | Optional | Website address for contact (read only) |
| `brandingTheme` | [`BrandingTheme \| undefined`](../../doc/models/branding-theme.md) | Optional | Find out more here: [http://developer.xero.com/documentation/api/branding-themes/](http://developer.xero.com/documentation/api/branding-themes/)<br><br>Find out more here: [http://developer.xero.com/documentation/api/branding-themes/](http://developer.xero.com/documentation/api/branding-themes/) |
| `batchPayments` | [`BatchPaymentDetails \| undefined`](../../doc/models/batch-payment-details.md) | Optional | Bank details for use on a batch payment stored with each contact<br><br>Find out more here: [http://developer.xero.com/documentation/api/Contact/](http://developer.xero.com/documentation/api/Contact/)<br><br>Find out more here: [http://developer.xero.com/documentation/api/Contact/](http://developer.xero.com/documentation/api/Contact/) |
| `discount` | `number \| undefined` | Optional | The default discount rate for the contact (read only) |
| `balances` | [`Balances \| undefined`](../../doc/models/balances.md) | Optional | The raw AccountsReceivable(sales invoices) and AccountsPayable(bills) outstanding and overdue amounts, not converted to base currency (read only) |
| `attachments` | [`Attachment[] \| undefined`](../../doc/models/attachment.md) | Optional | Displays array of attachments from the API |
| `hasAttachments` | `boolean \| undefined` | Optional | A boolean to indicate if a contact has an attachment<br><br>**Default**: `false` |
| `validationErrors` | [`ValidationError[] \| undefined`](../../doc/models/validation-error.md) | Optional | Displays validation errors returned from the API |
| `hasValidationErrors` | `boolean \| undefined` | Optional | A boolean to indicate if a contact has an validation errors<br><br>**Default**: `false` |
| `statusAttributeString` | `string \| undefined` | Optional | Status of object |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "UpdatedDateUTC": "11/14/2019 18:10:38",
  "HasAttachments": false,
  "HasValidationErrors": false,
  "ContactID": "000004b2-0000-0000-0000-000000000000",
  "MergedToContactID": "00000c6a-0000-0000-0000-000000000000",
  "ContactNumber": "ContactNumber6",
  "AccountNumber": "AccountNumber2",
  "ContactStatus": "ARCHIVED",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

