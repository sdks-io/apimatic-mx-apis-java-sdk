
# Credit Card Product

*This model accepts additional fields of type Object.*

## Structure

`CreditCardProduct`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `AnnualFee` | `Double` | Optional | The annual fee associated with the `credit_card_product`. | Double getAnnualFee() | setAnnualFee(Double annualFee) |
| `DurationOfIntroductoryRateOnBalanceTransfer` | `Integer` | Optional | The duration of an introductory rate on balance transfers, given in months. | Integer getDurationOfIntroductoryRateOnBalanceTransfer() | setDurationOfIntroductoryRateOnBalanceTransfer(Integer durationOfIntroductoryRateOnBalanceTransfer) |
| `DurationOfIntroductoryRateOnPurchases` | `Integer` | Optional | - | Integer getDurationOfIntroductoryRateOnPurchases() | setDurationOfIntroductoryRateOnPurchases(Integer durationOfIntroductoryRateOnPurchases) |
| `Guid` | `String` | Optional | Unique identifier for the account. Defined by MX. | String getGuid() | setGuid(String guid) |
| `HasCashbackRewards` | `Boolean` | Optional | Indicates if the credit card product has cashback rewards. | Boolean getHasCashbackRewards() | setHasCashbackRewards(Boolean hasCashbackRewards) |
| `HasOtherRewards` | `Boolean` | Optional | This indicates whether the credit card offers a rewards system that is different than standard cashback or travel rewards. | Boolean getHasOtherRewards() | setHasOtherRewards(Boolean hasOtherRewards) |
| `HasTravelRewards` | `Boolean` | Optional | This indicates whether the credit card offers travel rewards. | Boolean getHasTravelRewards() | setHasTravelRewards(Boolean hasTravelRewards) |
| `HasZeroIntroductoryAnnualFee` | `Boolean` | Optional | This indicates whether the credit card offers a limited time period where a membership fee is waived. | Boolean getHasZeroIntroductoryAnnualFee() | setHasZeroIntroductoryAnnualFee(Boolean hasZeroIntroductoryAnnualFee) |
| `HasZeroPercentIntroductoryRate` | `Boolean` | Optional | This indicates whether the credit card offers a zero percent introductory rate. | Boolean getHasZeroPercentIntroductoryRate() | setHasZeroPercentIntroductoryRate(Boolean hasZeroPercentIntroductoryRate) |
| `HasZeroPercentIntroductoryRateOnBalanceTransfer` | `Boolean` | Optional | This indicates that the credit card offers a zero percent rate when transferring a balance from a different credit card. | Boolean getHasZeroPercentIntroductoryRateOnBalanceTransfer() | setHasZeroPercentIntroductoryRateOnBalanceTransfer(Boolean hasZeroPercentIntroductoryRateOnBalanceTransfer) |
| `IsAcceptingApplicants` | `Boolean` | Optional | This indicates whether the financial institution is still accepting applicants for the credit card. | Boolean getIsAcceptingApplicants() | setIsAcceptingApplicants(Boolean isAcceptingApplicants) |
| `IsActiveCreditCardProduct` | `Boolean` | Optional | This indicates whether the credit card is still supported by the financial institution. | Boolean getIsActiveCreditCardProduct() | setIsActiveCreditCardProduct(Boolean isActiveCreditCardProduct) |
| `IsSmallBusinessCard` | `Boolean` | Optional | This indicates whether the credit card is associated with a small business. | Boolean getIsSmallBusinessCard() | setIsSmallBusinessCard(Boolean isSmallBusinessCard) |
| `Name` | `String` | Optional | The name associated with the `credit_card_product`. | String getName() | setName(String name) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "annual_fee": 45.0,
  "guid": "CCA-b5bcd822-6d01-4e23-b8d6-846a225e714a",
  "has_cashback_rewards": false,
  "has_other_rewards": true,
  "has_travel_rewards": true,
  "has_zero_introductory_annual_fee": true,
  "has_zero_percent_introductory_rate": false,
  "has_zero_percent_introductory_rate_on_balance_transfer": true,
  "is_accepting_applicants": true,
  "is_active_credit_card_product": true,
  "is_small_business_card": true,
  "name": "Credit Card",
  "duration_of_introductory_rate_on_balance_transfer": 162,
  "duration_of_introductory_rate_on_purchases": 206,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

