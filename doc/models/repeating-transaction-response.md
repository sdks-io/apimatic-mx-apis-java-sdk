
# Repeating Transaction Response

*This model accepts additional fields of type Object.*

## Structure

`RepeatingTransactionResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `AccountGuid` | `String` | Optional | The unique identifier for an account. Defined by MX. | String getAccountGuid() | setAccountGuid(String accountGuid) |
| `Amount` | `Double` | Optional | The monetary amount of the `transaction`. | Double getAmount() | setAmount(Double amount) |
| `Description` | `String` | Optional | Merchant or bill description. | String getDescription() | setDescription(String description) |
| `Guid` | `String` | Optional | The unique identifier for the repeating transaction. Defined by MX. | String getGuid() | setGuid(String guid) |
| `MemberGuid` | `String` | Optional | The unique identifier for the member. Defined by MX. | String getMemberGuid() | setMemberGuid(String memberGuid) |
| `MerchantGuid` | `String` | Optional | The unique identifier for the merchant. Defined by MX. | String getMerchantGuid() | setMerchantGuid(String merchantGuid) |
| `LastPostedDate` | `String` | Optional | Last occurrence date. | String getLastPostedDate() | setLastPostedDate(String lastPostedDate) |
| `PredictedOccursOn` | `String` | Optional | Predicted next occurrence. | String getPredictedOccursOn() | setPredictedOccursOn(String predictedOccursOn) |
| `RecurrenceType` | `String` | Optional | The frequency at which a transaction is expected to repeat based on historical patterns. See [Supported Recurrence Types](/api-reference/platform-api/reference/transactions-overview#supported-recurrence-types) for full list. This field appears on transaction endpoints where the optional query parameter is defined. | String getRecurrenceType() | setRecurrenceType(String recurrenceType) |
| `UserGuid` | `String` | Optional | The unique identifier for the user. Defined by MX. | String getUserGuid() | setUserGuid(String userGuid) |
| `RepeatingTransactionType` | [`RepeatingTransactionType`](../../doc/models/repeating-transaction-type.md) | Optional | The type of repeating transaction. | RepeatingTransactionType getRepeatingTransactionType() | setRepeatingTransactionType(RepeatingTransactionType repeatingTransactionType) |
| `TransactionType` | [`TransactionType`](../../doc/models/transaction-type.md) | Optional | The type of transaction. Can be either `CREDIT` or `DEBIT`. | TransactionType getTransactionType() | setTransactionType(TransactionType transactionType) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "account_guid": "ACT-06d7f44b-caae-0f6e-1384-01f52e75dcb1",
  "amount": 61.11,
  "description": "Dominion Energy",
  "guid": "RPT-a2264e1a-d2e6-41d9-88d2-2cfdf1143959",
  "member_guid": "MBR-7c6f361b-e582-15b6-60c0-358f12466b4b",
  "merchant_guid": "MCH-1b5d7e4d-fa29-95d1-fd0f-540b6f17d986",
  "last_posted_date": "2024-12-09",
  "predicted_occurs_on": "2025-01-09",
  "recurrence_type": "EVERY_MONTH",
  "user_guid": "USR-fa7537f3-48aa-a683-a02a-b18940482f54",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

