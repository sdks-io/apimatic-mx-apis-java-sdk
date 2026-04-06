
# Managed Transaction Update Request

*This model accepts additional fields of type Object.*

## Structure

`ManagedTransactionUpdateRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Amount` | `String` | Optional | The monetary amount of the `transaction`. | String getAmount() | setAmount(String amount) |
| `Category` | `String` | Optional | The category of the `transaction`. | String getCategory() | setCategory(String category) |
| `CheckNumberString` | `String` | Optional | The check number for the `transaction`. | String getCheckNumberString() | setCheckNumberString(String checkNumberString) |
| `CurrencyCode` | `String` | Optional | The three-character ISO 4217 currency code, for example, `USD`. | String getCurrencyCode() | setCurrencyCode(String currencyCode) |
| `Description` | `String` | Optional | A human-readable version of the `original_description` field. | String getDescription() | setDescription(String description) |
| `Id` | `String` | Optional | The unique partner-defined identifier for the `transaction`. | String getId() | setId(String id) |
| `IsInternational` | `Boolean` | Optional | Indicates whether the transaction is international. If the data provider determines it isn't international then it will be `false`. It will be `null` if the data provider does not have this information. | Boolean getIsInternational() | setIsInternational(Boolean isInternational) |
| `Latitude` | `Double` | Optional | The latitude of the location where the transaction occurred. The number is a signed decimal (for example, Rio de Janeiro's latitude is -22.9027800 and Tokyo's latitude is 35.689488). | Double getLatitude() | setLatitude(Double latitude) |
| `LocalizedDescription` | `String` | Optional | A human-readable description of the transaction, provided in a local language. | String getLocalizedDescription() | setLocalizedDescription(String localizedDescription) |
| `LocalizedMemo` | `String` | Optional | Additional descriptive information about the transaction, provided in a local language. | String getLocalizedMemo() | setLocalizedMemo(String localizedMemo) |
| `Longitude` | `Double` | Optional | The longitude of the location where the transaction occurred. The number is a signed decimal (for example, Rio de Janeiro's longitude is -43.2075000 and Tokyo's longitude is 139.691706). | Double getLongitude() | setLongitude(Double longitude) |
| `Memo` | `String` | Optional | Additional information about the `transaction`. | String getMemo() | setMemo(String memo) |
| `MerchantCategoryCode` | `Integer` | Optional | The ISO 18245 category code for the transaction. | Integer getMerchantCategoryCode() | setMerchantCategoryCode(Integer merchantCategoryCode) |
| `MerchantGuid` | `String` | Optional | The unique identifier for the merchant. Defined by MX. | String getMerchantGuid() | setMerchantGuid(String merchantGuid) |
| `MerchantLocationGuid` | `String` | Optional | The unique identifier for the merchant location. Defined by MX. | String getMerchantLocationGuid() | setMerchantLocationGuid(String merchantLocationGuid) |
| `Metadata` | `String` | Optional | Additional information you can store about the `transaction`. | String getMetadata() | setMetadata(String metadata) |
| `PostedAt` | `String` | Optional | The date and time the transaction was posted to the account. | String getPostedAt() | setPostedAt(String postedAt) |
| `Status` | [`Status`](../../doc/models/status.md) | Optional | The status of the transaction. Can be either `POSTED` or `PENDING`. | Status getStatus() | setStatus(Status status) |
| `TransactedAt` | `String` | Optional | The date and time the transaction took place. | String getTransactedAt() | setTransactedAt(String transactedAt) |
| `Type` | [`Type`](../../doc/models/type.md) | Optional | The type of transaction. Can be either `CREDIT` or `DEBIT`. | Type getType() | setType(Type type) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "amount": "61.11",
  "category": "Groceries",
  "check_number_string": "6812",
  "currency_code": "USD",
  "description": "Whole foods",
  "id": "transaction-265abee9-889b-af6a-c69b-25157db2bdd9",
  "is_international": false,
  "latitude": -43.2075,
  "localized_description": "This is a localized_description",
  "localized_memo": "This is a localized_memo",
  "longitude": 139.691706,
  "memo": "This is a memo",
  "merchant_category_code": 5411,
  "merchant_guid": "MCH-7ed79542-884d-2b1b-dd74-501c5cc9d25b",
  "merchant_location_guid": "MCL-00024e59-18b5-4d79-b879-2a7896726fea",
  "metadata": "some metadata",
  "posted_at": "10/07/2016 06:00:00",
  "status": "POSTED",
  "transacted_at": "10/06/2016 13:00:00",
  "type": "DEBIT",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

