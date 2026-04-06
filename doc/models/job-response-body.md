
# Job Response Body

*This model accepts additional fields of type Object.*

## Structure

`JobResponseBody`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Job` | [`JobResponse`](../../doc/models/job-response.md) | Optional | - | JobResponse getJob() | setJob(JobResponse job) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "job": {
    "created_at": "created_at4",
    "error_message": "error_message8",
    "error_message_code": "error_message_code4",
    "finished_at": "finished_at0",
    "institution_guid": "institution_guid2",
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

