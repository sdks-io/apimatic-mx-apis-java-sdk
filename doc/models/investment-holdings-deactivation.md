
# Investment Holdings Deactivation

*This model accepts additional fields of type Object.*

## Structure

`InvestmentHoldingsDeactivation`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Message` | `Object` | Optional | - | Object getMessage() | setMessage(Object message) |
| `Status` | `Object` | Optional | - | Object getStatus() | setStatus(Object status) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "message": "Successfully deactivated user from billing",
  "status": 200,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

