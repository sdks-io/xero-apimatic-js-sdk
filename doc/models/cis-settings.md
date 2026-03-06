
# Cis Settings

*This model accepts additional fields of type unknown.*

## Structure

`CisSettings`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `cisSettings` | [`CisSetting[] \| undefined`](../../doc/models/cis-setting.md) | Optional | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "CISSettings": [
    {
      "CISEnabled": false,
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

