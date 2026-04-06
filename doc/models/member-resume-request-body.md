
# Member Resume Request Body

*This model accepts additional fields of type Object.*

## Structure

`MemberResumeRequestBody`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Member` | [`MemberResumeRequest`](../../doc/models/member-resume-request.md) | Optional | - | MemberResumeRequest getMember() | setMember(MemberResumeRequest member) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "member": {
    "challenges": [
      {
        "guid": "guid2",
        "value": "value0",
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      }
    ],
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

