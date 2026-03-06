
# Expense Claims

*This model accepts additional fields of type unknown.*

## Structure

`ExpenseClaims`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `expenseClaims` | [`ExpenseClaim[] \| undefined`](../../doc/models/expense-claim.md) | Optional | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "ExpenseClaims": [
    {
      "ExpenseClaimID": "00000200-0000-0000-0000-000000000000",
      "Status": "SUBMITTED",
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
        },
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
        },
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
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

