
# Budget Create Request

*This model accepts additional fields of type Object.*

## Structure

`BudgetCreateRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `CategoryGuid` | `String` | Required | The unique identifier for the category. | String getCategoryGuid() | setCategoryGuid(String categoryGuid) |
| `ParentGuid` | `String` | Required | Unique identifier of the parent budget. This is only required when creating a budget on a sub-category. | String getParentGuid() | setParentGuid(String parentGuid) |
| `Amount` | `Integer` | Optional | Amount of the budget. | Integer getAmount() | setAmount(Integer amount) |
| `Metadata` | `String` | Optional | Additional information you can store on the `budget`. | String getMetadata() | setMetadata(String metadata) |
| `SkipWebhook` | `Boolean` | Optional | When set to true, this parameter will prevent a webhook from being triggered by the request. | Boolean getSkipWebhook() | setSkipWebhook(Boolean skipWebhook) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "category_guid": "CAT-b6d61a19-30a7-e852-2703-bdfb4072289e",
  "parent_guid": "BGT-6be44a91-e105-f68a-4770-8c7c0a5c9778",
  "amount": 1000,
  "metadata": "Additional information",
  "skip_webhook": true,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

