
# Managed Account Update Request Body

*This model accepts additional fields of type Object.*

## Structure

`ManagedAccountUpdateRequestBody`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Account` | [`ManagedAccountUpdateRequest`](../../doc/models/managed-account-update-request.md) | Optional | - | ManagedAccountUpdateRequest getAccount() | setAccount(ManagedAccountUpdateRequest account) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "account": {
    "account_number": "account_number0",
    "apr": 141.78,
    "apy": 30.58,
    "available_balance": 218.12,
    "available_credit": 34.14,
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

