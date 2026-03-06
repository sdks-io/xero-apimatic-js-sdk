
# Cis Setting

Find out more here: [http://developer.xero.com/documentation/api/contacts/](http://developer.xero.com/documentation/api/contacts/)

*This model accepts additional fields of type unknown.*

## Structure

`CisSetting`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `cisEnabled` | `boolean \| undefined` | Optional | Boolean that describes if the contact is a CIS Subcontractor |
| `rate` | `number \| undefined` | Optional | CIS Deduction rate for the contact if he is a subcontractor. If the contact is not CISEnabled, then the rate is not returned |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "CISEnabled": false,
  "Rate": 122.48,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

