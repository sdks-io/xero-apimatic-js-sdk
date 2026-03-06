
# Project

Find out more here: [https://developer.xero.com/documentation/projects/projects](https://developer.xero.com/documentation/projects/projects)

*This model accepts additional fields of type unknown.*

## Structure

`Project`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `projectId` | `string \| undefined` | Optional | Identifier of the project. |
| `contactId` | `string \| undefined` | Optional | Identifier of the contact this project was created for.<br><br>Find out more here: [https://developer.xero.com/documentation/api/contacts](https://developer.xero.com/documentation/api/contacts)<br><br>Find out more here: [https://developer.xero.com/documentation/api/contacts](https://developer.xero.com/documentation/api/contacts) |
| `name` | `string` | Required | Name of the project. |
| `currencyCode` | [`CurrencyCode1 \| undefined`](../../doc/models/currency-code-1.md) | Optional | 3 letter alpha code for the ISO-4217 currency code, e.g. USD, AUD. |
| `minutesLogged` | `number \| undefined` | Optional | A total of minutes logged against all tasks on the Project. |
| `totalTaskAmount` | [`Amount \| undefined`](../../doc/models/amount.md) | Optional | - |
| `totalExpenseAmount` | [`Amount \| undefined`](../../doc/models/amount.md) | Optional | - |
| `estimateAmount` | [`Amount \| undefined`](../../doc/models/amount.md) | Optional | - |
| `minutesToBeInvoiced` | `number \| undefined` | Optional | Minutes which have not been invoiced across all chargeable tasks in the project. |
| `taskAmountToBeInvoiced` | [`Amount \| undefined`](../../doc/models/amount.md) | Optional | - |
| `taskAmountInvoiced` | [`Amount \| undefined`](../../doc/models/amount.md) | Optional | - |
| `expenseAmountToBeInvoiced` | [`Amount \| undefined`](../../doc/models/amount.md) | Optional | - |
| `expenseAmountInvoiced` | [`Amount \| undefined`](../../doc/models/amount.md) | Optional | - |
| `projectAmountInvoiced` | [`Amount \| undefined`](../../doc/models/amount.md) | Optional | - |
| `deposit` | [`Amount \| undefined`](../../doc/models/amount.md) | Optional | - |
| `depositApplied` | [`Amount \| undefined`](../../doc/models/amount.md) | Optional | - |
| `creditNoteAmount` | [`Amount \| undefined`](../../doc/models/amount.md) | Optional | - |
| `deadlineUtc` | `string \| undefined` | Optional | Deadline for the project. UTC Date Time in ISO-8601 format. |
| `totalInvoiced` | [`Amount \| undefined`](../../doc/models/amount.md) | Optional | - |
| `totalToBeInvoiced` | [`Amount \| undefined`](../../doc/models/amount.md) | Optional | - |
| `estimate` | [`Amount \| undefined`](../../doc/models/amount.md) | Optional | - |
| `status` | [`ProjectStatus \| undefined`](../../doc/models/project-status.md) | Optional | Status for project |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "projectId": "254553fa-2be8-4991-bd5e-70a97ea12ef8",
  "contactId": "01234567-89ab-cdef-0123-456789abcdef",
  "name": "New Kitchen",
  "currencyCode": "AUD",
  "minutesLogged": 0,
  "minutesToBeInvoiced": 0,
  "deadlineUtc": "12/10/2019 12:59:59",
  "status": "INPROGRESS",
  "totalTaskAmount": {
    "currency": "ERN",
    "value": 5.52,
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
```

