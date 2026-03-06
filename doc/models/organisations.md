
# Organisations

*This model accepts additional fields of type unknown.*

## Structure

`Organisations`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `organisations` | [`Organisation[] \| undefined`](../../doc/models/organisation.md) | Optional | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "Organisations": [
    {
      "OrganisationID": "00001c90-0000-0000-0000-000000000000",
      "APIKey": "APIKey4",
      "Name": "Name2",
      "LegalName": "LegalName0",
      "PaysTax": false,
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

