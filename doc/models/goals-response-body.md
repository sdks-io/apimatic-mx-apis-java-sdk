
# Goals Response Body

*This model accepts additional fields of type Object.*

## Structure

`GoalsResponseBody`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Goals` | [`List<GoalsResponse>`](../../doc/models/goals-response.md) | Optional | - | List<GoalsResponse> getGoals() | setGoals(List<GoalsResponse> goals) |
| `Pagination` | [`PaginationResponse`](../../doc/models/pagination-response.md) | Optional | - | PaginationResponse getPagination() | setPagination(PaginationResponse pagination) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "goals": [
    {
      "account_guid": "account_guid6",
      "amount": 168.92,
      "current_amount": 5.7,
      "guid": "guid4",
      "goal_type_name": "SAVE_AMOUNT",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "account_guid": "account_guid6",
      "amount": 168.92,
      "current_amount": 5.7,
      "guid": "guid4",
      "goal_type_name": "SAVE_AMOUNT",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "account_guid": "account_guid6",
      "amount": 168.92,
      "current_amount": 5.7,
      "guid": "guid4",
      "goal_type_name": "SAVE_AMOUNT",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "pagination": {
    "current_page": 76,
    "per_page": 54,
    "total_entries": 184,
    "total_pages": 88,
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

