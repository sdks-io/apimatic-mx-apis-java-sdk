
# Error

*This model accepts additional fields of type Object.*

## Structure

`Error`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `ErrorType` | `String` | Optional | The type of error that occurred. | String getErrorType() | setErrorType(String errorType) |
| `ErrorCode` | `String` | Optional | The specific error code. | String getErrorCode() | setErrorCode(String errorCode) |
| `ErrorMessage` | `String` | Optional | A human-readable message describing the error. | String getErrorMessage() | setErrorMessage(String errorMessage) |
| `UserMessage` | `String` | Optional | A human-readable message intended for the end user. | String getUserMessage() | setUserMessage(String userMessage) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "error_type": "MEMBER",
  "error_code": "REQUEST_FAILED",
  "error_message": "There was an error attempting to process your request. The Member was created but we were unable to fulfill the data request.",
  "user_message": "We're having trouble connecting right now. Please try again later.",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

