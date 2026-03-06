
# Branding Themes

*This model accepts additional fields of type unknown.*

## Structure

`BrandingThemes`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `brandingThemes` | [`BrandingTheme[] \| undefined`](../../doc/models/branding-theme.md) | Optional | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "BrandingThemes": [
    {
      "BrandingThemeID": "00001a68-0000-0000-0000-000000000000",
      "Name": "Name0",
      "LogoUrl": "LogoUrl6",
      "Type": "INVOICE",
      "SortOrder": 118,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "BrandingThemeID": "00001a68-0000-0000-0000-000000000000",
      "Name": "Name0",
      "LogoUrl": "LogoUrl6",
      "Type": "INVOICE",
      "SortOrder": 118,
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

