
# Pagination Response

*This model accepts additional fields of type Object.*

## Structure

`PaginationResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `CurrentPage` | `Integer` | Optional | The page delivered by the current response. | Integer getCurrentPage() | setCurrentPage(Integer currentPage) |
| `PerPage` | `Integer` | Optional | The number of records delivered with each page. | Integer getPerPage() | setPerPage(Integer perPage) |
| `TotalEntries` | `Integer` | Optional | The total number of records available. | Integer getTotalEntries() | setTotalEntries(Integer totalEntries) |
| `TotalPages` | `Integer` | Optional | The total number of pages available. | Integer getTotalPages() | setTotalPages(Integer totalPages) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "current_page": 1,
  "per_page": 25,
  "total_entries": 1,
  "total_pages": 1,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

