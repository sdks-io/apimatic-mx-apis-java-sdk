
# Date Range

Only use this option if the `widget_type` is set to `spending_widget`. When used with the Legacy Spending widget, used to filter by date range. Set the `date_range` using `start_date` (string) and `end_date` (string).

*This model accepts additional fields of type Object.*

## Structure

`DateRange`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `StartDate` | `String` | Optional | The start date of the range in `YYYY-MM-DD` format. | String getStartDate() | setStartDate(String startDate) |
| `EndDate` | `String` | Optional | The end date of the range in `YYYY-MM-DD` format. | String getEndDate() | setEndDate(String endDate) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "start_date": "2023-01-01",
  "end_date": "2023-12-31",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

