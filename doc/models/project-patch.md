
# Project Patch

Find out more here: [https://developer.xero.com/documentation/projects/projects](https://developer.xero.com/documentation/projects/projects)

*This model accepts additional fields of type unknown.*

## Structure

`ProjectPatch`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `status` | [`ProjectStatus`](../../doc/models/project-status.md) | Required | Status for project |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "status": "INPROGRESS",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

