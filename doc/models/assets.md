
# Assets

*This model accepts additional fields of type unknown.*

## Structure

`Assets`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `pagination` | [`Pagination \| undefined`](../../doc/models/pagination.md) | Optional | - |
| `items` | [`Asset[] \| undefined`](../../doc/models/asset.md) | Optional | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "pagination": {
    "page": 222,
    "pageSize": 134,
    "pageCount": 168,
    "itemCount": 216,
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "items": [
    {
      "assetId": "00000164-0000-0000-0000-000000000000",
      "assetName": "assetName2",
      "assetTypeId": "00000a5c-0000-0000-0000-000000000000",
      "assetNumber": "assetNumber8",
      "purchaseDate": "2016-03-13T12:52:32.123Z",
      "purchasePrice": 83.36,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "assetId": "00000164-0000-0000-0000-000000000000",
      "assetName": "assetName2",
      "assetTypeId": "00000a5c-0000-0000-0000-000000000000",
      "assetNumber": "assetNumber8",
      "purchaseDate": "2016-03-13T12:52:32.123Z",
      "purchasePrice": 83.36,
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

