
# Employees

*This model accepts additional fields of type unknown.*

## Structure

`Employees`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `employees` | [`Employee[] \| undefined`](../../doc/models/employee.md) | Optional | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "Employees": [
    {
      "EmployeeID": "000009cc-0000-0000-0000-000000000000",
      "Status": "GDPRREQUEST",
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
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

