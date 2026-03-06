
# Refresh Token

Find out more here: [http://developer.xero.com](http://developer.xero.com)

*This model accepts additional fields of type unknown.*

## Structure

`RefreshToken`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `grantType` | `string \| undefined` | Optional | Xero grant type |
| `refreshToken` | `string \| undefined` | Optional | refresh token provided during authentication flow |
| `clientId` | `string \| undefined` | Optional | client id for Xero app |
| `clientSecret` | `string \| undefined` | Optional | client secret for Xero app 2 |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "grant_type": "grant_type2",
  "refresh_token": "refresh_token6",
  "client_id": "client_id8",
  "client_secret": "client_secret4",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

