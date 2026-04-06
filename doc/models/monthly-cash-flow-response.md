
# Monthly Cash Flow Response

*This model accepts additional fields of type Object.*

## Structure

`MonthlyCashFlowResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Guid` | `String` | Optional | Unique identifier for the monthly cash flow profile. Defined by MX. | String getGuid() | setGuid(String guid) |
| `UserGuid` | `String` | Optional | Unique identifier for the user the monthly cash flow profile is attached to. Defined by MX. | String getUserGuid() | setUserGuid(String userGuid) |
| `BudgetedIncome` | `Double` | Optional | The amount of the budgeted income for the user. | Double getBudgetedIncome() | setBudgetedIncome(Double budgetedIncome) |
| `BudgetedExpenses` | `Double` | Optional | The amount of the budgeted expenses for the user. | Double getBudgetedExpenses() | setBudgetedExpenses(Double budgetedExpenses) |
| `GoalsContribution` | `Double` | Optional | The monthly dollar amount allocated for goals. | Double getGoalsContribution() | setGoalsContribution(Double goalsContribution) |
| `EstimatedGoalsContribution` | `Double` | Optional | The estimated monthly dollar amount allocated for goals calculated from income and budgets. | Double getEstimatedGoalsContribution() | setEstimatedGoalsContribution(Double estimatedGoalsContribution) |
| `UsesEstimatedGoalsContribution` | `Boolean` | Optional | Indicates if the user uses estimated goals contribution. | Boolean getUsesEstimatedGoalsContribution() | setUsesEstimatedGoalsContribution(Boolean usesEstimatedGoalsContribution) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "guid": "MCF-4e431124-4a29-abf9-f059-ab232ac14dbf",
  "user_guid": "USR-6c83f63c-efcc-0189-3f14-100f0bad378a",
  "budgeted_income": 5000.0,
  "budgeted_expenses": 3500.0,
  "goals_contribution": 500.0,
  "uses_estimated_goals_contribution": false,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

