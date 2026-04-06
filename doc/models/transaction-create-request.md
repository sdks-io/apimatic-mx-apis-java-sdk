
# Transaction Create Request

*This model accepts additional fields of type Object.*

## Structure

`TransactionCreateRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Amount` | `Double` | Required | The monetary amount of the `transaction`. | Double getAmount() | setAmount(Double amount) |
| `Date` | `String` | Required | The date of the `transaction`. | String getDate() | setDate(String date) |
| `Description` | `String` | Required | A human-readable version of the `original_description` field. Provided by MX. | String getDescription() | setDescription(String description) |
| `Type` | [`Type`](../../doc/models/type.md) | Required | The type of transaction. Can be either `CREDIT` or `DEBIT`. | Type getType() | setType(Type type) |
| `CategoryGuid` | `String` | Optional | The unique identifier for the category. Defined by MX. | String getCategoryGuid() | setCategoryGuid(String categoryGuid) |
| `CurrencyCode` | `String` | Optional | The three-character ISO 4217 currency code, for example, `USD`. | String getCurrencyCode() | setCurrencyCode(String currencyCode) |
| `HasBeenViewed` | `Boolean` | Optional | Indicates whether the transaction has been viewed. | Boolean getHasBeenViewed() | setHasBeenViewed(Boolean hasBeenViewed) |
| `IsHidden` | `Boolean` | Optional | Indicates whether the account is hidden. Hidden accounts can still have an active balance and receive transactions. Defaults to `false`. | Boolean getIsHidden() | setIsHidden(Boolean isHidden) |
| `IsInternational` | `Boolean` | Optional | Indicates whether the transaction is international. If the data provider determines it isn't international then it will be `false`. It will be `null` if the data provider does not have this information. | Boolean getIsInternational() | setIsInternational(Boolean isInternational) |
| `Memo` | `String` | Optional | A note about the transaction. | String getMemo() | setMemo(String memo) |
| `Metadata` | `String` | Optional | Additional information you can store about the `transaction`. | String getMetadata() | setMetadata(String metadata) |
| `SkipWebhook` | `Boolean` | Optional | When set to `true`, this parameter will prevent a webhook from being triggered by the request. | Boolean getSkipWebhook() | setSkipWebhook(Boolean skipWebhook) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "amount": 61.11,
  "date": "2016-10-06",
  "description": "Whole foods",
  "type": "DEBIT",
  "category_guid": "CAT-b6d61a19-30a7-e852-2703-bdfb4072289e",
  "currency_code": "USD",
  "has_been_viewed": false,
  "is_hidden": false,
  "is_international": false,
  "memo": "This is a memo",
  "metadata": "some metadata",
  "skip_webhook": true,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

