
# Attachments

*This model accepts additional fields of type unknown.*

## Structure

`Attachments`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `attachments` | [`Attachment[] \| undefined`](../../doc/models/attachment.md) | Optional | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "Attachments": [
    {
      "AttachmentID": "00000714-0000-0000-0000-000000000000",
      "FileName": "FileName6",
      "Url": "Url2",
      "MimeType": "MimeType6",
      "ContentLength": 34,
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

