
# Statements Response Body

*This model accepts additional fields of type Object.*

## Structure

`StatementsResponseBody`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Statements` | [`List<StatementResponse>`](../../doc/models/statement-response.md) | Optional | - | List<StatementResponse> getStatements() | setStatements(List<StatementResponse> statements) |
| `Pagination` | [`PaginationResponse`](../../doc/models/pagination-response.md) | Optional | - | PaginationResponse getPagination() | setPagination(PaginationResponse pagination) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "statements": [
    {
      "account_guid": "account_guid4",
      "content_hash": "content_hash0",
      "created_at": "created_at6",
      "guid": "guid2",
      "member_guid": "member_guid2",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "account_guid": "account_guid4",
      "content_hash": "content_hash0",
      "created_at": "created_at6",
      "guid": "guid2",
      "member_guid": "member_guid2",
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

