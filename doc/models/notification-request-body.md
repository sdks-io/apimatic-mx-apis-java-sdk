
# Notification Request Body

*This model accepts additional fields of type Object.*

## Structure

`NotificationRequestBody`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Notification` | [`NotificationRequest`](../../doc/models/notification-request.md) | Optional | - | NotificationRequest getNotification() | setNotification(NotificationRequest notification) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "notification": {
    "content": "content6",
    "subject": "subject4",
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

