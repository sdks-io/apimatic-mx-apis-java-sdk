
# Date Range Category Totals Response

*This model accepts additional fields of type Object.*

## Structure

`DateRangeCategoryTotalsResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `CategoryGuid` | `String` | Optional | The unique identifier for the category. Defined by MX. | String getCategoryGuid() | setCategoryGuid(String categoryGuid) |
| `EndDate` | `Integer` | Optional | The Unix timestamp for the end date of the date range. | Integer getEndDate() | setEndDate(Integer endDate) |
| `StartDate` | `Integer` | Optional | The Unix timestamp for the start date of the date range. | Integer getStartDate() | setStartDate(Integer startDate) |
| `Total` | `Double` | Optional | The total amount for the category within the date range. | Double getTotal() | setTotal(Double total) |
| `UserGuid` | `String` | Optional | The unique identifier for the user. Defined by MX. | String getUserGuid() | setUserGuid(String userGuid) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "category_guid": "CAT-bf9f3294-4c40-1677-d269-54fbc189faf3",
  "end_date": 1466056800,
  "start_date": 1459490400,
  "total": 155.72,
  "user_guid": "USR-d8843e3e-7153-ce05-db54-fb3241c15d94",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

