
# Invoice Reminders

*This model accepts additional fields of type unknown.*

## Structure

`InvoiceReminders`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `invoiceReminders` | [`InvoiceReminder[] \| undefined`](../../doc/models/invoice-reminder.md) | Optional | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "InvoiceReminders": [
    {
      "Enabled": false,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "Enabled": false,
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

