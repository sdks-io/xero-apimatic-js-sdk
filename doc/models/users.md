
# Users

*This model accepts additional fields of type unknown.*

## Structure

`Users`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `users` | [`User[] \| undefined`](../../doc/models/user.md) | Optional | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "Users": [
    {
      "UserID": "000011ac-0000-0000-0000-000000000000",
      "EmailAddress": "EmailAddress0",
      "FirstName": "FirstName0",
      "LastName": "LastName0",
      "UpdatedDateUTC": "UpdatedDateUTC0",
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

