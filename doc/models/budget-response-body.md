
# Budget Response Body

*This model accepts additional fields of type Object.*

## Structure

`BudgetResponseBody`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Budget` | [`BudgetResponse`](../../doc/models/budget-response.md) | Optional | - | BudgetResponse getBudget() | setBudget(BudgetResponse budget) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "budget": {
    "amount": 113.12,
    "category_guid": "category_guid6",
    "created_at": "created_at8",
    "guid": "guid4",
    "is_exceeded": false,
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

