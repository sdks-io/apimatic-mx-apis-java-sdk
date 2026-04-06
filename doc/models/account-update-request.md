
# Account Update Request

*This model accepts additional fields of type Object.*

## Structure

`AccountUpdateRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `AccountSubtype` | `String` | Optional | Can only be updated for manual accounts. | String getAccountSubtype() | setAccountSubtype(String accountSubtype) |
| `AccountType` | [`AccountType`](../../doc/models/account-type.md) | Optional | The type of account. Some account types may include subtypes. | AccountType getAccountType() | setAccountType(AccountType accountType) |
| `Apr` | `Double` | Optional | Can only be updated for manual accounts. The annual percentage rate associated with the `account`. | Double getApr() | setApr(Double apr) |
| `Apy` | `Double` | Optional | Can only be updated for manual accounts. The annual percentage yield associated with the `account`. | Double getApy() | setApy(Double apy) |
| `AvailableBalance` | `Double` | Optional | Can only be updated for manual accounts.<br><br>The balance that is available for use in asset accounts like checking and savings. | Double getAvailableBalance() | setAvailableBalance(Double availableBalance) |
| `Balance` | `Double` | Optional | Can only be updated for manual accounts. The current balance of the account. | Double getBalance() | setBalance(Double balance) |
| `CashSurrenderValue` | `Double` | Optional | Can only be updated for manual accounts. The sum of money paid to the policyholder or annuity holder in the event the policy is voluntarily terminated before it matures, or the insured event occurs. | Double getCashSurrenderValue() | setCashSurrenderValue(Double cashSurrenderValue) |
| `CreditLimit` | `Double` | Optional | Can only be updated for manual accounts. The credit limit associated with the `account`. | Double getCreditLimit() | setCreditLimit(Double creditLimit) |
| `CurrencyCode` | `String` | Optional | Can only be updated for manual accounts. The three-character ISO 4217 currency code, for example, `USD`. | String getCurrencyCode() | setCurrencyCode(String currencyCode) |
| `DeathBenefit` | `Integer` | Optional | Can only be updated for manual accounts. The amount paid to the beneficiary of the account upon death of the account owner. | Integer getDeathBenefit() | setDeathBenefit(Integer deathBenefit) |
| `InterestRate` | `Double` | Optional | Can only be updated for manual accounts. | Double getInterestRate() | setInterestRate(Double interestRate) |
| `IsBusiness` | `Boolean` | Optional | Can be updated for manual accounts and aggregated accounts. | Boolean getIsBusiness() | setIsBusiness(Boolean isBusiness) |
| `IsClosed` | `Boolean` | Optional | Can only be updated for manual accounts. | Boolean getIsClosed() | setIsClosed(Boolean isClosed) |
| `IsHidden` | `Boolean` | Optional | Can be updated for manual accounts and aggregated accounts. | Boolean getIsHidden() | setIsHidden(Boolean isHidden) |
| `LoanAmount` | `Double` | Optional | Can only be updated for manual accounts. | Double getLoanAmount() | setLoanAmount(Double loanAmount) |
| `Metadata` | `String` | Optional | Can only be updated for manual accounts. | String getMetadata() | setMetadata(String metadata) |
| `Name` | `String` | Optional | Can only be updated for manual accounts. | String getName() | setName(String name) |
| `Nickname` | `String` | Optional | Can only be updated for manual accounts. | String getNickname() | setNickname(String nickname) |
| `OriginalBalance` | `Double` | Optional | Can only be updated for manual accounts. | Double getOriginalBalance() | setOriginalBalance(Double originalBalance) |
| `PropertyType` | `String` | Optional | Can only be updated for manual accounts. | String getPropertyType() | setPropertyType(String propertyType) |
| `SkipWebhook` | `Boolean` | Optional | If set to `true`, prevents sending an account webhook for the update if that webhook type is enabled for you. | Boolean getSkipWebhook() | setSkipWebhook(Boolean skipWebhook) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "account_subtype": "PERSONAL",
  "account_type": "CHECKING",
  "apr": 5.25,
  "apy": 2.35,
  "available_balance": 1000.0,
  "balance": 1000,
  "cash_surrender_value": 1000,
  "credit_limit": 5000,
  "currency_code": "USD",
  "death_benefit": 1000,
  "interest_rate": 1,
  "is_business": false,
  "is_closed": false,
  "is_hidden": false,
  "loan_amount": 1000,
  "metadata": "some metadata",
  "name": "Test account 2",
  "nickname": "Swiss Account",
  "original_balance": 10,
  "property_type": "VEHICLE",
  "skip_webhook": true,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

