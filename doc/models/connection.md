
# Connection

Find out more here: [http://developer.xero.com](http://developer.xero.com)

*This model accepts additional fields of type unknown.*

## Structure

`Connection`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `string \| undefined` | Optional | Xero identifier |
| `tenantId` | `string \| undefined` | Optional | Xero identifier of organisation |
| `authEventId` | `string \| undefined` | Optional | Identifier shared across connections authorised at the same time |
| `tenantType` | `string \| undefined` | Optional | Xero tenant type (i.e. ORGANISATION, PRACTICE) |
| `tenantName` | `string \| undefined` | Optional | Xero tenant name |
| `createdDateUtc` | `string \| undefined` | Optional | The date when the user connected this tenant to your app |
| `updatedDateUtc` | `string \| undefined` | Optional | The date when the user most recently connected this tenant to your app. May differ to the created date if the user has disconnected and subsequently reconnected this tenant to your app. |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "id": "000008bc-0000-0000-0000-000000000000",
  "tenantId": "000018ee-0000-0000-0000-000000000000",
  "authEventId": "00000d1a-0000-0000-0000-000000000000",
  "tenantType": "tenantType6",
  "tenantName": "tenantName8",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

