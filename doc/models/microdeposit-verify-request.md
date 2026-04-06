
# Microdeposit Verify Request

*This model accepts additional fields of type Object.*

## Structure

`MicrodepositVerifyRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `DepositAmount1` | `Double` | Optional | The amount of the first microdeposit sent for account verification. | Double getDepositAmount1() | setDepositAmount1(Double depositAmount1) |
| `DepositAmount2` | `Double` | Optional | The amount of the second microdeposit sent for account verification. | Double getDepositAmount2() | setDepositAmount2(Double depositAmount2) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "deposit_amount_1": 0.12,
  "deposit_amount_2": 0.15,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

