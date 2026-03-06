
# Batch Payment Delete

Find out more here: [http://developer.xero.com/documentation/api/accounting/batchpayments](http://developer.xero.com/documentation/api/accounting/batchpayments)

*This model accepts additional fields of type unknown.*

## Structure

`BatchPaymentDelete`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `batchPaymentId` | `string` | Required | The Xero generated unique identifier for the bank transaction (read-only) |
| `status` | `string` | Required | The status of the batch payment.<br><br>**Default**: `'DELETED'` |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "BatchPaymentID": "00002376-0000-0000-0000-000000000000",
  "Status": "DELETED",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

