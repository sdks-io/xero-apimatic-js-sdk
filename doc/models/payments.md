
# Payments

*This model accepts additional fields of type unknown.*

## Structure

`Payments`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `pagination` | [`Pagination \| undefined`](../../doc/models/pagination.md) | Optional | - |
| `warnings` | [`ValidationError[] \| undefined`](../../doc/models/validation-error.md) | Optional | Displays array of warning messages from the API |
| `payments` | [`Payment[] \| undefined`](../../doc/models/payment.md) | Optional | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "pagination": {
    "page": 222,
    "pageSize": 134,
    "pageCount": 168,
    "itemCount": 216,
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "Warnings": [
    {
      "Message": "Message0",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "Message": "Message0",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "Message": "Message0",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "Payments": [
    {
      "Invoice": {
        "Type": "AROVERPAYMENT",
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
          },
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
        "Date": "Date8",
        "DueDate": "DueDate0",
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      "CreditNote": {
        "Type": "ACCPAYCREDIT",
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
        "Date": "Date4",
        "DueDate": "DueDate6",
        "Status": "DRAFT",
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      "Prepayment": {
        "Type": "RECEIVE-PREPAYMENT",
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
        "Date": "Date2",
        "Status": "PAID",
        "LineAmountTypes": "NoTax",
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      "Overpayment": {
        "Type": "AROVERPAYMENT",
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
        "Date": "Date6",
        "Status": "AUTHORISED",
        "LineAmountTypes": "Exclusive",
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      "InvoiceNumber": "InvoiceNumber0",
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

