
# Branding Theme

Find out more here: [http://developer.xero.com/documentation/api/branding-themes/](http://developer.xero.com/documentation/api/branding-themes/)

*This model accepts additional fields of type unknown.*

## Structure

`BrandingTheme`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `brandingThemeId` | `string \| undefined` | Optional | Xero identifier |
| `name` | `string \| undefined` | Optional | Name of branding theme |
| `logoUrl` | `string \| undefined` | Optional | The location of the image file used as the logo on this branding theme |
| `type` | [`Type1 \| undefined`](../../doc/models/type-1.md) | Optional | Always INVOICE |
| `sortOrder` | `number \| undefined` | Optional | Integer – ranked order of branding theme. The default branding theme has a value of 0 |
| `createdDateUtc` | `string \| undefined` | Optional | UTC timestamp of creation date of branding theme |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "CreatedDateUTC": "11/14/2019 18:10:38",
  "BrandingThemeID": "0000052e-0000-0000-0000-000000000000",
  "Name": "Name4",
  "LogoUrl": "LogoUrl0",
  "Type": "INVOICE",
  "SortOrder": 160,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

