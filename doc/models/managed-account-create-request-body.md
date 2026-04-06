
# Managed Account Create Request Body

*This model accepts additional fields of type Object.*

## Structure

`ManagedAccountCreateRequestBody`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Account` | [`ManagedAccountCreateRequest`](../../doc/models/managed-account-create-request.md) | Optional | - | ManagedAccountCreateRequest getAccount() | setAccount(ManagedAccountCreateRequest account) |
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
    "balance": 51.24,
    "id": "id0",
    "name": "name0",
    "type": "type0",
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

