
# Transaction Rule Create Request Body

*This model accepts additional fields of type Object.*

## Structure

`TransactionRuleCreateRequestBody`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `TransactionRule` | [`TransactionRuleCreateRequest`](../../doc/models/transaction-rule-create-request.md) | Optional | - | TransactionRuleCreateRequest getTransactionRule() | setTransactionRule(TransactionRuleCreateRequest transactionRule) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "transaction_rule": {
    "category_guid": "category_guid4",
    "description": "description2",
    "match_description": "match_description0",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

