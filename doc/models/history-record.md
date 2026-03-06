
# History Record

Find out more here: [https://developer.xero.com/documentation/api/history-and-notes](https://developer.xero.com/documentation/api/history-and-notes)

*This model accepts additional fields of type unknown.*

## Structure

`HistoryRecord`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `details` | `string \| undefined` | Optional | details |
| `changes` | `string \| undefined` | Optional | Name of branding theme |
| `user` | `string \| undefined` | Optional | has a value of 0 |
| `dateUtc` | `string \| undefined` | Optional | UTC timestamp of creation date of branding theme |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "DateUTC": "11/14/2019 18:10:38",
  "Details": "Details2",
  "Changes": "Changes8",
  "User": "User0",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

