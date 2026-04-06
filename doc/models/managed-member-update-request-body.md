
# Managed Member Update Request Body

*This model accepts additional fields of type Object.*

## Structure

`ManagedMemberUpdateRequestBody`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Member` | [`ManagedMemberUpdateRequest`](../../doc/models/managed-member-update-request.md) | Optional | - | ManagedMemberUpdateRequest getMember() | setMember(ManagedMemberUpdateRequest member) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "member": {
    "id": "id6",
    "metadata": "metadata0",
    "name": "name6",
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

