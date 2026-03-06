
# Custom Error

Find out more here: [https://developer.xero.com/documentation/api/http-response-codes](https://developer.xero.com/documentation/api/http-response-codes)

*This model accepts additional fields of type unknown.*

## Structure

`CustomError`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `errorNumber` | `number \| undefined` | Optional | Exception number |
| `type` | `string \| undefined` | Optional | Exception type |
| `message` | `string \| undefined` | Optional | Exception message |
| `elements` | [`Element[] \| undefined`](../../doc/models/element.md) | Optional | Array of Elements of validation Errors |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "ErrorNumber": 202,
  "Type": "Type4",
  "Message": "Message0",
  "Elements": [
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
      "BatchPaymentID": "00001e62-0000-0000-0000-000000000000",
      "BankTransactionID": "00001d76-0000-0000-0000-000000000000",
      "CreditNoteID": "00000ee4-0000-0000-0000-000000000000",
      "ContactID": "00001ef8-0000-0000-0000-000000000000",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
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
      "BatchPaymentID": "00001e62-0000-0000-0000-000000000000",
      "BankTransactionID": "00001d76-0000-0000-0000-000000000000",
      "CreditNoteID": "00000ee4-0000-0000-0000-000000000000",
      "ContactID": "00001ef8-0000-0000-0000-000000000000",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

