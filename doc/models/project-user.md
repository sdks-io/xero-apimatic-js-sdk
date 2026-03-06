
# Project User

Find out more here: [https://developer.xero.com/documentation/projects/users](https://developer.xero.com/documentation/projects/users)

*This model accepts additional fields of type unknown.*

## Structure

`ProjectUser`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `userId` | `string \| undefined` | Optional | Identifier of the user of the project. |
| `name` | `string \| undefined` | Optional | Full name of the user. |
| `email` | `string \| undefined` | Optional | Email address of the user. |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "userId": "254553fa-2be8-4991-bd5e-70a97ea12ef8",
  "name": "Sidney Allen",
  "email": "sidneyallen@xero.com",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

