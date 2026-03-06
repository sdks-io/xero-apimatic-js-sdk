
# Resource Validation Errors Element

Find out more here: [https://developer.xero.com/documentation/api/http-response-codes](https://developer.xero.com/documentation/api/http-response-codes)

*This model accepts additional fields of type unknown.*

## Structure

`ResourceValidationErrorsElement`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `resourceName` | `string \| undefined` | Optional | The field name of the erroneous field |
| `localisedMessage` | `string \| undefined` | Optional | Explanation of the resource validation error |
| `type` | `string \| undefined` | Optional | Internal type of the resource error message |
| `title` | `string \| undefined` | Optional | Title of the resource validation error |
| `detail` | `string \| undefined` | Optional | Detail of the resource validation error |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "resourceName": "resourceName2",
  "localisedMessage": "localisedMessage2",
  "type": "type6",
  "title": "title0",
  "detail": "detail0",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

