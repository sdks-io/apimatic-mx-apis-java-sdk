
# Managed Member Create Request

*This model accepts additional fields of type Object.*

## Structure

`ManagedMemberCreateRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Id` | `String` | Optional | The unique partner-defined identifier for the member. | String getId() | setId(String id) |
| `InstitutionCode` | `String` | Required | The code identifying a financial institution. | String getInstitutionCode() | setInstitutionCode(String institutionCode) |
| `Metadata` | `String` | Optional | Additional information you can store about the `member`. | String getMetadata() | setMetadata(String metadata) |
| `Name` | `String` | Optional | The name of the `member`. | String getName() | setName(String name) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "id": "member123",
  "institution_code": "mxbank",
  "metadata": "some metadata",
  "name": "MX Bank",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

