
# Transaction Includes Response

*This model accepts additional fields of type Object.*

## Structure

`TransactionIncludesResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `AccountGuid` | `String` | Optional | The unique identifier for an account. Defined by MX. | String getAccountGuid() | setAccountGuid(String accountGuid) |
| `AccountId` | `String` | Optional | The unique client-defined identifier for the account. | String getAccountId() | setAccountId(String accountId) |
| `Amount` | `Double` | Optional | The monetary amount of the `transaction`. | Double getAmount() | setAmount(Double amount) |
| `Category` | `String` | Optional | The category of the `transaction`. | String getCategory() | setCategory(String category) |
| `CategoryGuid` | `String` | Optional | The unique identifier for the category. Defined by MX. | String getCategoryGuid() | setCategoryGuid(String categoryGuid) |
| `CheckNumberString` | `String` | Optional | The check number for the `transaction`. | String getCheckNumberString() | setCheckNumberString(String checkNumberString) |
| `CreatedAt` | `String` | Optional | The date and time the transaction was created, represented in ISO 8601 format with a timestamp. | String getCreatedAt() | setCreatedAt(String createdAt) |
| `CurrencyCode` | `String` | Optional | The three-character ISO 4217 currency code, for example, `USD`. | String getCurrencyCode() | setCurrencyCode(String currencyCode) |
| `Date` | `String` | Optional | The date on which the transaction took place. This is the field used when searching for transactions by date and is generally the same as `transacted_at`, but uses `posted_at` as a fallback. | String getDate() | setDate(String date) |
| `Description` | `String` | Optional | A human-readable description of the transaction. | String getDescription() | setDescription(String description) |
| `ExtendedTransactionType` | `String` | Optional | The transaction type assigned by the partner. | String getExtendedTransactionType() | setExtendedTransactionType(String extendedTransactionType) |
| `Guid` | `String` | Optional | The unique identifier for the transaction. Defined by MX. | String getGuid() | setGuid(String guid) |
| `Id` | `String` | Optional | The unique partner-defined identifier for the transaction. | String getId() | setId(String id) |
| `IsBillPay` | `Boolean` | Optional | Indicates whether the transaction is a bill payment. | Boolean getIsBillPay() | setIsBillPay(Boolean isBillPay) |
| `IsDirectDeposit` | `Boolean` | Optional | Indicates whether the transaction is a direct deposit. | Boolean getIsDirectDeposit() | setIsDirectDeposit(Boolean isDirectDeposit) |
| `IsExpense` | `Boolean` | Optional | Indicates whether the transaction is an expense. | Boolean getIsExpense() | setIsExpense(Boolean isExpense) |
| `IsFee` | `Boolean` | Optional | Indicates whether the transaction is a fee. | Boolean getIsFee() | setIsFee(Boolean isFee) |
| `IsIncome` | `Boolean` | Optional | Indicates whether the transaction is income. | Boolean getIsIncome() | setIsIncome(Boolean isIncome) |
| `IsInternational` | `Boolean` | Optional | Indicates whether the transaction is international. If the data provider determines it isn't international then it will be `false`. It will be `null` if the data provider does not have this information. | Boolean getIsInternational() | setIsInternational(Boolean isInternational) |
| `IsManual` | `Boolean` | Optional | Indicates whether the transaction was manually created or belongs to a manual account. | Boolean getIsManual() | setIsManual(Boolean isManual) |
| `IsOverdraftFee` | `Boolean` | Optional | Indicates whether the transaction is an overdraft fee. | Boolean getIsOverdraftFee() | setIsOverdraftFee(Boolean isOverdraftFee) |
| `IsPayrollAdvance` | `Boolean` | Optional | Indicates whether the transaction is a payroll advance. | Boolean getIsPayrollAdvance() | setIsPayrollAdvance(Boolean isPayrollAdvance) |
| `IsRecurring` | `Boolean` | Optional | Deprecated. If required, reach out to MX to discuss an alternative. | Boolean getIsRecurring() | setIsRecurring(Boolean isRecurring) |
| `IsSubscription` | `Boolean` | Optional | Indicates whether the transaction is a subscription payment. | Boolean getIsSubscription() | setIsSubscription(Boolean isSubscription) |
| `Latitude` | `Double` | Optional | The latitude of the location where the transaction occurred. The number is a signed decimal (for example, Rio de Janeiro's latitude is -22.9027800 and Tokyo's latitude is 35.689488). | Double getLatitude() | setLatitude(Double latitude) |
| `LocalizedDescription` | `String` | Optional | A human-readable description of the transaction, provided in a local language. | String getLocalizedDescription() | setLocalizedDescription(String localizedDescription) |
| `LocalizedMemo` | `String` | Optional | Additional descriptive information about the transaction, provided in a local language. | String getLocalizedMemo() | setLocalizedMemo(String localizedMemo) |
| `Longitude` | `Double` | Optional | The longitude of the location where the transaction occurred. The number is a signed decimal (for example, Rio de Janeiro's longitude is -43.2075000 and Tokyo's longitude is 139.691706). | Double getLongitude() | setLongitude(Double longitude) |
| `MemberGuid` | `String` | Optional | The unique identifier for the member. Defined by MX. | String getMemberGuid() | setMemberGuid(String memberGuid) |
| `MemberIsManagedByUser` | `Boolean` | Optional | This indicates whether the member is managed by the user or the MX partner. Members created with the managed member feature will have this field set to `false`. | Boolean getMemberIsManagedByUser() | setMemberIsManagedByUser(Boolean memberIsManagedByUser) |
| `Memo` | `String` | Optional | Additional information about the transaction. | String getMemo() | setMemo(String memo) |
| `MerchantCategoryCode` | `Integer` | Optional | The ISO 18245 category code for the transaction. | Integer getMerchantCategoryCode() | setMerchantCategoryCode(Integer merchantCategoryCode) |
| `MerchantGuid` | `String` | Optional | The unique identifier for the merchant. Defined by MX. | String getMerchantGuid() | setMerchantGuid(String merchantGuid) |
| `MerchantLocationGuid` | `String` | Optional | The unique identifier for the merchant location. Defined by MX. | String getMerchantLocationGuid() | setMerchantLocationGuid(String merchantLocationGuid) |
| `Metadata` | `String` | Optional | Additional information you stored about the `transaction`. | String getMetadata() | setMetadata(String metadata) |
| `OriginalDescription` | `String` | Optional | The original description of the transaction as provided by our data feed. | String getOriginalDescription() | setOriginalDescription(String originalDescription) |
| `PostedAt` | `String` | Optional | The date and time the transaction was posted to the account. | String getPostedAt() | setPostedAt(String postedAt) |
| `Status` | [`Status`](../../doc/models/status.md) | Optional | The status of the transaction. Can be either `POSTED` or `PENDING`. | Status getStatus() | setStatus(Status status) |
| `TopLevelCategory` | `String` | Optional | The parent category assigned to this transaction's category. | String getTopLevelCategory() | setTopLevelCategory(String topLevelCategory) |
| `TransactedAt` | `String` | Optional | The date and time the transaction took place. | String getTransactedAt() | setTransactedAt(String transactedAt) |
| `Type` | [`Type`](../../doc/models/type.md) | Optional | The type of transaction. Can be either `CREDIT` or `DEBIT`. | Type getType() | setType(Type type) |
| `UpdatedAt` | `String` | Optional | The date and time the resource was last updated in ISO 8601 format with a timestamp.<br><br>For categories, this field will always be `null` when `is_default` is `true`. | String getUpdatedAt() | setUpdatedAt(String updatedAt) |
| `UserGuid` | `String` | Optional | The unique identifier for the user. Defined by MX. | String getUserGuid() | setUserGuid(String userGuid) |
| `UserId` | `String` | Optional | The unique partner-defined identifier for the user. | String getUserId() | setUserId(String userId) |
| `Classification` | [`Classification`](../../doc/models/classification.md) | Optional | - | Classification getClassification() | setClassification(Classification classification) |
| `Geolocation` | [`Geolocation`](../../doc/models/geolocation.md) | Optional | - | Geolocation getGeolocation() | setGeolocation(Geolocation geolocation) |
| `Merchant` | [`Merchant`](../../doc/models/merchant.md) | Optional | - | Merchant getMerchant() | setMerchant(Merchant merchant) |
| `RepeatingTransaction` | [`RepeatingTransaction`](../../doc/models/repeating-transaction.md) | Optional | - | RepeatingTransaction getRepeatingTransaction() | setRepeatingTransaction(RepeatingTransaction repeatingTransaction) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "account_guid": "ACT-06d7f44b-caae-0f6e-1384-01f52e75dcb1",
  "account_id": "account123",
  "amount": 61.11,
  "category": "Paycheck",
  "category_guid": "CAT-b6d61a19-30a7-e852-2703-bdfb4072289e",
  "created_at": "02/13/2025 18:08:00",
  "currency_code": "USD",
  "date": "2024-12-20",
  "description": "MX Technologies Payroll",
  "guid": "TRN-429ad9fe-a1d2-4559-8590-885b2603f0e1",
  "id": "1734681600000-178fa8095c154a55b9172f977b4c5f9a-0",
  "is_bill_pay": false,
  "is_direct_deposit": false,
  "is_expense": false,
  "is_fee": false,
  "is_income": true,
  "is_international": false,
  "is_manual": false,
  "is_overdraft_fee": false,
  "is_payroll_advance": false,
  "is_subscription": false,
  "localized_description": "This is a localized_description",
  "localized_memo": "This is a localized_memo",
  "member_guid": "MBR-7c6f361b-e582-15b6-60c0-358f12466b4b",
  "member_is_managed_by_user": true,
  "memo": "Transactions",
  "merchant_guid": "MCH-8cc3b01a-1c52-47d4-970d-30f8ee5566f1",
  "metadata": "some metadata",
  "original_description": "MX TECHNOLOGIES PAYMENT",
  "posted_at": "12/20/2024 12:00:00",
  "status": "POSTED",
  "top_level_category": "Income",
  "transacted_at": "12/20/2024 12:00:00",
  "type": "CREDIT",
  "updated_at": "02/13/2025 18:09:00",
  "user_guid": "USR-fa7537f3-48aa-a683-a02a-b18940482f54",
  "user_id": "u-1234",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

