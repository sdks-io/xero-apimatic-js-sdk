
# Import Summary Accounts

A summary of the accounts changes

*This model accepts additional fields of type unknown.*

## Structure

`ImportSummaryAccounts`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `total` | `number \| undefined` | Optional | The total number of accounts in the org |
| `new` | `number \| undefined` | Optional | The number of new accounts created |
| `updated` | `number \| undefined` | Optional | The number of accounts updated |
| `deleted` | `number \| undefined` | Optional | The number of accounts deleted |
| `locked` | `number \| undefined` | Optional | The number of locked accounts |
| `system` | `number \| undefined` | Optional | The number of system accounts |
| `errored` | `number \| undefined` | Optional | The number of accounts that had an error |
| `present` | `boolean \| undefined` | Optional | - |
| `newOrUpdated` | `number \| undefined` | Optional | The number of new or updated accounts |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "Total": 6,
  "New": 224,
  "Updated": 216,
  "Deleted": 152,
  "Locked": 122,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

