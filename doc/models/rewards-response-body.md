
# Rewards Response Body

*This model accepts additional fields of type Object.*

## Structure

`RewardsResponseBody`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Rewards` | [`List<Reward>`](../../doc/models/reward.md) | Optional | - | List<Reward> getRewards() | setRewards(List<Reward> rewards) |
| `Pagination` | [`PaginationResponse`](../../doc/models/pagination-response.md) | Optional | - | PaginationResponse getPagination() | setPagination(PaginationResponse pagination) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "rewards": [
    {
      "account_guid": "account_guid6",
      "member_guid": "member_guid4",
      "user_guid": "user_guid2",
      "balance_type": "balance_type4",
      "balance": 224.54,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "account_guid": "account_guid6",
      "member_guid": "member_guid4",
      "user_guid": "user_guid2",
      "balance_type": "balance_type4",
      "balance": 224.54,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "account_guid": "account_guid6",
      "member_guid": "member_guid4",
      "user_guid": "user_guid2",
      "balance_type": "balance_type4",
      "balance": 224.54,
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

