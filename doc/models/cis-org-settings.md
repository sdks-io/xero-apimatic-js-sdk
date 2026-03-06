
# Cis Org Settings

*This model accepts additional fields of type unknown.*

## Structure

`CisOrgSettings`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `cisSettings` | [`CisOrgSetting[] \| undefined`](../../doc/models/cis-org-setting.md) | Optional | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "CISSettings": [
    {
      "CISContractorEnabled": false,
      "CISSubContractorEnabled": false,
      "Rate": 65.2,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "CISContractorEnabled": false,
      "CISSubContractorEnabled": false,
      "Rate": 65.2,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "CISContractorEnabled": false,
      "CISSubContractorEnabled": false,
      "Rate": 65.2,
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

