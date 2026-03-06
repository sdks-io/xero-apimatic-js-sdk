
# Items

*This model accepts additional fields of type unknown.*

## Structure

`Items`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `items` | [`Item[] \| undefined`](../../doc/models/item.md) | Optional | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "Items": [
    {
      "Code": "Code0",
      "InventoryAssetAccountCode": "InventoryAssetAccountCode4",
      "Name": "Name0",
      "IsSold": false,
      "IsPurchased": false,
      "Description": "Description6",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

