
# Member Update Request Body

*This model accepts additional fields of type Object.*

## Structure

`MemberUpdateRequestBody`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Member` | [`MemberUpdateRequest`](../../doc/models/member-update-request.md) | Optional | - | MemberUpdateRequest getMember() | setMember(MemberUpdateRequest member) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "member": {
    "background_aggregation_is_disabled": false,
    "credentials": [
      {
        "guid": "guid0",
        "value": "value8",
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      {
        "guid": "guid0",
        "value": "value8",
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      }
    ],
    "id": "id6",
    "metadata": "metadata0",
    "use_cases": [
      "MONEY_MOVEMENT"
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

