
# Pagination

*This model accepts additional fields of type unknown.*

## Structure

`Pagination`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `page` | `number \| undefined` | Optional | - |
| `pageSize` | `number \| undefined` | Optional | - |
| `pageCount` | `number \| undefined` | Optional | - |
| `itemCount` | `number \| undefined` | Optional | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "page": 180,
  "pageSize": 244,
  "pageCount": 22,
  "itemCount": 186,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

