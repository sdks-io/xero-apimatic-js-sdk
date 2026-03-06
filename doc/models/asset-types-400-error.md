
# Asset Types 400 Error

*This model accepts additional fields of type unknown.*

## Structure

`AssetTypes400Error`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `resourceValidationErrors` | `string[]` | Required | - |
| `fieldValidationErrors` | `unknown[]` | Required | - |
| `type` | `string` | Required | - |
| `title` | `string` | Required | - |
| `detail` | `string` | Required | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "resourceValidationErrors": [],
  "fieldValidationErrors": [
    {
      "fieldName": "FixedAssetAccountId",
      "valueProvided": "",
      "localisedMessage": "Fixed Asset Account Id is invalid",
      "type": "http://common.service.xero.com/errors/validation/field",
      "title": "Validation Error",
      "detail": "Fixed Asset Account Id is invalid"
    },
    {
      "fieldName": "DepreciationExpenseAccountId",
      "valueProvided": "",
      "localisedMessage": "Depreciation Expense Account Id is invalid",
      "type": "http://common.service.xero.com/errors/validation/field",
      "title": "Validation Error",
      "detail": "Depreciation Expense Account Id is invalid"
    }
  ],
  "type": "http://common.service.xero.com/errors/validation",
  "title": "The resource update failed validation.",
  "detail": "Validation Errors",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

