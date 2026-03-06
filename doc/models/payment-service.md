
# Payment Service

Find out more here: [http://developer.xero.com/documentation/api/branding-themes/](http://developer.xero.com/documentation/api/branding-themes/)

*This model accepts additional fields of type unknown.*

## Structure

`PaymentService`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `paymentServiceId` | `string \| undefined` | Optional | Xero identifier |
| `paymentServiceName` | `string \| undefined` | Optional | Name of payment service |
| `paymentServiceUrl` | `string \| undefined` | Optional | The custom payment URL |
| `payNowText` | `string \| undefined` | Optional | The text displayed on the Pay Now button in Xero Online Invoicing. If this is not set it will default to Pay by credit card |
| `paymentServiceType` | `string \| undefined` | Optional | This will always be CUSTOM for payment services created via the API. |
| `validationErrors` | [`ValidationError[] \| undefined`](../../doc/models/validation-error.md) | Optional | Displays array of validation error messages from the API |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "PaymentServiceID": "0000261e-0000-0000-0000-000000000000",
  "PaymentServiceName": "PaymentServiceName8",
  "PaymentServiceUrl": "PaymentServiceUrl8",
  "PayNowText": "PayNowText2",
  "PaymentServiceType": "PaymentServiceType8",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

