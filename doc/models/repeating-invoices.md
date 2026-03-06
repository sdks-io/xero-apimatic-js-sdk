
# Repeating Invoices

*This model accepts additional fields of type unknown.*

## Structure

`RepeatingInvoices`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `repeatingInvoices` | [`RepeatingInvoice[] \| undefined`](../../doc/models/repeating-invoice.md) | Optional | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "RepeatingInvoices": [
    {
      "Type": "ACCPAY",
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
      "Schedule": {
        "Period": 232,
        "Unit": "WEEKLY",
        "DueDate": 188,
        "DueDateType": "OFCURRENTMONTH",
        "StartDate": "StartDate8",
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      "LineItems": [
        {
          "LineItemID": "0000087e-0000-0000-0000-000000000000",
          "Description": "Description0",
          "Quantity": 154.72,
          "UnitAmount": 81.12,
          "ItemCode": "ItemCode6",
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        }
      ],
      "LineAmountTypes": "NoTax",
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

