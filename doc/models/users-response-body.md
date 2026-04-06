
# Users Response Body

*This model accepts additional fields of type Object.*

## Structure

`UsersResponseBody`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Users` | [`List<UserResponse>`](../../doc/models/user-response.md) | Optional | - | List<UserResponse> getUsers() | setUsers(List<UserResponse> users) |
| `Pagination` | [`PaginationResponse`](../../doc/models/pagination-response.md) | Optional | - | PaginationResponse getPagination() | setPagination(PaginationResponse pagination) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "users": [
    {
      "email": "email0",
      "guid": "guid0",
      "id": "id6",
      "is_disabled": false,
      "metadata": "metadata0",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "email": "email0",
      "guid": "guid0",
      "id": "id6",
      "is_disabled": false,
      "metadata": "metadata0",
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

