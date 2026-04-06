
# Account Response

*This model accepts additional fields of type Object.*

## Structure

`AccountResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `AccountNumber` | `String` | Optional | The account number associated with the account. This will typically be a masked or partial account number. | String getAccountNumber() | setAccountNumber(String accountNumber) |
| `AccountOwnership` | [`AccountOwnership`](../../doc/models/account-ownership.md) | Optional | The type of ownership associated with the account. `NULL` is returned if not received in the data feed. | AccountOwnership getAccountOwnership() | setAccountOwnership(AccountOwnership accountOwnership) |
| `AnnuityPolicyToDate` | `String` | Optional | The date until which the policy is in effect. | String getAnnuityPolicyToDate() | setAnnuityPolicyToDate(String annuityPolicyToDate) |
| `AnnuityProvider` | `String` | Optional | The provider of the insurance policy. | String getAnnuityProvider() | setAnnuityProvider(String annuityProvider) |
| `AnnuityTermYear` | `Integer` | Optional | The effective duration of an insurance policy (one year, five years, etc.). | Integer getAnnuityTermYear() | setAnnuityTermYear(Integer annuityTermYear) |
| `Apr` | `Double` | Optional | The annual percentage rate associated with the `account`. | Double getApr() | setApr(Double apr) |
| `Apy` | `Double` | Optional | The annual percentage yield associated with the `account`. | Double getApy() | setApy(Double apy) |
| `AvailableBalance` | `Double` | Optional | The balance that is available for use in asset accounts like checking and savings.<br><br>`PENDING` transactions are typically (not always) taken into account with the available balance.<br><br>`available_balance` will usually be a positive value for all account types, determined in the same way as the balance field. | Double getAvailableBalance() | setAvailableBalance(Double availableBalance) |
| `AvailableCredit` | `Double` | Optional | The amount of credit available for use in liability accounts like credit cards and lines of credit.<br><br>`PENDING` transactions are typically (not always) taken into account with available credit.<br><br>`available_credit` will usually be a positive value for all account types, determined in the same way as the `balance` field. | Double getAvailableCredit() | setAvailableCredit(Double availableCredit) |
| `Balance` | `Double` | Optional | The current balance of the account.<br><br>`PENDING` transactions are typically not taken into account with the current balance, but this may not always be the case.<br><br>The balance will usually be a positive value for all account types. Asset-type accounts (`CHECKING`, `SAVINGS`, `INVESTMENT`) may have a negative balance if they are in overdraft.<br><br>Debt-type accounts (`CREDIT_CARD`, `LOAN`, `LINE_OF_CREDIT`, `MORTGAGE`) may have a negative balance if they are overpaid. | Double getBalance() | setBalance(Double balance) |
| `CashBalance` | `Double` | Optional | The cash balance of the `account`. | Double getCashBalance() | setCashBalance(Double cashBalance) |
| `CashSurrenderValue` | `Double` | Optional | The sum of money paid to the policyholder or annuity holder in the event the policy is voluntarily terminated before it matures, or the insured event occurs. | Double getCashSurrenderValue() | setCashSurrenderValue(Double cashSurrenderValue) |
| `CreatedAt` | `String` | Optional | The date and time the account was created, represented in ISO 8601 format with a timestamp. | String getCreatedAt() | setCreatedAt(String createdAt) |
| `CreditLimit` | `Double` | Optional | The credit limit associated with the `account`. | Double getCreditLimit() | setCreditLimit(Double creditLimit) |
| `CurrencyCode` | `String` | Optional | The three-character ISO 4217 currency code, for example, `USD`. | String getCurrencyCode() | setCurrencyCode(String currencyCode) |
| `DayPaymentIsDue` | `Integer` | Optional | The day of the month the payment is due. For example, the 14th is passed as `14`. | Integer getDayPaymentIsDue() | setDayPaymentIsDue(Integer dayPaymentIsDue) |
| `DeathBenefit` | `Integer` | Optional | The amount paid to the beneficiary of the account upon death of the account owner. | Integer getDeathBenefit() | setDeathBenefit(Integer deathBenefit) |
| `FederalInsuranceStatus` | [`FederalInsuranceStatus`](../../doc/models/federal-insurance-status.md) | Optional | The federal insurance status of the account. Indicates whether the account is insured by the FDIC (banks) or NCUA (credit unions).<br><br>Returns an integer (`UNKNOWN_INSURED` = 0, `INSURED` = 1, `NOT_INSURED` = 2). | FederalInsuranceStatus getFederalInsuranceStatus() | setFederalInsuranceStatus(FederalInsuranceStatus federalInsuranceStatus) |
| `Guid` | `String` | Optional | Unique identifier for the account. Defined by MX. | String getGuid() | setGuid(String guid) |
| `Id` | `String` | Optional | The unique partner-defined identifier for the account. | String getId() | setId(String id) |
| `ImportedAt` | `String` | Optional | The date and time at which the `account` was last successfully aggregated and received data. | String getImportedAt() | setImportedAt(String importedAt) |
| `InterestRate` | `Double` | Optional | The interest rate associated with the account. | Double getInterestRate() | setInterestRate(Double interestRate) |
| `InstitutionCode` | `String` | Optional | The code identifying a financial institution. | String getInstitutionCode() | setInstitutionCode(String institutionCode) |
| `InsuredName` | `String` | Optional | The name of the insured person. | String getInsuredName() | setInsuredName(String insuredName) |
| `IsClosed` | `Boolean` | Optional | Indicates whether an account has been closed. Closed accounts will no longer update balance or transaction information. | Boolean getIsClosed() | setIsClosed(Boolean isClosed) |
| `IsHidden` | `Boolean` | Optional | Indicates whether the account is hidden. Hidden accounts can still have an active balance and receive transactions. Defaults to `false`. | Boolean getIsHidden() | setIsHidden(Boolean isHidden) |
| `IsManual` | `Boolean` | Optional | Indicates whether the transaction was manually created or belongs to a manual account. | Boolean getIsManual() | setIsManual(Boolean isManual) |
| `LastPayment` | `Double` | Optional | The amount of the most recent payment on the `account`. | Double getLastPayment() | setLastPayment(Double lastPayment) |
| `LastPaymentAt` | `String` | Optional | The date and time when the last payment was made, represented in ISO 8601 format with a timestamp. | String getLastPaymentAt() | setLastPaymentAt(String lastPaymentAt) |
| `LoanAmount` | `Double` | Optional | The amount of the loan associated with the `account`. | Double getLoanAmount() | setLoanAmount(Double loanAmount) |
| `MarginBalance` | `Double` | Optional | Represents the amount of debt the investor owes to the broker for the use of margin. It can be positive or negative, depending on the performance of the investments made with the borrowed funds. A positive margin balance indicates that the securities purchased on margin have increased in value, whereas a negative margin balance signifies that the securities have decreased in value. | Double getMarginBalance() | setMarginBalance(Double marginBalance) |
| `MaturesOn` | `String` | Optional | The date on which the `account` matures. | String getMaturesOn() | setMaturesOn(String maturesOn) |
| `MemberGuid` | `String` | Optional | The unique identifier for the member. Defined by MX. | String getMemberGuid() | setMemberGuid(String memberGuid) |
| `MemberId` | `String` | Optional | The unique, partner-defined, identifier for the member associated with this `account`. | String getMemberId() | setMemberId(String memberId) |
| `MemberIsManagedByUser` | `Boolean` | Optional | This indicates whether the member is managed by the user or the MX partner. Members created with the managed member feature will have this field set to `false`. | Boolean getMemberIsManagedByUser() | setMemberIsManagedByUser(Boolean memberIsManagedByUser) |
| `Metadata` | `String` | Optional | Additional information you stored about the `account`. | String getMetadata() | setMetadata(String metadata) |
| `MinimumBalance` | `Double` | Optional | The minimum balance associated with the `account`. | Double getMinimumBalance() | setMinimumBalance(Double minimumBalance) |
| `MinimumPayment` | `Double` | Optional | The minimum payment required for an account. This can apply to any debt account. | Double getMinimumPayment() | setMinimumPayment(Double minimumPayment) |
| `Name` | `String` | Optional | The human-readable name for the resource. | String getName() | setName(String name) |
| `Nickname` | `String` | Optional | An alternate name for the `account`. | String getNickname() | setNickname(String nickname) |
| `OriginalBalance` | `Double` | Optional | The original balance associated with the `account`. This will always be positive. | Double getOriginalBalance() | setOriginalBalance(Double originalBalance) |
| `PayOutAmount` | `Double` | Optional | The amount paid out to the insured individual or beneficiary under the conditions of the insurance policy. | Double getPayOutAmount() | setPayOutAmount(Double payOutAmount) |
| `PaymentDueAt` | `String` | Optional | The date and time at which the next payment is due on the `account`. | String getPaymentDueAt() | setPaymentDueAt(String paymentDueAt) |
| `PayoffBalance` | `Double` | Optional | The payoff balance for a debt `account`. This will normally be a positive number. | Double getPayoffBalance() | setPayoffBalance(Double payoffBalance) |
| `PremiumAmount` | `Double` | Optional | The insurance policy's premium amount. | Double getPremiumAmount() | setPremiumAmount(Double premiumAmount) |
| `PropertyType` | [`PropertyType`](../../doc/models/property-type.md) | Optional | Subtype if the account type is `PROPERTY`. This field should be ignored unless the type is set to `PROPERTY`. | PropertyType getPropertyType() | setPropertyType(PropertyType propertyType) |
| `RoutingNumber` | `String` | Optional | The routing number for the `account`. | String getRoutingNumber() | setRoutingNumber(String routingNumber) |
| `StartedOn` | `String` | Optional | The date on which the loan from a debt account started. | String getStartedOn() | setStartedOn(String startedOn) |
| `StatementBalance` | `Double` | Optional | The balance at the end of the account's last statement period. | Double getStatementBalance() | setStatementBalance(Double statementBalance) |
| `Subtype` | `String` | Optional | The account's subtype, for example, `PLAN_401_K`, `MONEY_MARKET`, or `HOME_EQUITY`. Each subtype belongs to an account `type`. For a full list of account subtypes and types, see [Accounts](/api-reference/platform-api/reference/accounts). | String getSubtype() | setSubtype(String subtype) |
| `TodayUglAmount` | `Double` | Optional | The unrealized gain/loss amount for the day for the account. | Double getTodayUglAmount() | setTodayUglAmount(Double todayUglAmount) |
| `TodayUglPercentage` | `Double` | Optional | The unrealized gain/loss percentage for the date for the account. | Double getTodayUglPercentage() | setTodayUglPercentage(Double todayUglPercentage) |
| `TotalAccountValue` | `Double` | Optional | The sum of the long and short positions, the sweep account and/or cash balance, and any margin debt associated with a particular account. This amount includes the market value of all positions held in the account and is reduced by any debit balance and the amount of short options positions that are "in the money". This may sum to a negative value, and it does not represent an account balance. | Double getTotalAccountValue() | setTotalAccountValue(Double totalAccountValue) |
| `TotalAccountValueUgl` | `Double` | Optional | The unrealized gains and losses represent the amount the account has gained or lost based on the purchase price. This is calculated by subtracting the purchase price from the current market value. It does not affect the account until the positions are sold and "realized". This may sum to a negative value, and it does not represent an account balance. | Double getTotalAccountValueUgl() | setTotalAccountValueUgl(Double totalAccountValueUgl) |
| `Type` | [`AccountType1`](../../doc/models/account-type-1.md) | Optional | The type of account. Some account types may include subtypes. | AccountType1 getType() | setType(AccountType1 type) |
| `UpdatedAt` | `String` | Optional | The date and time the resource was last updated in ISO 8601 format with a timestamp.<br><br>For categories, this field will always be `null` when `is_default` is `true`. | String getUpdatedAt() | setUpdatedAt(String updatedAt) |
| `UserGuid` | `String` | Optional | The unique identifier for the user. Defined by MX. | String getUserGuid() | setUserGuid(String userGuid) |
| `UserId` | `String` | Optional | The unique partner-defined identifier for the user. | String getUserId() | setUserId(String userId) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "account_number": "3331261",
  "account_ownership": "INDIVIDUAL",
  "annuity_policy_to_date": "2025-12-31",
  "annuity_provider": "Metlife",
  "annuity_term_year": 30,
  "apr": 1,
  "apy": 2.35,
  "available_balance": 1000,
  "available_credit": 4000,
  "balance": 1000,
  "cash_balance": 2500,
  "cash_surrender_value": 1000,
  "created_at": "02/13/2025 18:08:00",
  "credit_limit": 5000,
  "currency_code": "USD",
  "day_payment_is_due": 14,
  "death_benefit": 1000,
  "federal_insurance_status": "INSURED",
  "guid": "ACT-06d7f44b-caae-0f6e-1384-01f52e75dcb1",
  "id": "1040434698",
  "imported_at": "10/13/2015 17:57:37",
  "interest_rate": 3.25,
  "institution_code": "3af3685e-05d9-7060-359f-008d0755e993",
  "insured_name": "Tommy Shelby",
  "is_closed": false,
  "is_hidden": false,
  "is_manual": false,
  "last_payment": 100,
  "last_payment_at": "07/25/2023 17:14:46",
  "loan_amount": 1000,
  "margin_balance": 1000,
  "matures_on": "10/13/2015 17:57:37",
  "member_guid": "MBR-7c6f361b-e582-15b6-60c0-358f12466b4b",
  "member_id": "member123",
  "member_is_managed_by_user": false,
  "metadata": "some metadata",
  "minimum_balance": 100,
  "minimum_payment": 10,
  "name": "Test account 2",
  "nickname": "My Checking",
  "original_balance": 10,
  "pay_out_amount": 10,
  "payment_due_at": "10/13/2015 17:57:37",
  "payoff_balance": 10,
  "premium_amount": 1,
  "property_type": "VEHICLE",
  "routing_number": "68899990000000",
  "started_on": "10/13/2025 17:57:37",
  "statement_balance": 1000.5,
  "subtype": "MONEY_MARKET",
  "today_ugl_amount": 1000.5,
  "today_ugl_percentage": 6.9,
  "total_account_value": 1,
  "total_account_value_ugl": 1,
  "type": "CHECKING",
  "updated_at": "02/13/2025 18:09:00",
  "user_guid": "USR-fa7537f3-48aa-a683-a02a-b18940482f54",
  "user_id": "u-1234",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

