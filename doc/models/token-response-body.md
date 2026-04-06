
# Token Response Body

*This model accepts additional fields of type Object.*

## Structure

`TokenResponseBody`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Tokens` | [`List<TokenResponse>`](../../doc/models/token-response.md) | Optional | - | List<TokenResponse> getTokens() | setTokens(List<TokenResponse> tokens) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "tokens": [
    {
      "payment_processor_guid": "payment_processor_guid4",
      "expires_at": "expires_at8",
      "access_token": "access_token6",
      "active": false,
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

