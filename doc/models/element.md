
# Element

Find out more here: [https://developer.xero.com/documentation/api/http-response-codes](https://developer.xero.com/documentation/api/http-response-codes)

*This model accepts additional fields of type unknown.*

## Structure

`Element`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `validationErrors` | [`ValidationError[] \| undefined`](../../doc/models/validation-error.md) | Optional | Array of Validation Error message |
| `batchPaymentId` | `string \| undefined` | Optional | Unique ID for batch payment object with validation error |
| `bankTransactionId` | `string \| undefined` | Optional | - |
| `creditNoteId` | `string \| undefined` | Optional | - |
| `contactId` | `string \| undefined` | Optional | - |
| `invoiceId` | `string \| undefined` | Optional | - |
| `itemId` | `string \| undefined` | Optional | - |
| `purchaseOrderId` | `string \| undefined` | Optional | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "ValidationErrors": [
    {
      "Message": "Message8",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "BatchPaymentID": "00001a84-0000-0000-0000-000000000000",
  "BankTransactionID": "00002154-0000-0000-0000-000000000000",
  "CreditNoteID": "00000b06-0000-0000-0000-000000000000",
  "ContactID": "000022d6-0000-0000-0000-000000000000",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

