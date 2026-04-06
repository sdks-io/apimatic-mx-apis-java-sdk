
# Investment Holding Response

*This model accepts additional fields of type Object.*

## Structure

`InvestmentHoldingResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `AccountGuid` | `String` | Optional | The unique identifier for an account. Defined by MX. | String getAccountGuid() | setAccountGuid(String accountGuid) |
| `CostBasis` | `Double` | Optional | The original value of an asset for tax purposes, usually the purchase price, used to calculate capital gains or losses. Accumulated price. | Double getCostBasis() | setCostBasis(Double costBasis) |
| `CouponYield` | `String` | Optional | The rate of return the bonds coupon rate generates. | String getCouponYield() | setCouponYield(String couponYield) |
| `CurrencyCode` | `String` | Optional | The three-character ISO 4217 currency code, for example, `USD`. | String getCurrencyCode() | setCurrencyCode(String currencyCode) |
| `CurrentPrice` | `Double` | Optional | The present market price of a single unit of the holding (for example, stock price per share). | Double getCurrentPrice() | setCurrentPrice(Double currentPrice) |
| `DailyChange` | `Double` | Optional | The daily change in the `current_price` of the holding since the previous trading day. | Double getDailyChange() | setDailyChange(Double dailyChange) |
| `Description` | `String` | Optional | A brief description of the holding, such as the company name for stocks or the bond type for bonds. | String getDescription() | setDescription(String description) |
| `Expiration` | `String` | Optional | The expiration date associated with the holding. | String getExpiration() | setExpiration(String expiration) |
| `FaceValue` | `Double` | Optional | The nominal value of a bond or fixed-income security, paid to the holder at maturity. | Double getFaceValue() | setFaceValue(Double faceValue) |
| `Frequency` | `String` | Optional | The frequency of the interest paid on the bond (i.e. Annually, Monthly, etc.) | String getFrequency() | setFrequency(String frequency) |
| `Guid` | `String` | Optional | The unique identifier for the holding. Defined by MX. | String getGuid() | setGuid(String guid) |
| `MarketValue` | `Double` | Optional | The current market value of the holding, calculated as the current price times the number of units (shares) owned. | Double getMarketValue() | setMarketValue(Double marketValue) |
| `MaturityDate` | `String` | Optional | The maturity date associated with the holding. | String getMaturityDate() | setMaturityDate(String maturityDate) |
| `PercentageChange` | `Double` | Optional | The percent change in the `current_price` of the holding compared to a previous time period. It is the percentage change that reflects the `daily_change`. | Double getPercentageChange() | setPercentageChange(Double percentageChange) |
| `PurchasePrice` | `Double` | Optional | The average price paid for the holding. | Double getPurchasePrice() | setPurchasePrice(Double purchasePrice) |
| `Quantity` | `String` | Optional | The number of units of the holding owned (for example, number of shares of stock). | String getQuantity() | setQuantity(String quantity) |
| `Rate` | `Double` | Optional | The interest on the bond, subject to determining the payout amount of the bond. | Double getRate() | setRate(Double rate) |
| `StrikePrice` | `Double` | Optional | The strike price associated to the option. | Double getStrikePrice() | setStrikePrice(Double strikePrice) |
| `Symbol` | `String` | Optional | The ticker symbol or unique identifier of the holding, used in stock exchanges. | String getSymbol() | setSymbol(String symbol) |
| `Term` | `String` | Optional | The length of time until the bond's principal amount is due to be repaid. It is the period from when the bond is issued until it reaches its maturity date. | String getTerm() | setTerm(String term) |
| `TodayUglAmount` | `Double` | Optional | The unrealized gain/loss amount for today. | Double getTodayUglAmount() | setTodayUglAmount(Double todayUglAmount) |
| `TodayUglPercentage` | `Double` | Optional | The unrealized gain/loss percentage for today. | Double getTodayUglPercentage() | setTodayUglPercentage(Double todayUglPercentage) |
| `TotalUglAmount` | `Double` | Optional | The total unrealized gain/loss amount for an investment. | Double getTotalUglAmount() | setTotalUglAmount(Double totalUglAmount) |
| `TotalUglPercentage` | `Double` | Optional | The total unrealized gain/loss for the holding since it was acquired. | Double getTotalUglPercentage() | setTotalUglPercentage(Double totalUglPercentage) |
| `UnvestedQuantity` | `Double` | Optional | The number of units (for example, shares) of the holding that are not yet vested or owned outright by the holder. | Double getUnvestedQuantity() | setUnvestedQuantity(Double unvestedQuantity) |
| `UnvestedValue` | `Double` | Optional | The value of the portion of the holding that is unvested. | Double getUnvestedValue() | setUnvestedValue(Double unvestedValue) |
| `UserGuid` | `String` | Optional | The unique identifier for the user. Defined by MX. | String getUserGuid() | setUserGuid(String userGuid) |
| `VestedQuantity` | `Double` | Optional | The number of units (for example, shares) of the holding that are vested and fully owned by the holder. | Double getVestedQuantity() | setVestedQuantity(Double vestedQuantity) |
| `VestedValue` | `Double` | Optional | The value of the portion of the holding that is vested and fully owned by the holder. | Double getVestedValue() | setVestedValue(Double vestedValue) |
| `CreatedAt` | `String` | Optional | The date and time the investment holding was created, represented in ISO 8601 format with a timestamp. | String getCreatedAt() | setCreatedAt(String createdAt) |
| `CurrentPriceAsOf` | `String` | Optional | The date and time when the current price was last updated, represented in ISO 8601 format with a timestamp. | String getCurrentPriceAsOf() | setCurrentPriceAsOf(String currentPriceAsOf) |
| `IssueDate` | `String` | Optional | The date on which a security was issued or made available for sale. | String getIssueDate() | setIssueDate(String issueDate) |
| `VestingStartDate` | `String` | Optional | The date from which the vesting schedule for a holding begins. | String getVestingStartDate() | setVestingStartDate(String vestingStartDate) |
| `VestingEndDate` | `String` | Optional | The date from which the vesting schedule for a holding ends. | String getVestingEndDate() | setVestingEndDate(String vestingEndDate) |
| `PutOrCall` | `String` | Optional | States whether the option is a `PUT` or `CALL`. | String getPutOrCall() | setPutOrCall(String putOrCall) |
| `HoldingType` | `String` | Optional | The type of investment (e.g., equity, fixed income, mutual fund, etc.) | String getHoldingType() | setHoldingType(String holdingType) |
| `TermUnit` | `String` | Optional | The unit type of the term associated to the bond. (Year, Month, etc.) | String getTermUnit() | setTermUnit(String termUnit) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "account_guid": "ACT-06d7f44b-caae-0f6e-1384-01f52e75dcb1",
  "cost_basis": 827.0,
  "currency_code": "USD",
  "current_price": 15.0,
  "daily_change": 2.5,
  "description": "Guggenheim Defensive Equity ETF",
  "face_value": 1000,
  "frequency": "ANNUALLY",
  "guid": "HOL-d65683e8-9eab-26bb-bcfd-ced159c9abe2",
  "market_value": 989.5,
  "percentage_change": 0.2,
  "purchase_price": 26.3,
  "quantity": "5000.0",
  "symbol": "DEF",
  "today_ugl_amount": 200,
  "today_ugl_percentage": 0.27,
  "total_ugl_amount": 20000,
  "total_ugl_percentage": 26.67,
  "user_guid": "USR-fa7537f3-48aa-a683-a02a-b18940482f54",
  "created_at": "02/13/2025 18:08:00",
  "current_price_as_of": "11/06/2023 00:00:00",
  "issue_date": "2015-08-15",
  "holding_type": "MUTUAL_FUND",
  "coupon_yield": "coupon_yield2",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

