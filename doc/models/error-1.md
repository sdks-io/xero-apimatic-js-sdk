
# Error 1

Find out more here: [https://developer.xero.com/documentation/api/http-response-codes](https://developer.xero.com/documentation/api/http-response-codes)

*This model accepts additional fields of type unknown.*

## Structure

`Error1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `resourceValidationErrors` | [`ResourceValidationErrorsElement[] \| undefined`](../../doc/models/resource-validation-errors-element.md) | Optional | Array of elements of resource validation errors |
| `fieldValidationErrors` | [`FieldValidationErrorsElement[] \| undefined`](../../doc/models/field-validation-errors-element.md) | Optional | Array of elements of field validation errors |
| `type` | `string \| undefined` | Optional | The internal type of error, not accessible externally |
| `title` | `string \| undefined` | Optional | Title of the error |
| `detail` | `string \| undefined` | Optional | Detail of the error |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "resourceValidationErrors": [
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
  ],
  "fieldValidationErrors": [
    {
      "fieldName": "fieldName8",
      "valueProvided": "valueProvided6",
      "localisedMessage": "localisedMessage8",
      "type": "type0",
      "title": "title6",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "type": "type8",
  "title": "title4",
  "detail": "detail4",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

