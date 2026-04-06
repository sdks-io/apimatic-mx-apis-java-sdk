
# Update Goal Request Body

*This model accepts additional fields of type Object.*

## Structure

`UpdateGoalRequestBody`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Goal` | [`UpdateGoalRequest`](../../doc/models/update-goal-request.md) | Optional | - | UpdateGoalRequest getGoal() | setGoal(UpdateGoalRequest goal) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "goal": {
    "account_guid": "account_guid8",
    "amount": 37.24,
    "goal_type_name": "SAVE_AMOUNT",
    "meta_type_name": "meta_type_name6",
    "name": "name2",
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

