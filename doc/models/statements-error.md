
# Statements Error

Find out more here: [https://developer.xero.com/documentation/bank-feeds-api/statements](https://developer.xero.com/documentation/bank-feeds-api/statements)

*This model accepts additional fields of type unknown.*

## Structure

`StatementsError`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `pagination` | [`Pagination \| undefined`](../../doc/models/pagination.md) | Optional | - |
| `items` | [`Statement[] \| undefined`](../../doc/models/statement.md) | Optional | - |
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
      "id": "00000422-0000-0000-0000-000000000000",
      "feedConnectionId": "00000f42-0000-0000-0000-000000000000",
      "status": "REJECTED",
      "startDate": "2016-03-13T12:52:32.123Z",
      "endDate": "2016-03-13T12:52:32.123Z",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": "00000422-0000-0000-0000-000000000000",
      "feedConnectionId": "00000f42-0000-0000-0000-000000000000",
      "status": "REJECTED",
      "startDate": "2016-03-13T12:52:32.123Z",
      "endDate": "2016-03-13T12:52:32.123Z",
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

