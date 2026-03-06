
# Expense Claim

Find out more here: [http://developer.xero.com/documentation/api/expense-claims/](http://developer.xero.com/documentation/api/expense-claims/)

*This model accepts additional fields of type unknown.*

## Structure

`ExpenseClaim`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `expenseClaimId` | `string \| undefined` | Optional | Xero generated unique identifier for an expense claim |
| `status` | [`Status12 \| undefined`](../../doc/models/status-12.md) | Optional | Current status of an expense claim – see status types |
| `payments` | [`Payment[] \| undefined`](../../doc/models/payment.md) | Optional | See Payments |
| `user` | [`User \| undefined`](../../doc/models/user.md) | Optional | Find out more here: [http://developer.xero.com/documentation/api/users/](http://developer.xero.com/documentation/api/users/)<br><br>Find out more here: [http://developer.xero.com/documentation/api/users/](http://developer.xero.com/documentation/api/users/) |
| `receipts` | [`Receipt[] \| undefined`](../../doc/models/receipt.md) | Optional | - |
| `updatedDateUtc` | `string \| undefined` | Optional | Last modified date UTC format |
| `total` | `number \| undefined` | Optional | The total of an expense claim being paid |
| `amountDue` | `number \| undefined` | Optional | The amount due to be paid for an expense claim |
| `amountPaid` | `number \| undefined` | Optional | The amount still to pay for an expense claim |
| `paymentDueDate` | `string \| undefined` | Optional | The date when the expense claim is due to be paid YYYY-MM-DD |
| `reportingDate` | `string \| undefined` | Optional | The date the expense claim will be reported in Xero YYYY-MM-DD |
| `receiptId` | `string \| undefined` | Optional | The Xero identifier for the Receipt e.g. e59a2c7f-1306-4078-a0f3-73537afcbba9 |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "UpdatedDateUTC": "11/14/2019 18:10:38",
  "ExpenseClaimID": "00001418-0000-0000-0000-000000000000",
  "Status": "PAID",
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
  "User": {
    "UserID": "00000970-0000-0000-0000-000000000000",
    "EmailAddress": "EmailAddress2",
    "FirstName": "FirstName8",
    "LastName": "LastName2",
    "UpdatedDateUTC": "UpdatedDateUTC2",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "Receipts": [
    {
      "Date": "Date2",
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
      "User": {
        "UserID": "00000970-0000-0000-0000-000000000000",
        "EmailAddress": "EmailAddress2",
        "FirstName": "FirstName8",
        "LastName": "LastName2",
        "UpdatedDateUTC": "UpdatedDateUTC2",
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      "Reference": "Reference6",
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

