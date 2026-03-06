
# Contact Groups

*This model accepts additional fields of type unknown.*

## Structure

`ContactGroups`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `contactGroups` | [`ContactGroup[] \| undefined`](../../doc/models/contact-group.md) | Optional | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "ContactGroups": [
    {
      "Name": "Name4",
      "Status": "ACTIVE",
      "ContactGroupID": "0000095e-0000-0000-0000-000000000000",
      "Contacts": [
        {
          "ContactID": "00001980-0000-0000-0000-000000000000",
          "MergedToContactID": "00001eac-0000-0000-0000-000000000000",
          "ContactNumber": "ContactNumber0",
          "AccountNumber": "AccountNumber6",
          "ContactStatus": "ARCHIVED",
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        },
        {
          "ContactID": "00001980-0000-0000-0000-000000000000",
          "MergedToContactID": "00001eac-0000-0000-0000-000000000000",
          "ContactNumber": "ContactNumber0",
          "AccountNumber": "AccountNumber6",
          "ContactStatus": "ARCHIVED",
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        },
        {
          "ContactID": "00001980-0000-0000-0000-000000000000",
          "MergedToContactID": "00001eac-0000-0000-0000-000000000000",
          "ContactNumber": "ContactNumber0",
          "AccountNumber": "AccountNumber6",
          "ContactStatus": "ARCHIVED",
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
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

