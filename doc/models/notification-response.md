
# Notification Response

*This model accepts additional fields of type Object.*

## Structure

`NotificationResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Channel` | [`Channel`](../../doc/models/channel.md) | Optional | The way the notification will be delivered to the user.<br><br>All notifications created through the API will be of notification type `API_NOTIFICATION`, channel `PUSH`, and will not be associated to an entity. No other channels are supported. | Channel getChannel() | setChannel(Channel channel) |
| `Content` | `String` | Optional | The main body of the notification text sent to the user. | String getContent() | setContent(String content) |
| `CreatedAt` | `String` | Optional | The date and time the notification was created, represented in ISO 8601 format with a timestamp. | String getCreatedAt() | setCreatedAt(String createdAt) |
| `DeepLinkGuid` | `Object` | Optional | The unique identifier for objects that directly trigger a notification. For example, `TRANSACTION_FEE_CHARGE` and `TRANSACTION_EXPENSE_LARGE` notification types will have a transaction guid in this field. | Object getDeepLinkGuid() | setDeepLinkGuid(Object deepLinkGuid) |
| `DeliveredAt` | `Object` | Optional | Date and time the notification was delivered, represented in ISO 8601 format with timestamp. | Object getDeliveredAt() | setDeliveredAt(Object deliveredAt) |
| `EntityGuid` | `Object` | Optional | The unique identifier of the entity that the notification is attached to. | Object getEntityGuid() | setEntityGuid(Object entityGuid) |
| `Guid` | `Object` | Optional | Unique identifier for the notification. Defined by MX. | Object getGuid() | setGuid(Object guid) |
| `HasBeenDelivered` | `Object` | Optional | Indicates if the notification has been delivered to the user. | Object getHasBeenDelivered() | setHasBeenDelivered(Object hasBeenDelivered) |
| `HasBeenViewed` | `Object` | Optional | Indicates if the notification has been viewed by the user. | Object getHasBeenViewed() | setHasBeenViewed(Object hasBeenViewed) |
| `NotificationType` | `Object` | Optional | The type of notification. See [Notification Types](/api-reference/platform-api/reference/notifications-fields#notification-types). | Object getNotificationType() | setNotificationType(Object notificationType) |
| `Subject` | `Object` | Optional | The notification summary text. Usually the same text used for “in-app” or SMS notifications. | Object getSubject() | setSubject(Object subject) |
| `Threshold` | `Object` | Optional | - | Object getThreshold() | setThreshold(Object threshold) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "channel": "EMAIL",
  "content": "You're projected to spend $1,920.07 more than you've budgeted for Fees & Charges. You've already spent $325.67 of $716.00.",
  "created_at": "02/13/2025 18:08:00",
  "deep_link_guid": "BGT-e386a323-e452-47f2-b2fd-1ac3c18533de",
  "entity_guid": "BGT-e386a323-e452-47f2-b2fd-1ac3c18533de",
  "guid": "NTF-b53294f5-2356-4782-9f81-ae064c42b40a",
  "has_been_delivered": true,
  "has_been_viewed": false,
  "notification_type": 2,
  "subject": "Your Fees & Charges budget projection",
  "threshold": 325,
  "delivered_at": {
    "key1": "val1",
    "key2": "val2"
  },
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

