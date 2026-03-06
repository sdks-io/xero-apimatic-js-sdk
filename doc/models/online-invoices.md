
# Online Invoices

*This model accepts additional fields of type unknown.*

## Structure

`OnlineInvoices`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `onlineInvoices` | [`OnlineInvoice[] \| undefined`](../../doc/models/online-invoice.md) | Optional | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "OnlineInvoices": [
    {
      "OnlineInvoiceUrl": "OnlineInvoiceUrl0",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "OnlineInvoiceUrl": "OnlineInvoiceUrl0",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "OnlineInvoiceUrl": "OnlineInvoiceUrl0",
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

