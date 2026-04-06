
# Update Goal Request

*This model accepts additional fields of type Object.*

## Structure

`UpdateGoalRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `AccountGuid` | `String` | Optional | The unique identifier for an account. Defined by MX. | String getAccountGuid() | setAccountGuid(String accountGuid) |
| `Amount` | `Double` | Optional | The amount of the `goal`. | Double getAmount() | setAmount(Double amount) |
| `GoalTypeName` | [`GoalTypeName`](../../doc/models/goal-type-name.md) | Optional | The type of goal. Can be `SAVE_AMOUNT` or `PAYOFF`. | GoalTypeName getGoalTypeName() | setGoalTypeName(GoalTypeName goalTypeName) |
| `MetaTypeName` | `String` | Optional | The category of the goal. | String getMetaTypeName() | setMetaTypeName(String metaTypeName) |
| `Name` | `String` | Optional | The name of the goal. | String getName() | setName(String name) |
| `CompletedAt` | `String` | Optional | Date and time the `goal` was completed, represented in ISO 8601 format with a timestamp. | String getCompletedAt() | setCompletedAt(String completedAt) |
| `HasBeenSpent` | `Boolean` | Optional | Determines if the goal has been spent. | Boolean getHasBeenSpent() | setHasBeenSpent(Boolean hasBeenSpent) |
| `IsComplete` | `Boolean` | Optional | Determines if the goal is complete. | Boolean getIsComplete() | setIsComplete(Boolean isComplete) |
| `Metadata` | `String` | Optional | Additional information you can store about the `goal`. | String getMetadata() | setMetadata(String metadata) |
| `Position` | `Integer` | Optional | The priority of the `goal` in relation to multiple goals. | Integer getPosition() | setPosition(Integer position) |
| `TargetedToCompleteAt` | `String` | Optional | Date and time the goal is to complete. Intended for users to set their own goal completion dates. | String getTargetedToCompleteAt() | setTargetedToCompleteAt(String targetedToCompleteAt) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "account_guid": "ACT-06d7f44b-caae-0f6e-1384-01f52e75dcb1",
  "amount": 4500.0,
  "goal_type_name": "SAVE_AMOUNT",
  "meta_type_name": "VACATION",
  "name": "Save for Europe",
  "completed_at": "08/15/2025 10:30:00",
  "has_been_spent": false,
  "is_complete": false,
  "metadata": "Additional information",
  "position": 3,
  "targeted_to_complete_at": "2026-12-08 00:00:00.000000",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

