
# Linked Transaction

Find out more here: [http://developer.xero.com/documentation/api/linked-transactions/](http://developer.xero.com/documentation/api/linked-transactions/)

*This model accepts additional fields of type unknown.*

## Structure

`LinkedTransaction`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `sourceTransactionId` | `string \| undefined` | Optional | Filter by the SourceTransactionID. Get all the linked transactions created from a particular ACCPAY invoice |
| `sourceLineItemId` | `string \| undefined` | Optional | The line item identifier from the source transaction. |
| `contactId` | `string \| undefined` | Optional | Filter by the combination of ContactID and Status. Get all the linked transactions that have been assigned to a particular customer and have a particular status e.g. GET /LinkedTransactions?ContactID=4bb34b03-3378-4bb2-a0ed-6345abf3224e&Status=APPROVED. |
| `targetTransactionId` | `string \| undefined` | Optional | Filter by the TargetTransactionID. Get all the linked transactions  allocated to a particular ACCREC invoice |
| `targetLineItemId` | `string \| undefined` | Optional | The line item identifier from the target transaction. It is possible  to link multiple billable expenses to the same TargetLineItemID. |
| `linkedTransactionId` | `string \| undefined` | Optional | The Xero identifier for an Linked Transaction e.g./LinkedTransactions/297c2dc5-cc47-4afd-8ec8-74990b8761e9 |
| `status` | [`Status14 \| undefined`](../../doc/models/status-14.md) | Optional | Filter by the combination of ContactID and Status. Get all the linked transactions that have been assigned to a particular customer and have a particular status e.g. GET /LinkedTransactions?ContactID=4bb34b03-3378-4bb2-a0ed-6345abf3224e&Status=APPROVED. |
| `type` | [`Type9 \| undefined`](../../doc/models/type-9.md) | Optional | This will always be BILLABLEEXPENSE. More types may be added in future. |
| `updatedDateUtc` | `string \| undefined` | Optional | The last modified date in UTC format |
| `sourceTransactionTypeCode` | [`SourceTransactionTypeCode \| undefined`](../../doc/models/source-transaction-type-code.md) | Optional | The Type of the source tranasction. This will be ACCPAY if the linked transaction was created from an invoice and SPEND if it was created from a bank transaction. |
| `validationErrors` | [`ValidationError[] \| undefined`](../../doc/models/validation-error.md) | Optional | Displays array of validation error messages from the API |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "UpdatedDateUTC": "11/14/2019 18:10:38",
  "SourceTransactionID": "000003ea-0000-0000-0000-000000000000",
  "SourceLineItemID": "00000ff4-0000-0000-0000-000000000000",
  "ContactID": "00000c16-0000-0000-0000-000000000000",
  "TargetTransactionID": "000021c0-0000-0000-0000-000000000000",
  "TargetLineItemID": "0000177c-0000-0000-0000-000000000000",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

