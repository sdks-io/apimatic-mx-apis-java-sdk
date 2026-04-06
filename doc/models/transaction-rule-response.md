
# Transaction Rule Response

*This model accepts additional fields of type Object.*

## Structure

`TransactionRuleResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `CategoryGuid` | `String` | Optional | The unique identifier for the category. Defined by MX. | String getCategoryGuid() | setCategoryGuid(String categoryGuid) |
| `CreatedAt` | `String` | Optional | The date and time the resource was created, represented in ISO 8601 format with a timestamp. | String getCreatedAt() | setCreatedAt(String createdAt) |
| `Description` | `String` | Optional | The matched transaction's `description` will be updated to the string provided here. | String getDescription() | setDescription(String description) |
| `Guid` | `String` | Optional | A unique identifier for the `transaction_rule`. Defined by MX. | String getGuid() | setGuid(String guid) |
| `MatchDescription` | `String` | Optional | A string used to find a transaction to which the rule will be applied. Transaction matching is based on a comparison of `match_description` to a transaction's cleansed description. | String getMatchDescription() | setMatchDescription(String matchDescription) |
| `UpdatedAt` | `String` | Optional | The date and time the resource was last updated in ISO 8601 format with a timestamp.<br><br>For categories, this field will always be `null` when `is_default` is `true`. | String getUpdatedAt() | setUpdatedAt(String updatedAt) |
| `UserGuid` | `String` | Optional | The unique identifier for the user. Defined by MX. | String getUserGuid() | setUserGuid(String userGuid) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "category_guid": "CAT-b6d61a19-30a7-e852-2703-bdfb4072289e",
  "created_at": "02/13/2025 18:08:00",
  "description": "Wal-mart food storage",
  "guid": "TXR-a080e0f9-a2d4-4d6f-9e03-672cc357a4d3",
  "match_description": "Wal-mart",
  "updated_at": "02/13/2025 18:09:00",
  "user_guid": "USR-fa7537f3-48aa-a683-a02a-b18940482f54",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

