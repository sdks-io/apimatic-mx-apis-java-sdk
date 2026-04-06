
# Reward Response Body

*This model accepts additional fields of type Object.*

## Structure

`RewardResponseBody`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Reward` | [`Reward`](../../doc/models/reward.md) | Optional | - | Reward getReward() | setReward(Reward reward) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "reward": {
    "account_guid": "account_guid6",
    "member_guid": "member_guid4",
    "user_guid": "user_guid2",
    "balance_type": "balance_type4",
    "balance": 169.74,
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

