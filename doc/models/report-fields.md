
# Report Fields

*This model accepts additional fields of type unknown.*

## Structure

`ReportFields`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `fieldId` | `string \| undefined` | Optional | - |
| `description` | `string \| undefined` | Optional | - |
| `value` | `string \| undefined` | Optional | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "FieldID": "FieldID4",
  "Description": "Description0",
  "Value": "Value4",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

