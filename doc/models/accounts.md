
# Accounts

*This model accepts additional fields of type unknown.*

## Structure

`Accounts`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `accounts` | [`Account[] \| undefined`](../../doc/models/account.md) | Optional | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "Accounts": [
    {
      "Code": "Code6",
      "Name": "Name6",
      "AccountID": "000025be-0000-0000-0000-000000000000",
      "Type": "BANK",
      "BankAccountNumber": "BankAccountNumber6",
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

