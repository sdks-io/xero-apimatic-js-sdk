
# Item

Find out more here: [http://developer.xero.com/documentation/api/items/](http://developer.xero.com/documentation/api/items/)

*This model accepts additional fields of type unknown.*

## Structure

`Item`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `code` | `string` | Required | User defined item code (max length = 30)<br><br>**Constraints**: *Maximum Length*: `30` |
| `inventoryAssetAccountCode` | `string \| undefined` | Optional | The inventory asset account for the item. The account must be of type INVENTORY. The  COGSAccountCode in PurchaseDetails is also required to create a tracked item |
| `name` | `string \| undefined` | Optional | The name of the item (max length = 50)<br><br>**Constraints**: *Maximum Length*: `50` |
| `isSold` | `boolean \| undefined` | Optional | Boolean value, defaults to true. When IsSold is true the item will be available on sales transactions in the Xero UI. If IsSold is updated to false then Description and SalesDetails values will be nulled. |
| `isPurchased` | `boolean \| undefined` | Optional | Boolean value, defaults to true. When IsPurchased is true the item is available for purchase transactions in the Xero UI. If IsPurchased is updated to false then PurchaseDescription and PurchaseDetails values will be nulled. |
| `description` | `string \| undefined` | Optional | The sales description of the item (max length = 4000)<br><br>**Constraints**: *Maximum Length*: `4000` |
| `purchaseDescription` | `string \| undefined` | Optional | The purchase description of the item (max length = 4000)<br><br>**Constraints**: *Maximum Length*: `4000` |
| `purchaseDetails` | [`Purchase \| undefined`](../../doc/models/purchase.md) | Optional | Find out more here: [http://developer.xero.com/documentation/api/items/](http://developer.xero.com/documentation/api/items/)<br><br>Find out more here: [http://developer.xero.com/documentation/api/items/](http://developer.xero.com/documentation/api/items/) |
| `salesDetails` | [`Purchase \| undefined`](../../doc/models/purchase.md) | Optional | Find out more here: [http://developer.xero.com/documentation/api/items/](http://developer.xero.com/documentation/api/items/)<br><br>Find out more here: [http://developer.xero.com/documentation/api/items/](http://developer.xero.com/documentation/api/items/) |
| `isTrackedAsInventory` | `boolean \| undefined` | Optional | True for items that are tracked as inventory. An item will be tracked as inventory if the InventoryAssetAccountCode and COGSAccountCode are set. |
| `totalCostPool` | `number \| undefined` | Optional | The value of the item on hand. Calculated using average cost accounting. |
| `quantityOnHand` | `number \| undefined` | Optional | The quantity of the item on hand |
| `updatedDateUtc` | `string \| undefined` | Optional | Last modified date in UTC format |
| `itemId` | `string \| undefined` | Optional | The Xero identifier for an Item |
| `statusAttributeString` | `string \| undefined` | Optional | Status of object |
| `validationErrors` | [`ValidationError[] \| undefined`](../../doc/models/validation-error.md) | Optional | Displays array of validation error messages from the API |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "Code": "Code2",
  "UpdatedDateUTC": "11/14/2019 18:10:38",
  "InventoryAssetAccountCode": "InventoryAssetAccountCode8",
  "Name": "Name2",
  "IsSold": false,
  "IsPurchased": false,
  "Description": "Description6",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

