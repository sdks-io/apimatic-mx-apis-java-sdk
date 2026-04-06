
# Notification Request

*This model accepts additional fields of type Object.*

## Structure

`NotificationRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Content` | `String` | Required | The main body of the notification text sent to the user. | String getContent() | setContent(String content) |
| `Subject` | `String` | Required | The notification summary text. Usually the same text used for “in-app” or SMS notifications. | String getSubject() | setSubject(String subject) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "content": "You're projected to spend $1,920.07 more than you've budgeted for Fees & Charges. You've already spent $325.67 of $716.00.",
  "subject": "Monthly Budget Report",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

