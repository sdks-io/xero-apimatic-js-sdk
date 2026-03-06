
# Ten Ninety Nine Contact

*This model accepts additional fields of type unknown.*

## Structure

`TenNinetyNineContact`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `box1` | `number \| undefined` | Optional | Box 1 on 1099 Form |
| `box2` | `number \| undefined` | Optional | Box 2 on 1099 Form |
| `box3` | `number \| undefined` | Optional | Box 3 on 1099 Form |
| `box4` | `number \| undefined` | Optional | Box 4 on 1099 Form |
| `box5` | `number \| undefined` | Optional | Box 5 on 1099 Form |
| `box6` | `number \| undefined` | Optional | Box 6 on 1099 Form |
| `box7` | `number \| undefined` | Optional | Box 7 on 1099 Form |
| `box8` | `number \| undefined` | Optional | Box 8 on 1099 Form |
| `box9` | `number \| undefined` | Optional | Box 9 on 1099 Form |
| `box10` | `number \| undefined` | Optional | Box 10 on 1099 Form |
| `box11` | `number \| undefined` | Optional | Box 11 on 1099 Form |
| `box13` | `number \| undefined` | Optional | Box 13 on 1099 Form |
| `box14` | `number \| undefined` | Optional | Box 14 on 1099 Form |
| `name` | `string \| undefined` | Optional | Contact name on 1099 Form |
| `federalTaxIdType` | `string \| undefined` | Optional | Contact Fed Tax ID type |
| `city` | `string \| undefined` | Optional | Contact city on 1099 Form |
| `zip` | `string \| undefined` | Optional | Contact zip on 1099 Form |
| `state` | `string \| undefined` | Optional | Contact State on 1099 Form |
| `email` | `string \| undefined` | Optional | Contact email on 1099 Form |
| `streetAddress` | `string \| undefined` | Optional | Contact address on 1099 Form |
| `taxId` | `string \| undefined` | Optional | Contact tax id on 1099 Form |
| `contactId` | `string \| undefined` | Optional | Contact contact id |
| `legalName` | `string \| undefined` | Optional | Contact legal name |
| `businessName` | `string \| undefined` | Optional | Contact business name |
| `federalTaxClassification` | [`FederalTaxClassification \| undefined`](../../doc/models/federal-tax-classification.md) | Optional | Contact federal tax classification |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "Box1": 83.08,
  "Box2": 176.26,
  "Box3": 104.6,
  "Box4": 111.88,
  "Box5": 127.56,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

