
# Member Response with Job Error Body

*This model accepts additional fields of type Object.*

## Structure

`MemberResponseWithJobErrorBody`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Member` | [`MemberResponseWithJobError`](../../doc/models/member-response-with-job-error.md) | Optional | - | MemberResponseWithJobError getMember() | setMember(MemberResponseWithJobError member) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "member": {
    "aggregated_at": "aggregated_at6",
    "background_aggregation_is_disabled": false,
    "connection_status": "CONNECTED",
    "connection_status_message": "connection_status_message8",
    "error": {
      "error_type": "error_type2",
      "error_code": "error_code6",
      "error_message": "error_message6",
      "user_message": "user_message2",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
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

