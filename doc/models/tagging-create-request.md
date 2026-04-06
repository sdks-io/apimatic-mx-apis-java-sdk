
# Tagging Create Request

*This model accepts additional fields of type Object.*

## Structure

`TaggingCreateRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `TagGuid` | `String` | Required | The unique identifier for the tag. | String getTagGuid() | setTagGuid(String tagGuid) |
| `TransactionGuid` | `String` | Required | The unique identifier for the `transaction`. | String getTransactionGuid() | setTransactionGuid(String transactionGuid) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "tag_guid": "TAG-40faf068-abb4-405c-8f6a-e883ed541fff",
  "transaction_guid": "TRN-810828b0-5210-4878-9bd3-f4ce514f90c4",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

