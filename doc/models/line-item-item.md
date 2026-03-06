
# Line Item Item

*This model accepts additional fields of type unknown.*

## Structure

`LineItemItem`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `code` | `string \| undefined` | Optional | User defined item code (max length = 30)<br><br>**Constraints**: *Maximum Length*: `30` |
| `name` | `string \| undefined` | Optional | The name of the item (max length = 50)<br><br>**Constraints**: *Maximum Length*: `50` |
| `itemId` | `string \| undefined` | Optional | The Xero identifier for an Item |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "Code": "Code6",
  "Name": "Name6",
  "ItemID": "00002128-0000-0000-0000-000000000000",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

