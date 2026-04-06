
# Budget Update Request

*This model accepts additional fields of type Object.*

## Structure

`BudgetUpdateRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Amount` | `Integer` | Optional | Amount of the budget. | Integer getAmount() | setAmount(Integer amount) |
| `Metadata` | `String` | Optional | Additional information you can store on the `budget`. | String getMetadata() | setMetadata(String metadata) |
| `SkipWebhook` | `Boolean` | Optional | When set to true, this parameter will prevent a webhook from being triggered by the request. | Boolean getSkipWebhook() | setSkipWebhook(Boolean skipWebhook) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "amount": 1000,
  "metadata": "Additional information",
  "skip_webhook": true,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

