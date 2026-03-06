
# Report With Rows

*This model accepts additional fields of type unknown.*

## Structure

`ReportWithRows`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `reports` | [`ReportWithRow[] \| undefined`](../../doc/models/report-with-row.md) | Optional | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "Reports": [
    {
      "ReportID": "ReportID2",
      "ReportName": "ReportName8",
      "ReportTitle": "ReportTitle8",
      "ReportType": "ReportType4",
      "ReportTitles": [
        "ReportTitles1",
        "ReportTitles2",
        "ReportTitles3"
      ],
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "ReportID": "ReportID2",
      "ReportName": "ReportName8",
      "ReportTitle": "ReportTitle8",
      "ReportType": "ReportType4",
      "ReportTitles": [
        "ReportTitles1",
        "ReportTitles2",
        "ReportTitles3"
      ],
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

