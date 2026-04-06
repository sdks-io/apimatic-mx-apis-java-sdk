
# Repeating Transaction

*This model accepts additional fields of type Object.*

## Structure

`RepeatingTransaction`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `RepeatingTransactionType` | [`RepeatingTransactionType`](../../doc/models/repeating-transaction-type.md) | Optional | The type of repeating transaction. | RepeatingTransactionType getRepeatingTransactionType() | setRepeatingTransactionType(RepeatingTransactionType repeatingTransactionType) |
| `RecurrenceType` | [`RecurrenceType`](../../doc/models/recurrence-type.md) | Optional | The recurrence type of the repeating transaction. | RecurrenceType getRecurrenceType() | setRecurrenceType(RecurrenceType recurrenceType) |
| `Guid` | `String` | Optional | The unique identifier for the repeating transaction. Defined by MX. | String getGuid() | setGuid(String guid) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "guid": "RPT-065b8b1d-826a-45ce-8487-60ca1510e72a",
  "repeating_transaction_type": "BILL",
  "recurrence_type": "EVERY_OTHER_WEEK",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

