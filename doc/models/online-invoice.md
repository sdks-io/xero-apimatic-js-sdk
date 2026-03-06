
# Online Invoice

Find out more here: [http://developer.xero.com/documentation/api/invoices/](http://developer.xero.com/documentation/api/invoices/)

*This model accepts additional fields of type unknown.*

## Structure

`OnlineInvoice`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `onlineInvoiceUrl` | `string \| undefined` | Optional | the URL to an online invoice |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "OnlineInvoiceUrl": "OnlineInvoiceUrl0",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

