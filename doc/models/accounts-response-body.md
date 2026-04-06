
# Accounts Response Body

*This model accepts additional fields of type Object.*

## Structure

`AccountsResponseBody`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Accounts` | [`List<AccountResponse>`](../../doc/models/account-response.md) | Optional | - | List<AccountResponse> getAccounts() | setAccounts(List<AccountResponse> accounts) |
| `Pagination` | [`PaginationResponse`](../../doc/models/pagination-response.md) | Optional | - | PaginationResponse getPagination() | setPagination(PaginationResponse pagination) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "accounts": [
    {
      "account_number": "account_number0",
      "account_ownership": "UNKNOWN",
      "annuity_policy_to_date": "annuity_policy_to_date8",
      "annuity_provider": "annuity_provider0",
      "annuity_term_year": 166,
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

