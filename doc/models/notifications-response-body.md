
# Notifications Response Body

*This model accepts additional fields of type Object.*

## Structure

`NotificationsResponseBody`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Notifications` | [`List<NotificationResponse>`](../../doc/models/notification-response.md) | Optional | - | List<NotificationResponse> getNotifications() | setNotifications(List<NotificationResponse> notifications) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "notifications": [
    {
      "channel": "PUSH",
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
    {
      "channel": "PUSH",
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
    {
      "channel": "PUSH",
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
    }
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

