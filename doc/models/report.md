
# Report

Find out more here: [http://developer.xero.com/documentation/api/reports/](http://developer.xero.com/documentation/api/reports/)

*This model accepts additional fields of type unknown.*

## Structure

`Report`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `reportName` | `string \| undefined` | Optional | See Prepayment Types |
| `reportType` | [`ReportType \| undefined`](../../doc/models/report-type.md) | Optional | See Prepayment Types |
| `reportTitle` | `string \| undefined` | Optional | See Prepayment Types |
| `reportDate` | `string \| undefined` | Optional | Date of report |
| `updatedDateUtc` | `string \| undefined` | Optional | Updated Date |
| `contacts` | [`TenNinetyNineContact[] \| undefined`](../../doc/models/ten-ninety-nine-contact.md) | Optional | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "UpdatedDateUTC": "11/14/2019 18:10:38",
  "ReportName": "ReportName2",
  "ReportType": "AgedPayablesByContact",
  "ReportTitle": "ReportTitle4",
  "ReportDate": "ReportDate2",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

