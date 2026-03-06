
# User

Find out more here: [http://developer.xero.com/documentation/api/users/](http://developer.xero.com/documentation/api/users/)

*This model accepts additional fields of type unknown.*

## Structure

`User`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `userId` | `string \| undefined` | Optional | Xero identifier |
| `emailAddress` | `string \| undefined` | Optional | Email address of user |
| `firstName` | `string \| undefined` | Optional | First name of user |
| `lastName` | `string \| undefined` | Optional | Last name of user |
| `updatedDateUtc` | `string \| undefined` | Optional | Timestamp of last change to user |
| `isSubscriber` | `boolean \| undefined` | Optional | Boolean to indicate if user is the subscriber |
| `organisationRole` | [`OrganisationRole \| undefined`](../../doc/models/organisation-role.md) | Optional | User role that defines permissions in Xero and via API (READONLY, INVOICEONLY, STANDARD, FINANCIALADVISER, etc) |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "UpdatedDateUTC": "11/14/2019 18:10:38",
  "UserID": "00000970-0000-0000-0000-000000000000",
  "EmailAddress": "EmailAddress2",
  "FirstName": "FirstName8",
  "LastName": "LastName2",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

