
# Spending Plan Response

*This model accepts additional fields of type Object.*

## Structure

`SpendingPlanResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `CreatedAt` | `String` | Optional | The date and time the spending plan was created, represented in ISO 8601 format with a timestamp. | String getCreatedAt() | setCreatedAt(String createdAt) |
| `CurrentIterationNumber` | `Integer` | Optional | The current active associated `spending_plan_iteration` number for a given `spending_plan`. | Integer getCurrentIterationNumber() | setCurrentIterationNumber(Integer currentIterationNumber) |
| `Guid` | `String` | Optional | The unique identifier for the `spending_plan`. Defined by MX. | String getGuid() | setGuid(String guid) |
| `UpdatedAt` | `String` | Optional | The date and time the resource was last updated in ISO 8601 format with a timestamp.<br><br>For categories, this field will always be `null` when `is_default` is `true`. | String getUpdatedAt() | setUpdatedAt(String updatedAt) |
| `UserGuid` | `String` | Optional | The unique identifier for the user. Defined by MX. | String getUserGuid() | setUserGuid(String userGuid) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "created_at": "02/13/2025 18:08:00",
  "current_iteration_number": 1,
  "guid": "SPL-e5f9a5bd-c5b3-4901-bdc0-62119b9db262",
  "updated_at": "02/13/2025 18:09:00",
  "user_guid": "USR-fa7537f3-48aa-a683-a02a-b18940482f54",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

