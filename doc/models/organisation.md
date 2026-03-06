
# Organisation

Find out more here: [http://developer.xero.com/documentation/api/organisation/](http://developer.xero.com/documentation/api/organisation/)

*This model accepts additional fields of type unknown.*

## Structure

`Organisation`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `organisationId` | `string \| undefined` | Optional | Unique Xero identifier |
| `apiKey` | `string \| undefined` | Optional | Display a unique key used for Xero-to-Xero transactions |
| `name` | `string \| undefined` | Optional | Display name of organisation shown in Xero |
| `legalName` | `string \| undefined` | Optional | Organisation name shown on Reports |
| `paysTax` | `boolean \| undefined` | Optional | Boolean to describe if organisation is registered with a local tax authority i.e. true, false |
| `version` | [`Version \| undefined`](../../doc/models/version.md) | Optional | See Version Types |
| `organisationType` | [`OrganisationType \| undefined`](../../doc/models/organisation-type.md) | Optional | Organisation Type |
| `baseCurrency` | [`CurrencyCode \| undefined`](../../doc/models/currency-code.md) | Optional | 3 letter alpha code for the currency – see list of currency codes |
| `countryCode` | [`CountryCode \| undefined`](../../doc/models/country-code.md) | Optional | - |
| `isDemoCompany` | `boolean \| undefined` | Optional | Boolean to describe if organisation is a demo company. |
| `organisationStatus` | `string \| undefined` | Optional | Will be set to ACTIVE if you can connect to organisation via the Xero API |
| `registrationNumber` | `string \| undefined` | Optional | Shows for New Zealand, Australian and UK organisations |
| `employerIdentificationNumber` | `string \| undefined` | Optional | Shown if set. US Only. |
| `taxNumber` | `string \| undefined` | Optional | Shown if set. Displays in the Xero UI as Tax File Number (AU), GST Number (NZ), VAT Number (UK) and Tax ID Number (US & Global). |
| `financialYearEndDay` | `number \| undefined` | Optional | Calendar day e.g. 0-31 |
| `financialYearEndMonth` | `number \| undefined` | Optional | Calendar Month e.g. 1-12 |
| `salesTaxBasis` | [`SalesTaxBasis \| undefined`](../../doc/models/sales-tax-basis.md) | Optional | The accounting basis used for tax returns. See Sales Tax Basis |
| `salesTaxPeriod` | [`SalesTaxPeriod \| undefined`](../../doc/models/sales-tax-period.md) | Optional | The frequency with which tax returns are processed. See Sales Tax Period |
| `defaultSalesTax` | `string \| undefined` | Optional | The default for LineAmountTypes on sales transactions |
| `defaultPurchasesTax` | `string \| undefined` | Optional | The default for LineAmountTypes on purchase transactions |
| `periodLockDate` | `string \| undefined` | Optional | Shown if set. See lock dates |
| `endOfYearLockDate` | `string \| undefined` | Optional | Shown if set. See lock dates |
| `createdDateUtc` | `string \| undefined` | Optional | Timestamp when the organisation was created in Xero |
| `timezone` | [`TimeZone \| undefined`](../../doc/models/time-zone.md) | Optional | Timezone specifications |
| `organisationEntityType` | [`OrganisationEntityType \| undefined`](../../doc/models/organisation-entity-type.md) | Optional | Organisation Entity Type |
| `shortCode` | `string \| undefined` | Optional | A unique identifier for the organisation. Potential uses. |
| `mClass` | [`Class1 \| undefined`](../../doc/models/class-1.md) | Optional | Organisation Classes describe which plan the Xero organisation is on (e.g. DEMO, TRIAL, PREMIUM) |
| `edition` | [`Edition \| undefined`](../../doc/models/edition.md) | Optional | BUSINESS or PARTNER. Partner edition organisations are sold exclusively through accounting partners and have restricted functionality (e.g. no access to invoicing) |
| `lineOfBusiness` | `string \| undefined` | Optional | Description of business type as defined in Organisation settings |
| `addresses` | [`AddressForOrganisation[] \| undefined`](../../doc/models/address-for-organisation.md) | Optional | Address details for organisation – see Addresses |
| `phones` | [`Phone[] \| undefined`](../../doc/models/phone.md) | Optional | Phones details for organisation – see Phones |
| `externalLinks` | [`ExternalLink[] \| undefined`](../../doc/models/external-link.md) | Optional | Organisation profile links for popular services such as Facebook,Twitter, GooglePlus and LinkedIn. You can also add link to your website here. Shown if Organisation settings  is updated in Xero. See ExternalLinks below |
| `paymentTerms` | [`PaymentTerm \| undefined`](../../doc/models/payment-term.md) | Optional | Find out more here: [http://developer.xero.com/documentation/api/organisation/](http://developer.xero.com/documentation/api/organisation/)<br><br>Find out more here: [http://developer.xero.com/documentation/api/organisation/](http://developer.xero.com/documentation/api/organisation/) |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "OrganisationID": "8be9db36-3598-4755-ba5c-c2dbc8c4a7a2",
  "CreatedDateUTC": "11/14/2019 18:10:38",
  "APIKey": "APIKey0",
  "Name": "Name8",
  "LegalName": "LegalName4",
  "PaysTax": false,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

