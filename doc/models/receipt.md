
# Receipt

Find out more here: [http://developer.xero.com/documentation/api/receipts/](http://developer.xero.com/documentation/api/receipts/)

*This model accepts additional fields of type unknown.*

## Structure

`Receipt`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `date` | `string \| undefined` | Optional | Date of receipt – YYYY-MM-DD |
| `contact` | [`Contact \| undefined`](../../doc/models/contact.md) | Optional | Find out more here: [http://developer.xero.com/documentation/api/contacts/](http://developer.xero.com/documentation/api/contacts/)<br><br>Find out more here: [http://developer.xero.com/documentation/api/contacts/](http://developer.xero.com/documentation/api/contacts/) |
| `lineItems` | [`LineItem[] \| undefined`](../../doc/models/line-item.md) | Optional | - |
| `user` | [`User \| undefined`](../../doc/models/user.md) | Optional | Find out more here: [http://developer.xero.com/documentation/api/users/](http://developer.xero.com/documentation/api/users/)<br><br>Find out more here: [http://developer.xero.com/documentation/api/users/](http://developer.xero.com/documentation/api/users/) |
| `reference` | `string \| undefined` | Optional | Additional reference number |
| `lineAmountTypes` | [`LineAmountTypes \| undefined`](../../doc/models/line-amount-types.md) | Optional | Line amounts are exclusive of tax by default if you don’t specify this element. See Line Amount Types |
| `subTotal` | `number \| undefined` | Optional | Total of receipt excluding taxes |
| `totalTax` | `number \| undefined` | Optional | Total tax on receipt |
| `total` | `number \| undefined` | Optional | Total of receipt tax inclusive (i.e. SubTotal + TotalTax) |
| `receiptId` | `string \| undefined` | Optional | Xero generated unique identifier for receipt |
| `status` | [`Status13 \| undefined`](../../doc/models/status-13.md) | Optional | Current status of receipt – see status types |
| `receiptNumber` | `string \| undefined` | Optional | Xero generated sequence number for receipt in current claim for a given user |
| `updatedDateUtc` | `string \| undefined` | Optional | Last modified date UTC format |
| `hasAttachments` | `boolean \| undefined` | Optional | boolean to indicate if a receipt has an attachment<br><br>**Default**: `false` |
| `url` | `string \| undefined` | Optional | URL link to a source document – shown as “Go to [appName]” in the Xero app |
| `validationErrors` | [`ValidationError[] \| undefined`](../../doc/models/validation-error.md) | Optional | Displays array of validation error messages from the API |
| `warnings` | [`ValidationError[] \| undefined`](../../doc/models/validation-error.md) | Optional | Displays array of warning messages from the API |
| `attachments` | [`Attachment[] \| undefined`](../../doc/models/attachment.md) | Optional | Displays array of attachments from the API |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "UpdatedDateUTC": "11/14/2019 18:10:38",
  "HasAttachments": false,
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
  "Reference": "Reference4",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

