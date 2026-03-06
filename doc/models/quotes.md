
# Quotes

*This model accepts additional fields of type unknown.*

## Structure

`Quotes`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `quotes` | [`Quote[] \| undefined`](../../doc/models/quote.md) | Optional | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "Quotes": [
    {
      "QuoteID": "0000060c-0000-0000-0000-000000000000",
      "QuoteNumber": "QuoteNumber6",
      "Reference": "Reference8",
      "Terms": "Terms2",
      "Contact": {
        "ContactID": "000004b2-0000-0000-0000-000000000000",
        "MergedToContactID": "00000c6a-0000-0000-0000-000000000000",
        "ContactNumber": "ContactNumber6",
        "AccountNumber": "AccountNumber2",
        "ContactStatus": "ARCHIVED",
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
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

