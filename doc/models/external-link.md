
# External Link

Find out more here: [http://developer.xero.com/documentation/api/organisation/](http://developer.xero.com/documentation/api/organisation/)

*This model accepts additional fields of type unknown.*

## Structure

`ExternalLink`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `linkType` | [`LinkType \| undefined`](../../doc/models/link-type.md) | Optional | See External link types |
| `url` | `string \| undefined` | Optional | URL for service e.g. http://twitter.com/xeroapi |
| `description` | `string \| undefined` | Optional | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "LinkType": "Twitter",
  "Url": "Url4",
  "Description": "Description8",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

