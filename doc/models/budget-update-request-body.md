
# Budget Update Request Body

*This model accepts additional fields of type Object.*

## Structure

`BudgetUpdateRequestBody`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Budget` | [`BudgetUpdateRequest`](../../doc/models/budget-update-request.md) | Optional | - | BudgetUpdateRequest getBudget() | setBudget(BudgetUpdateRequest budget) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "budget": {
    "amount": 48,
    "metadata": "metadata6",
    "skip_webhook": false,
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

