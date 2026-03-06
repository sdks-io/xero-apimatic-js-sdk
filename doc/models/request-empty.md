
# Request Empty

Find out more here: [http://developer.xero.com/documentation/api/invoice/](http://developer.xero.com/documentation/api/invoice/)

*This model accepts additional fields of type unknown.*

## Structure

`RequestEmpty`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `status` | `string \| undefined` | Optional | Need at least one field to create an empty JSON payload |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "Status": "Status4",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

