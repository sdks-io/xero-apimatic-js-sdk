
# Statement Line

the lines details for a statement

*This model accepts additional fields of type unknown.*

## Structure

`StatementLine`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `postedDate` | `string \| undefined` | Optional | The date that the transaction was processed or cleared as seen in internet banking ISO-8601 YYYY-MM-DD |
| `description` | `string \| undefined` | Optional | Transaction description |
| `amount` | `number \| undefined` | Optional | Transaction amount |
| `creditDebitIndicator` | [`CreditDebitIndicator \| undefined`](../../doc/models/credit-debit-indicator.md) | Optional | If the statement balances are credit or debit, the CreditDebitIndicator should be specified from the perspective of the Customer. |
| `transactionId` | `string \| undefined` | Optional | Financial institute's internal transaction identifier. If provided this field is factored into duplicate detection. |
| `payeeName` | `string \| undefined` | Optional | Typically the merchant or payee name |
| `reference` | `string \| undefined` | Optional | Optional field to enhance the Description |
| `chequeNumber` | `string \| undefined` | Optional | The cheque/check number |
| `transactionType` | `string \| undefined` | Optional | Descriptive transaction type |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "postedDate": "2018-06-10",
  "description": "Description for statement line 2",
  "amount": 5.0,
  "transactionId": "transaction-id-2",
  "payeeName": "Payee name for statement line 2",
  "reference": "Reference for statement line 2",
  "chequeNumber": "021",
  "transactionType": "Refund",
  "creditDebitIndicator": "CREDIT",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

