
# Reports

*This model accepts additional fields of type unknown.*

## Structure

`Reports`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `reports` | [`Report[] \| undefined`](../../doc/models/report.md) | Optional | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "Reports": [
    {
      "ReportName": "ReportName8",
      "ReportType": "AgedPayablesByContact",
      "ReportTitle": "ReportTitle8",
      "ReportDate": "ReportDate6",
      "UpdatedDateUTC": "UpdatedDateUTC4",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "ReportName": "ReportName8",
      "ReportType": "AgedPayablesByContact",
      "ReportTitle": "ReportTitle8",
      "ReportDate": "ReportDate6",
      "UpdatedDateUTC": "UpdatedDateUTC4",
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

