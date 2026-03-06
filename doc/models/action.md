
# Action

Find out more here: [http://developer.xero.com/documentation/api/organisation/](http://developer.xero.com/documentation/api/organisation/)

*This model accepts additional fields of type unknown.*

## Structure

`Action`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `name` | `string \| undefined` | Optional | Name of the actions for this organisation |
| `status` | [`Status16 \| undefined`](../../doc/models/status-16.md) | Optional | Status of the action for this organisation |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "Name": "UseMulticurrency",
  "Status": "ALLOWED",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

