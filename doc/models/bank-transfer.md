
# Bank Transfer

Find out more here: [http://developer.xero.com/documentation/api/bank-transfers/](http://developer.xero.com/documentation/api/bank-transfers/)

*This model accepts additional fields of type unknown.*

## Structure

`BankTransfer`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `fromBankAccount` | [`Account`](../../doc/models/account.md) | Required | Find out more here: [http://developer.xero.com/documentation/api/accounts/](http://developer.xero.com/documentation/api/accounts/)<br><br>Find out more here: [http://developer.xero.com/documentation/api/accounts/](http://developer.xero.com/documentation/api/accounts/) |
| `toBankAccount` | [`Account`](../../doc/models/account.md) | Required | Find out more here: [http://developer.xero.com/documentation/api/accounts/](http://developer.xero.com/documentation/api/accounts/)<br><br>Find out more here: [http://developer.xero.com/documentation/api/accounts/](http://developer.xero.com/documentation/api/accounts/) |
| `amount` | `number` | Required | amount of the transaction |
| `date` | `string \| undefined` | Optional | The date of the Transfer YYYY-MM-DD |
| `bankTransferId` | `string \| undefined` | Optional | The identifier of the Bank Transfer |
| `currencyRate` | `number \| undefined` | Optional | The currency rate |
| `fromBankTransactionId` | `string \| undefined` | Optional | The Bank Transaction ID for the source account |
| `toBankTransactionId` | `string \| undefined` | Optional | The Bank Transaction ID for the destination account |
| `fromIsReconciled` | `boolean \| undefined` | Optional | The Bank Transaction boolean to show if it is reconciled for the source account<br><br>**Default**: `false` |
| `toIsReconciled` | `boolean \| undefined` | Optional | The Bank Transaction boolean to show if it is reconciled for the destination account<br><br>**Default**: `false` |
| `reference` | `string \| undefined` | Optional | Reference for the transactions. |
| `hasAttachments` | `boolean \| undefined` | Optional | Boolean to indicate if a Bank Transfer has an attachment<br><br>**Default**: `false` |
| `createdDateUtc` | `string \| undefined` | Optional | UTC timestamp of creation date of bank transfer |
| `validationErrors` | [`ValidationError[] \| undefined`](../../doc/models/validation-error.md) | Optional | Displays array of validation error messages from the API |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "FromBankAccount": {
    "Code": "4400",
    "Name": "Food Sales",
    "AccountID": "00000000-0000-0000-0000-000000000000",
    "HasAttachments": false,
    "UpdatedDateUTC": "11/14/2019 18:10:38",
    "Type": "INVENTORY",
    "BankAccountNumber": "BankAccountNumber8",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "ToBankAccount": {
    "Code": "4400",
    "Name": "Food Sales",
    "AccountID": "00000000-0000-0000-0000-000000000000",
    "HasAttachments": false,
    "UpdatedDateUTC": "11/14/2019 18:10:38",
    "Type": "CURRLIAB",
    "BankAccountNumber": "BankAccountNumber6",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "Amount": 54.22,
  "FromIsReconciled": false,
  "ToIsReconciled": false,
  "HasAttachments": false,
  "CreatedDateUTC": "11/14/2019 18:10:38",
  "Date": "Date8",
  "BankTransferID": "00001308-0000-0000-0000-000000000000",
  "CurrencyRate": 221.92,
  "FromBankTransactionID": "0000190e-0000-0000-0000-000000000000",
  "ToBankTransactionID": "00001832-0000-0000-0000-000000000000",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

