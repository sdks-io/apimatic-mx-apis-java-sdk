
# Microdeposit Verify Request Body

*This model accepts additional fields of type Object.*

## Structure

`MicrodepositVerifyRequestBody`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `MicroDeposit` | [`MicrodepositVerifyRequest`](../../doc/models/microdeposit-verify-request.md) | Optional | - | MicrodepositVerifyRequest getMicroDeposit() | setMicroDeposit(MicrodepositVerifyRequest microDeposit) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "micro_deposit": {
    "deposit_amount_1": 169.96,
    "deposit_amount_2": 236.94,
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

