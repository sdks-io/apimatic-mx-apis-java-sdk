
# Monthly Account Balance

*This model accepts additional fields of type Object.*

## Structure

`MonthlyAccountBalance`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `AccountGuid` | `String` | Optional | The unique identifier for an account. Defined by MX. | String getAccountGuid() | setAccountGuid(String accountGuid) |
| `Balance` | `Double` | Optional | The current balance of the account.<br><br>`PENDING` transactions are typically not taken into account with the current balance, but this may not always be the case.<br><br>The balance will usually be a positive value for all account types. Asset-type accounts (`CHECKING`, `SAVINGS`, `INVESTMENT`) may have a negative balance if they are in overdraft.<br><br>Debt-type accounts (`CREDIT_CARD`, `LOAN`, `LINE_OF_CREDIT`, `MORTGAGE`) may have a negative balance if they are overpaid. | Double getBalance() | setBalance(Double balance) |
| `Month` | `Double` | Optional | The month for which the balance. | Double getMonth() | setMonth(Double month) |
| `UserGuid` | `String` | Optional | The unique identifier for the user. Defined by MX. | String getUserGuid() | setUserGuid(String userGuid) |
| `Year` | `Double` | Optional | The year for which the balance is reported. | Double getYear() | setYear(Double year) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "account_guid": "ACT-06d7f44b-caae-0f6e-1384-01f52e75dcb1",
  "balance": 1000.0,
  "month": 1.0,
  "user_guid": "USR-fa7537f3-48aa-a683-a02a-b18940482f54",
  "year": 2023.0,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

