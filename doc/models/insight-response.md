
# Insight Response

*This model accepts additional fields of type Object.*

## Structure

`InsightResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `ActiveAt` | `String` | Optional | The date and time when the insight was activated, represented in ISO 8601 format with a timestamp. | String getActiveAt() | setActiveAt(String activeAt) |
| `ClientGuid` | `String` | Optional | The unique identifier for the client associated with the insight. Defined by MX. | String getClientGuid() | setClientGuid(String clientGuid) |
| `CreatedAt` | `String` | Optional | The date and time the insight was created, represented in ISO 8601 format with a timestamp. | String getCreatedAt() | setCreatedAt(String createdAt) |
| `CtaClickedAt` | `String` | Optional | The date and time when a call-to-action was clicked, represented in ISO 8601 format with a timestamp. | String getCtaClickedAt() | setCtaClickedAt(String ctaClickedAt) |
| `Description` | `String` | Optional | The human-readable information being delivered to the end user. | String getDescription() | setDescription(String description) |
| `Guid` | `String` | Optional | The unique identifier for the `insight`. Defined by MX. | String getGuid() | setGuid(String guid) |
| `HasAssociatedAccounts` | `Boolean` | Optional | Indicates whether there are accounts associated with the insight. | Boolean getHasAssociatedAccounts() | setHasAssociatedAccounts(Boolean hasAssociatedAccounts) |
| `HasAssociatedCategories` | `Boolean` | Optional | Indicates whether there are categories associated with the insight. | Boolean getHasAssociatedCategories() | setHasAssociatedCategories(Boolean hasAssociatedCategories) |
| `HasAssociatedMerchants` | `Boolean` | Optional | Indicates whether there are merchants associated with the insight. | Boolean getHasAssociatedMerchants() | setHasAssociatedMerchants(Boolean hasAssociatedMerchants) |
| `HasAssociatedScheduledPayments` | `Boolean` | Optional | Indicates whether there are scheduled payments associated with the insight. | Boolean getHasAssociatedScheduledPayments() | setHasAssociatedScheduledPayments(Boolean hasAssociatedScheduledPayments) |
| `HasAssociatedTransactions` | `Boolean` | Optional | Indicates whether there are transactions associated with the insight. | Boolean getHasAssociatedTransactions() | setHasAssociatedTransactions(Boolean hasAssociatedTransactions) |
| `HasBeenDisplayed` | `Boolean` | Optional | Indicates whether the insight has been shown to the end user. | Boolean getHasBeenDisplayed() | setHasBeenDisplayed(Boolean hasBeenDisplayed) |
| `IsDismissed` | `Boolean` | Optional | Indicates whether the insight has been dismissed by the user. | Boolean getIsDismissed() | setIsDismissed(Boolean isDismissed) |
| `MicroCallToAction` | `String` | Optional | A short call-to-action text for prompting user engagement. | String getMicroCallToAction() | setMicroCallToAction(String microCallToAction) |
| `MicroDescription` | `String` | Optional | A shorter version (300 characters or less) of `description`. This is the insight's description we display to the end user in the Micro Widget | String getMicroDescription() | setMicroDescription(String microDescription) |
| `MicroTitle` | `String` | Optional | A shorter version (60 characters or less) of `title`. This is the insight's title we display to the end user in the Micro Widget. For example, `Price Increase` or `Paycheck Deposit`. | String getMicroTitle() | setMicroTitle(String microTitle) |
| `Template` | `String` | Optional | A short label for the type of `insight` being delivered, for example, `SubscriptionPriceIncrease` or `MonthlyCategoryTotal`. | String getTemplate() | setTemplate(String template) |
| `Title` | `String` | Optional | The title for the specific `insight`, for example, `Price Increase` or `Paycheck Deposit`. | String getTitle() | setTitle(String title) |
| `UpdatedAt` | `String` | Optional | The date and time the resource was last updated in ISO 8601 format with a timestamp.<br><br>For categories, this field will always be `null` when `is_default` is `true`. | String getUpdatedAt() | setUpdatedAt(String updatedAt) |
| `UserGuid` | `String` | Optional | The unique identifier for the user. Defined by MX. | String getUserGuid() | setUserGuid(String userGuid) |
| `UserId` | `String` | Optional | The unique partner-defined identifier for the user. | String getUserId() | setUserId(String userId) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "active_at": "01/07/2022 12:00:00",
  "client_guid": "CLT-abcd-1234",
  "created_at": "02/13/2025 18:08:00",
  "cta_clicked_at": "01/13/2022 18:13:51",
  "description": "Gold's Gym charged you $36.71 more this month than normal. Did you upgrade your service?",
  "guid": "BET-abcd-1234",
  "has_associated_accounts": false,
  "has_associated_categories": false,
  "has_associated_merchants": false,
  "has_associated_scheduled_payments": false,
  "has_associated_transactions": true,
  "has_been_displayed": true,
  "is_dismissed": false,
  "micro_call_to_action": "Learn more",
  "micro_description": "Netflix charged you $5.00 more this month than normal.",
  "micro_title": "Price Increase",
  "template": "SubscriptionPriceIncrease",
  "title": "Price increase",
  "updated_at": "02/13/2025 18:09:00",
  "user_guid": "USR-fa7537f3-48aa-a683-a02a-b18940482f54",
  "user_id": "u-1234",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

