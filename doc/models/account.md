
# Account

Find out more here: [http://developer.xero.com/documentation/api/accounts/](http://developer.xero.com/documentation/api/accounts/)

*This model accepts additional fields of type unknown.*

## Structure

`Account`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `code` | `string \| undefined` | Optional | Customer defined alpha numeric account code e.g 200 or SALES (max length = 10) |
| `name` | `string \| undefined` | Optional | Name of account (max length = 150)<br><br>**Constraints**: *Maximum Length*: `150` |
| `accountId` | `string \| undefined` | Optional | The Xero identifier for an account – specified as a string following  the endpoint name   e.g. /297c2dc5-cc47-4afd-8ec8-74990b8761e9 |
| `type` | [`AccountType \| undefined`](../../doc/models/account-type.md) | Optional | See Account Types |
| `bankAccountNumber` | `string \| undefined` | Optional | For bank accounts only (Account Type BANK) |
| `status` | [`Status \| undefined`](../../doc/models/status.md) | Optional | Accounts with a status of ACTIVE can be updated to ARCHIVED. See Account Status Codes |
| `description` | `string \| undefined` | Optional | Description of the Account. Valid for all types of accounts except bank accounts (max length = 4000) |
| `bankAccountType` | [`BankAccountType \| undefined`](../../doc/models/bank-account-type.md) | Optional | For bank accounts only. See Bank Account types |
| `currencyCode` | [`CurrencyCode \| undefined`](../../doc/models/currency-code.md) | Optional | 3 letter alpha code for the currency – see list of currency codes |
| `taxType` | `string \| undefined` | Optional | The tax type from taxRates |
| `enablePaymentsToAccount` | `boolean \| undefined` | Optional | Boolean – describes whether account can have payments applied to it |
| `showInExpenseClaims` | `boolean \| undefined` | Optional | Boolean – describes whether account code is available for use with expense claims |
| `mClass` | [`Class \| undefined`](../../doc/models/class.md) | Optional | See Account Class Types |
| `systemAccount` | [`SystemAccount \| undefined`](../../doc/models/system-account.md) | Optional | If this is a system account then this element is returned. See System Account types. Note that non-system accounts may have this element set as either “” or null. |
| `reportingCode` | `string \| undefined` | Optional | Shown if set |
| `reportingCodeName` | `string \| undefined` | Optional | Shown if set |
| `hasAttachments` | `boolean \| undefined` | Optional | boolean to indicate if an account has an attachment (read only)<br><br>**Default**: `false` |
| `updatedDateUtc` | `string \| undefined` | Optional | Last modified date UTC format |
| `addToWatchlist` | `boolean \| undefined` | Optional | Boolean – describes whether the account is shown in the watchlist widget on the dashboard |
| `validationErrors` | [`ValidationError[] \| undefined`](../../doc/models/validation-error.md) | Optional | Displays array of validation error messages from the API |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "Code": "4400",
  "Name": "Food Sales",
  "AccountID": "00000000-0000-0000-0000-000000000000",
  "HasAttachments": false,
  "UpdatedDateUTC": "11/14/2019 18:10:38",
  "Type": "CURRLIAB",
  "BankAccountNumber": "BankAccountNumber8",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

