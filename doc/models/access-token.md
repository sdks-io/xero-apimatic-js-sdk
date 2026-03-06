
# Access Token

Find out more here: [http://developer.xero.com](http://developer.xero.com)

*This model accepts additional fields of type unknown.*

## Structure

`AccessToken`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idToken` | `string \| undefined` | Optional | Xero unique identifier |
| `accessToken` | `string \| undefined` | Optional | access token provided during authentication flow |
| `expiresIn` | `bigint \| undefined` | Optional | time in seconds until access token expires. |
| `tokenType` | `string \| undefined` | Optional | type of token i.e. Bearer |
| `refreshToken` | `string \| undefined` | Optional | token used to refresh an expired access token |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "id_token": "id_token2",
  "access_token": "access_token8",
  "expires_in": 164,
  "token_type": "token_type8",
  "refresh_token": "refresh_token0",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

