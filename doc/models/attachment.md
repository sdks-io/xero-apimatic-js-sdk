
# Attachment

Find out more here: [http://developer.xero.com/documentation/api/attachments/](http://developer.xero.com/documentation/api/attachments/)

*This model accepts additional fields of type unknown.*

## Structure

`Attachment`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `attachmentId` | `string \| undefined` | Optional | Unique ID for the file |
| `fileName` | `string \| undefined` | Optional | Name of the file |
| `url` | `string \| undefined` | Optional | URL to the file on xero.com |
| `mimeType` | `string \| undefined` | Optional | Type of file |
| `contentLength` | `number \| undefined` | Optional | Length of the file content |
| `includeOnline` | `boolean \| undefined` | Optional | Include the file with the online invoice |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "AttachmentID": "00000000-0000-0000-0000-000000000000",
  "FileName": "xero-dev.jpg",
  "Url": "https://api.xero.com/api.xro/2.0/Accounts/da962997-a8bd-4dff-9616-01cdc199283f/Attachments/sample5.jpg",
  "MimeType": "image/jpg",
  "ContentLength": 84,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

