
# Contact Person

Find out more here: [http://developer.xero.com/documentation/api/contacts/](http://developer.xero.com/documentation/api/contacts/)

*This model accepts additional fields of type unknown.*

## Structure

`ContactPerson`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `firstName` | `string \| undefined` | Optional | First name of person |
| `lastName` | `string \| undefined` | Optional | Last name of person |
| `emailAddress` | `string \| undefined` | Optional | Email address of person |
| `includeInEmails` | `boolean \| undefined` | Optional | boolean to indicate whether contact should be included on emails with invoices etc. |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "FirstName": "FirstName2",
  "LastName": "LastName2",
  "EmailAddress": "EmailAddress8",
  "IncludeInEmails": false,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

