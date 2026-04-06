
# Member Update Request

*This model accepts additional fields of type Object.*

## Structure

`MemberUpdateRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `BackgroundAggregationIsDisabled` | `Boolean` | Optional | Indicates whether background aggregation is disabled for the `member`. | Boolean getBackgroundAggregationIsDisabled() | setBackgroundAggregationIsDisabled(Boolean backgroundAggregationIsDisabled) |
| `Credentials` | [`List<CredentialRequest>`](../../doc/models/credential-request.md) | Optional | - | List<CredentialRequest> getCredentials() | setCredentials(List<CredentialRequest> credentials) |
| `Id` | `String` | Optional | The unique partner-defined identifier for the member. | String getId() | setId(String id) |
| `Metadata` | `String` | Optional | Additional information you can store about the `member`. | String getMetadata() | setMetadata(String metadata) |
| `UseCases` | [`List<UseCase>`](../../doc/models/use-case.md) | Optional | The use case associated with the member. Valid values are `PFM` and/or `MONEY_MOVEMENT`. Only set this if you've met with MX and have opted in to using this field. | List<UseCase> getUseCases() | setUseCases(List<UseCase> useCases) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "background_aggregation_is_disabled": false,
  "id": "unique_id",
  "metadata": "\\\"credentials_last_refreshed_at\\\": \\\"2015-10-15\\",
  "use_cases": [
    "PFM"
  ],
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
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

