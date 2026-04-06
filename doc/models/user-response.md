
# User Response

*This model accepts additional fields of type Object.*

## Structure

`UserResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Email` | `String` | Optional | The email address associated with the account. | String getEmail() | setEmail(String email) |
| `Guid` | `String` | Optional | The unique identifier for the user. Defined by MX. | String getGuid() | setGuid(String guid) |
| `Id` | `String` | Optional | The unique partner-defined identifier for the user. | String getId() | setId(String id) |
| `IsDisabled` | `Boolean` | Optional | Indicates whether the user has been disabled. Defaults to `false`. | Boolean getIsDisabled() | setIsDisabled(Boolean isDisabled) |
| `Metadata` | `String` | Optional | Additional information you stored about the `user`. | String getMetadata() | setMetadata(String metadata) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "email": "example@example.com",
  "guid": "USR-d74cb14f-fd0a-449f-991b-e0362a63d9c6",
  "id": "My-Unique-ID",
  "is_disabled": false,
  "metadata": "{\\\"first_name\\\": \\\"Steven\\\", \\\"last_name\\\": \\\"Universe\\\"}",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

