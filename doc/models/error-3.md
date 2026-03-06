
# Error 3

Find out more here: [https://developer.xero.com/documentation/projects/projects-response-codes](https://developer.xero.com/documentation/projects/projects-response-codes)

*This model accepts additional fields of type unknown.*

## Structure

`Error3`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `message` | `string \| undefined` | Optional | Exception message |
| `modelState` | `unknown \| undefined` | Optional | Array of Elements of validation Errors |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "message": "message4",
  "modelState": {
    "key1": "val1",
    "key2": "val2"
  },
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

