
# Report With Row

Find out more here: [http://developer.xero.com/documentation/api/reports/](http://developer.xero.com/documentation/api/reports/)

*This model accepts additional fields of type unknown.*

## Structure

`ReportWithRow`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `reportId` | `string \| undefined` | Optional | ID of the Report |
| `reportName` | `string \| undefined` | Optional | Name of the report |
| `reportTitle` | `string \| undefined` | Optional | Title of the report |
| `reportType` | `string \| undefined` | Optional | The type of report (BalanceSheet,ProfitLoss, etc) |
| `reportTitles` | `string[] \| undefined` | Optional | Report titles array (3 to 4 strings with the report name, orgnisation name and time frame of report) |
| `reportDate` | `string \| undefined` | Optional | Date of report |
| `rows` | [`ReportRows[] \| undefined`](../../doc/models/report-rows.md) | Optional | - |
| `updatedDateUtc` | `string \| undefined` | Optional | Updated Date |
| `fields` | [`ReportFields[] \| undefined`](../../doc/models/report-fields.md) | Optional | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "UpdatedDateUTC": "11/14/2019 18:10:38",
  "ReportID": "ReportID8",
  "ReportName": "ReportName8",
  "ReportTitle": "ReportTitle4",
  "ReportType": "ReportType0",
  "ReportTitles": [
    "ReportTitles7",
    "ReportTitles8",
    "ReportTitles9"
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

