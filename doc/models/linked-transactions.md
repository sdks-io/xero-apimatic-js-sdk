
# Linked Transactions

*This model accepts additional fields of type unknown.*

## Structure

`LinkedTransactions`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `linkedTransactions` | [`LinkedTransaction[] \| undefined`](../../doc/models/linked-transaction.md) | Optional | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "LinkedTransactions": [
    {
      "SourceTransactionID": "00001c84-0000-0000-0000-000000000000",
      "SourceLineItemID": "0000017e-0000-0000-0000-000000000000",
      "ContactID": "00001a8c-0000-0000-0000-000000000000",
      "TargetTransactionID": "0000134a-0000-0000-0000-000000000000",
      "TargetLineItemID": "00000906-0000-0000-0000-000000000000",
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

