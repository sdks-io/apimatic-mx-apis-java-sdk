
# Monthly Account Balances Response Body

*This model accepts additional fields of type Object.*

## Structure

`MonthlyAccountBalancesResponseBody`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `MonthlyAccountBalances` | [`List<MonthlyAccountBalance>`](../../doc/models/monthly-account-balance.md) | Optional | - | List<MonthlyAccountBalance> getMonthlyAccountBalances() | setMonthlyAccountBalances(List<MonthlyAccountBalance> monthlyAccountBalances) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "monthly_account_balances": [
    {
      "account_guid": "account_guid4",
      "balance": 105.02,
      "month": 101.58,
      "user_guid": "user_guid0",
      "year": 76.3,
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

