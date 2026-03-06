
# Conversion Date

The date when the organisation starts using Xero

*This model accepts additional fields of type unknown.*

## Structure

`ConversionDate`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `month` | `number \| undefined` | Optional | The month the organisation starts using Xero. Value is an integer between 1 and 12 |
| `year` | `number \| undefined` | Optional | The year the organisation starts using Xero. Value is an integer greater than 2006 |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "Month": 1,
  "Year": 2020,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

