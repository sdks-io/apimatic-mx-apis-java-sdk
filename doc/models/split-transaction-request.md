
# Split Transaction Request

*This model accepts additional fields of type Object.*

## Structure

`SplitTransactionRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Amount` | `double` | Required | The amount of money you want to recategorize. | double getAmount() | setAmount(double amount) |
| `Description` | `String` | Optional | Description for the split transaction. | String getDescription() | setDescription(String description) |
| `CategoryGuid` | `String` | Optional | The unique identifier for the category. | String getCategoryGuid() | setCategoryGuid(String categoryGuid) |
| `Memo` | `String` | Optional | Memo for the split transaction | String getMemo() | setMemo(String memo) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "amount": 61.11,
  "description": "Chevron Gas",
  "category_guid": "CAT-b6d61a19-30a7-e852-2703-bdfb4072289e",
  "memo": "Chips and Soda",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

