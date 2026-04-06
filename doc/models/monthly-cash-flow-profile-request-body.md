
# Monthly Cash Flow Profile Request Body

*This model accepts additional fields of type Object.*

## Structure

`MonthlyCashFlowProfileRequestBody`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `MonthlyCashFlowProfile` | [`MonthlyCashFlowProfileRequest`](../../doc/models/monthly-cash-flow-profile-request.md) | Optional | - | MonthlyCashFlowProfileRequest getMonthlyCashFlowProfile() | setMonthlyCashFlowProfile(MonthlyCashFlowProfileRequest monthlyCashFlowProfile) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "monthly_cash_flow_profile": {
    "goals_contribution": 165.46,
    "uses_estimated_goals_contribution": false,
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

