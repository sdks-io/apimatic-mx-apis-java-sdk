
# Credentials Response Body

*This model accepts additional fields of type Object.*

## Structure

`CredentialsResponseBody`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Credentials` | [`List<CredentialResponse>`](../../doc/models/credential-response.md) | Optional | - | List<CredentialResponse> getCredentials() | setCredentials(List<CredentialResponse> credentials) |
| `Pagination` | [`PaginationResponse`](../../doc/models/pagination-response.md) | Optional | - | PaginationResponse getPagination() | setPagination(PaginationResponse pagination) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "credentials": [
    {
      "display_order": 92,
      "field_name": "field_name0",
      "field_type": "field_type6",
      "guid": "guid0",
      "label": "label6",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "display_order": 92,
      "field_name": "field_name0",
      "field_type": "field_type6",
      "guid": "guid0",
      "label": "label6",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "display_order": 92,
      "field_name": "field_name0",
      "field_type": "field_type6",
      "guid": "guid0",
      "label": "label6",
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

