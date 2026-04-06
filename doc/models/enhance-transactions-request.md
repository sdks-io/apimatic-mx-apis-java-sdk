
# Enhance Transactions Request

*This model accepts additional fields of type Object.*

## Structure

`EnhanceTransactionsRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Amount` | `Double` | Optional | The monetary amount of the `transaction`. | Double getAmount() | setAmount(Double amount) |
| `Description` | `String` | Required | The description of the `transaction` to be enhanced. | String getDescription() | setDescription(String description) |
| `ExtendedTransactionType` | `String` | Optional | The transaction type assigned by the partner. | String getExtendedTransactionType() | setExtendedTransactionType(String extendedTransactionType) |
| `Id` | `String` | Required | The unique partner-defined identifier for the `transaction`. | String getId() | setId(String id) |
| `Memo` | `String` | Optional | This field contains additional descriptive information about the `transaction`. | String getMemo() | setMemo(String memo) |
| `MerchantCategoryCode` | `Integer` | Optional | The ISO 18245 category code for the `transaction`. | Integer getMerchantCategoryCode() | setMerchantCategoryCode(Integer merchantCategoryCode) |
| `Type` | [`Type`](../../doc/models/type.md) | Optional | The type of transaction. Can be either `CREDIT` or `DEBIT`. | Type getType() | setType(Type type) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "amount": 61.11,
  "description": "ubr* pending.uber.com",
  "extended_transaction_type": "partner_transaction_type",
  "id": "ID-123",
  "memo": "Additional-information*on_transaction",
  "merchant_category_code": 4121,
  "type": "DEBIT",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

