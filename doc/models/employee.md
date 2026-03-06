
# Employee

Find out more here: [http://developer.xero.com/documentation/api/employees/](http://developer.xero.com/documentation/api/employees/)

*This model accepts additional fields of type unknown.*

## Structure

`Employee`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `employeeId` | `string \| undefined` | Optional | The Xero identifier for an employee e.g. 297c2dc5-cc47-4afd-8ec8-74990b8761e9 |
| `status` | [`Status11 \| undefined`](../../doc/models/status-11.md) | Optional | Current status of an employee – see contact status types |
| `firstName` | `string \| undefined` | Optional | First name of an employee (max length = 255)<br><br>**Constraints**: *Maximum Length*: `255` |
| `lastName` | `string \| undefined` | Optional | Last name of an employee (max length = 255)<br><br>**Constraints**: *Maximum Length*: `255` |
| `externalLink` | [`ExternalLink \| undefined`](../../doc/models/external-link.md) | Optional | Find out more here: [http://developer.xero.com/documentation/api/organisation/](http://developer.xero.com/documentation/api/organisation/)<br><br>Find out more here: [http://developer.xero.com/documentation/api/organisation/](http://developer.xero.com/documentation/api/organisation/) |
| `updatedDateUtc` | `string \| undefined` | Optional | - |
| `statusAttributeString` | `string \| undefined` | Optional | A string to indicate if a invoice status |
| `validationErrors` | [`ValidationError[] \| undefined`](../../doc/models/validation-error.md) | Optional | Displays array of validation error messages from the API |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "UpdatedDateUTC": "11/14/2019 18:10:38",
  "StatusAttributeString": "ERROR",
  "EmployeeID": "00001372-0000-0000-0000-000000000000",
  "Status": "ACTIVE",
  "FirstName": "FirstName8",
  "LastName": "LastName8",
  "ExternalLink": {
    "LinkType": "Twitter",
    "Url": "Url4",
    "Description": "Description8",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

