
# Batch Payment Delete by Url Param

Find out more here: [http://developer.xero.com/documentation/api/accounting/batchpayments](http://developer.xero.com/documentation/api/accounting/batchpayments)

*This model accepts additional fields of type unknown.*

## Structure

`BatchPaymentDeleteByUrlParam`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `status` | `string` | Required | The status of the batch payment.<br><br>**Default**: `'DELETED'` |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "Status": "DELETED",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

