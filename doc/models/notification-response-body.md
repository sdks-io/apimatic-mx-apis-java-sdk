
# Notification Response Body

*This model accepts additional fields of type Object.*

## Structure

`NotificationResponseBody`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Notification` | [`NotificationResponse`](../../doc/models/notification-response.md) | Optional | - | NotificationResponse getNotification() | setNotification(NotificationResponse notification) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "notification": {
    "channel": "EMAIL",
    "content": "content6",
    "created_at": "created_at0",
    "deep_link_guid": {
      "key1": "val1",
      "key2": "val2"
    },
    "delivered_at": {
      "key1": "val1",
      "key2": "val2"
    },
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

