
# Processor Owner Body

*This model accepts additional fields of type Object.*

## Structure

`ProcessorOwnerBody`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `AccountOwners` | [`List<AccountOwner>`](../../doc/models/account-owner.md) | Optional | - | List<AccountOwner> getAccountOwners() | setAccountOwners(List<AccountOwner> accountOwners) |
| `Pagination` | [`PaginationResponse`](../../doc/models/pagination-response.md) | Optional | - | PaginationResponse getPagination() | setPagination(PaginationResponse pagination) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "account_owners": [
    {
      "account_guid": "account_guid0",
      "member_guid": "member_guid8",
      "user_guid": "user_guid6",
      "guid": "guid8",
      "owner_name": "owner_name6",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "account_guid": "account_guid0",
      "member_guid": "member_guid8",
      "user_guid": "user_guid6",
      "guid": "guid8",
      "owner_name": "owner_name6",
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

