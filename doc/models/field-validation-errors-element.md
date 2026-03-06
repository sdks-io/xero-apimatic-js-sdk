
# Field Validation Errors Element

Find out more here: [https://developer.xero.com/documentation/api/http-response-codes](https://developer.xero.com/documentation/api/http-response-codes)

*This model accepts additional fields of type unknown.*

## Structure

`FieldValidationErrorsElement`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `fieldName` | `string \| undefined` | Optional | The field name of the erroneous field |
| `valueProvided` | `string \| undefined` | Optional | The provided value |
| `localisedMessage` | `string \| undefined` | Optional | Explanation of the field validation error |
| `type` | `string \| undefined` | Optional | Internal type of the field validation error message |
| `title` | `string \| undefined` | Optional | Title of the field validation error |
| `detail` | `string \| undefined` | Optional | Detail of the field validation error |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "fieldName": "fieldName4",
  "valueProvided": "valueProvided2",
  "localisedMessage": "localisedMessage4",
  "type": "type4",
  "title": "title2",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

