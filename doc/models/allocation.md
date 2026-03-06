
# Allocation

Find out more here: [http://developer.xero.com/documentation/api/prepayments/](http://developer.xero.com/documentation/api/prepayments/)

*This model accepts additional fields of type unknown.*

## Structure

`Allocation`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `allocationId` | `string \| undefined` | Optional | Xero generated unique identifier |
| `invoice` | [`Invoice`](../../doc/models/invoice.md) | Required | Find out more here: [http://developer.xero.com/documentation/api/invoices/](http://developer.xero.com/documentation/api/invoices/)<br><br>Find out more here: [http://developer.xero.com/documentation/api/invoices/](http://developer.xero.com/documentation/api/invoices/) |
| `overpayment` | [`Overpayment \| undefined`](../../doc/models/overpayment.md) | Optional | Find out more here: [http://developer.xero.com/documentation/api/overpayments/](http://developer.xero.com/documentation/api/overpayments/)<br><br>Find out more here: [http://developer.xero.com/documentation/api/overpayments/](http://developer.xero.com/documentation/api/overpayments/) |
| `prepayment` | [`Prepayment \| undefined`](../../doc/models/prepayment.md) | Optional | Find out more here: [http://developer.xero.com/documentation/api/prepayments/](http://developer.xero.com/documentation/api/prepayments/)<br><br>Find out more here: [http://developer.xero.com/documentation/api/prepayments/](http://developer.xero.com/documentation/api/prepayments/) |
| `creditNote` | [`CreditNote \| undefined`](../../doc/models/credit-note.md) | Optional | Find out more here: [http://developer.xero.com/documentation/api/credit-notes/](http://developer.xero.com/documentation/api/credit-notes/)<br><br>Find out more here: [http://developer.xero.com/documentation/api/credit-notes/](http://developer.xero.com/documentation/api/credit-notes/) |
| `amount` | `number` | Required | the amount being applied to the invoice |
| `date` | `string` | Required | the date the allocation is applied YYYY-MM-DD. |
| `isDeleted` | `boolean \| undefined` | Optional | A flag that returns true when the allocation is succesfully deleted |
| `statusAttributeString` | `string \| undefined` | Optional | A string to indicate if a invoice status |
| `validationErrors` | [`ValidationError[] \| undefined`](../../doc/models/validation-error.md) | Optional | Displays array of validation error messages from the API |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "Invoice": {
    "HasAttachments": false,
    "UpdatedDateUTC": "11/14/2019 18:10:38",
    "HasErrors": false,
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
  "Amount": 13.02,
  "Date": "Date8",
  "AllocationID": "00000ef8-0000-0000-0000-000000000000",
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
  "IsDeleted": false,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

