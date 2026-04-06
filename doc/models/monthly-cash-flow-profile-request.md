
# Monthly Cash Flow Profile Request

*This model accepts additional fields of type Object.*

## Structure

`MonthlyCashFlowProfileRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `GoalsContribution` | `Double` | Optional | The monthly dollar amount allocated for goals. | Double getGoalsContribution() | setGoalsContribution(Double goalsContribution) |
| `UsesEstimatedGoalsContribution` | `Boolean` | Optional | Determines if the user uses estimated goals contribution. | Boolean getUsesEstimatedGoalsContribution() | setUsesEstimatedGoalsContribution(Boolean usesEstimatedGoalsContribution) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "goals_contribution": 500.0,
  "uses_estimated_goals_contribution": false,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

