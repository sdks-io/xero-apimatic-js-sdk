
# Cis Org Setting

Find out more here: [https://developer.xero.com/documentation/api/organisation](https://developer.xero.com/documentation/api/organisation)

*This model accepts additional fields of type unknown.*

## Structure

`CisOrgSetting`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `cisContractorEnabled` | `boolean \| undefined` | Optional | true or false - Boolean that describes if the organisation is a CIS Contractor |
| `cisSubContractorEnabled` | `boolean \| undefined` | Optional | true or false - Boolean that describes if the organisation is a CIS SubContractor |
| `rate` | `number \| undefined` | Optional | CIS Deduction rate for the organisation |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "CISContractorEnabled": false,
  "CISSubContractorEnabled": false,
  "Rate": 232.02,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

