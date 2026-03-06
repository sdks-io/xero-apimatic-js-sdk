
# Statement

*This model accepts additional fields of type unknown.*

## Structure

`Statement`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `string \| undefined` | Optional | GUID used to identify the Statement. |
| `feedConnectionId` | `string \| undefined` | Optional | The Xero generated feed connection Id that identifies the Xero Bank Account Container into which the statement should be delivered. This is obtained by calling GET FeedConnections. |
| `status` | [`Status110 \| undefined`](../../doc/models/status-110.md) | Optional | Current status of statements |
| `startDate` | `string \| undefined` | Optional | Opening balance date (can be no older than one year from the current date) ISO-8601 YYYY-MM-DD |
| `endDate` | `string \| undefined` | Optional | Closing balance date ISO-8601 YYYY-MM-DD |
| `startBalance` | [`StartBalance \| undefined`](../../doc/models/start-balance.md) | Optional | The starting balance of the statement |
| `endBalance` | [`EndBalance \| undefined`](../../doc/models/end-balance.md) | Optional | The StartBalance plus all the Statement Line Amounts should be equal to the EndBalance Amount. |
| `statementLines` | [`StatementLine[] \| undefined`](../../doc/models/statement-line.md) | Optional | - |
| `errors` | [`Error2[] \| undefined`](../../doc/models/error-2.md) | Optional | - |
| `statementLineCount` | `number \| undefined` | Optional | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "id": "ba4f3127-5e46-427d-80ea-dea2fcd26afe",
  "feedConnectionId": "87cb0dc8-fa32-409c-b622-19f8de8dcc83",
  "status": "PENDING",
  "startDate": "2018-07-27",
  "endDate": "2018-07-27",
  "statementLineCount": 1,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

