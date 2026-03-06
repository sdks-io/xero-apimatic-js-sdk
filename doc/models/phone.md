
# Phone

Find out more here: [http://developer.xero.com/documentation/api/types](http://developer.xero.com/documentation/api/types)

*This model accepts additional fields of type unknown.*

## Structure

`Phone`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `phoneType` | [`PhoneType \| undefined`](../../doc/models/phone-type.md) | Optional | - |
| `phoneNumber` | `string \| undefined` | Optional | max length = 50<br><br>**Constraints**: *Maximum Length*: `50` |
| `phoneAreaCode` | `string \| undefined` | Optional | max length = 10<br><br>**Constraints**: *Maximum Length*: `10` |
| `phoneCountryCode` | `string \| undefined` | Optional | max length = 20<br><br>**Constraints**: *Maximum Length*: `20` |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "PhoneType": "FAX",
  "PhoneNumber": "PhoneNumber0",
  "PhoneAreaCode": "PhoneAreaCode6",
  "PhoneCountryCode": "PhoneCountryCode6",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

