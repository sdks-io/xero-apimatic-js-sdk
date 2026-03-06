
# Invoice Reminder

Find out more here: [http://developer.xero.com/documentation/api/invoice-reminders/](http://developer.xero.com/documentation/api/invoice-reminders/)

*This model accepts additional fields of type unknown.*

## Structure

`InvoiceReminder`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `enabled` | `boolean \| undefined` | Optional | setting for on or off |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "Enabled": false,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

