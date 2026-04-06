
# Enhance Transaction Response

*This model accepts additional fields of type Object.*

## Structure

`EnhanceTransactionResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Amount` | `Double` | Optional | The monetary amount of the `transaction`. | Double getAmount() | setAmount(Double amount) |
| `CategorizedBy` | `Integer` | Optional | The method used to determine the category assigned to the transaction. | Integer getCategorizedBy() | setCategorizedBy(Integer categorizedBy) |
| `Category` | `String` | Optional | The category of the `transaction`. | String getCategory() | setCategory(String category) |
| `CategoryGuid` | `String` | Optional | The unique identifier for the category. Defined by MX. | String getCategoryGuid() | setCategoryGuid(String categoryGuid) |
| `DescribedBy` | `Integer` | Optional | The method used to describe the `transaction`. | Integer getDescribedBy() | setDescribedBy(Integer describedBy) |
| `Description` | `String` | Optional | A human-readable version of the `original_description` field. This is provided by the MX Platform. | String getDescription() | setDescription(String description) |
| `ExtendedTransactionType` | `String` | Optional | The transaction type assigned by the partner. | String getExtendedTransactionType() | setExtendedTransactionType(String extendedTransactionType) |
| `Id` | `String` | Optional | The unique partner-defined identifier for the transaction. | String getId() | setId(String id) |
| `IsBillPay` | `Boolean` | Optional | Indicates whether the transaction is a bill payment. | Boolean getIsBillPay() | setIsBillPay(Boolean isBillPay) |
| `IsDirectDeposit` | `Boolean` | Optional | Indicates whether the transaction is a direct deposit. | Boolean getIsDirectDeposit() | setIsDirectDeposit(Boolean isDirectDeposit) |
| `IsExpense` | `Boolean` | Optional | Indicates whether the transaction is an expense. | Boolean getIsExpense() | setIsExpense(Boolean isExpense) |
| `IsFee` | `Boolean` | Optional | Indicates whether the transaction is a fee. | Boolean getIsFee() | setIsFee(Boolean isFee) |
| `IsIncome` | `Boolean` | Optional | Indicates whether the transaction is income. | Boolean getIsIncome() | setIsIncome(Boolean isIncome) |
| `IsInternational` | `Boolean` | Optional | Indicates whether the transaction is international. If the data provider determines it isn't international then it will be `false`. It will be `null` if the data provider does not have this information. | Boolean getIsInternational() | setIsInternational(Boolean isInternational) |
| `IsOverdraftFee` | `Boolean` | Optional | Indicates whether the transaction is an overdraft fee. | Boolean getIsOverdraftFee() | setIsOverdraftFee(Boolean isOverdraftFee) |
| `IsPayrollAdvance` | `Boolean` | Optional | Indicates whether the transaction is a payroll advance. | Boolean getIsPayrollAdvance() | setIsPayrollAdvance(Boolean isPayrollAdvance) |
| `IsSubscription` | `Boolean` | Optional | Indicates whether the transaction is a subscription payment. | Boolean getIsSubscription() | setIsSubscription(Boolean isSubscription) |
| `Memo` | `String` | Optional | This field contains additional descriptive information about the `transaction`. | String getMemo() | setMemo(String memo) |
| `MerchantCategoryCode` | `Integer` | Optional | The ISO 18245 category code for the `transaction`. | Integer getMerchantCategoryCode() | setMerchantCategoryCode(Integer merchantCategoryCode) |
| `MerchantGuid` | `String` | Optional | The unique identifier for the merchant associated with this `transaction`. Defined by MX. | String getMerchantGuid() | setMerchantGuid(String merchantGuid) |
| `MerchantLocationGuid` | `String` | Optional | The unique identifier for the `merchant_location` associated with this `transaction`. Defined by MX. | String getMerchantLocationGuid() | setMerchantLocationGuid(String merchantLocationGuid) |
| `OriginalDescription` | `String` | Optional | The original description of the `transaction` as provided by our data feed. | String getOriginalDescription() | setOriginalDescription(String originalDescription) |
| `TopLevelCategoryGuid` | `String` | Optional | The unique identifier for the `top_level_category` associated with this `transaction`. Defined by MX. | String getTopLevelCategoryGuid() | setTopLevelCategoryGuid(String topLevelCategoryGuid) |
| `Type` | [`Type`](../../doc/models/type.md) | Optional | The type of transaction. Can be either `CREDIT` or `DEBIT`. | Type getType() | setType(Type type) |
| `UserGuid` | `String` | Optional | The unique identifier for the user. Defined by MX. | String getUserGuid() | setUserGuid(String userGuid) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "amount": 61.11,
  "categorized_by": 13,
  "category": "Paycheck",
  "category_guid": "CAT-b6d61a19-30a7-e852-2703-bdfb4072289e",
  "described_by": 6,
  "description": "Uber",
  "extended_transaction_type": "partner_transaction_type",
  "id": "ID-123",
  "is_bill_pay": false,
  "is_direct_deposit": false,
  "is_expense": false,
  "is_fee": false,
  "is_income": false,
  "is_international": false,
  "is_overdraft_fee": false,
  "is_payroll_advance": false,
  "is_subscription": false,
  "memo": "Additional-information*on_transaction",
  "merchant_category_code": 4121,
  "merchant_guid": "MCH-14f25b63-ef47-a38e-b2b6-d02b280b6e4e",
  "merchant_location_guid": "MCL-00024e59-18b5-4d79-b879-2a7896726fea",
  "original_description": "ubr* pending.uber.com",
  "top_level_category_guid": "CAT-9588eaad-90a4-bb5c-66c8-1812503d0db8",
  "type": "DEBIT",
  "user_guid": "USR-fa7537f3-48aa-a683-a02a-b18940482f54",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

