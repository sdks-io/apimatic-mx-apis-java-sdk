
# Account Number

*This model accepts additional fields of type Object.*

## Structure

`AccountNumber`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `AccountGuid` | `String` | Optional | The unique identifier for an account. Defined by MX. | String getAccountGuid() | setAccountGuid(String accountGuid) |
| `MemberGuid` | `String` | Optional | The unique identifier for the member. Defined by MX. | String getMemberGuid() | setMemberGuid(String memberGuid) |
| `UserGuid` | `String` | Optional | The unique identifier for the user. Defined by MX. | String getUserGuid() | setUserGuid(String userGuid) |
| `AccountNumber` | `Long` | Optional | The banking account number associated with a particular account. | Long getAccountNumber() | setAccountNumber(Long accountNumber) |
| `Guid` | `String` | Optional | The unique identifier for the account number. Defined by MX. | String getGuid() | setGuid(String guid) |
| `InstitutionNumber` | `Object` | Optional | The three-digit number identifying a Canadian banking institution. | Object getInstitutionNumber() | setInstitutionNumber(Object institutionNumber) |
| `LoanGuarantor` | `Object` | Optional | The guarantor of the student loan. | Object getLoanGuarantor() | setLoanGuarantor(Object loanGuarantor) |
| `LoanReferenceNumber` | `Object` | Optional | The reference number for the student loan. | Object getLoanReferenceNumber() | setLoanReferenceNumber(Object loanReferenceNumber) |
| `PassedValidation` | `Object` | Optional | Indicates whether the account number has passed validation. | Object getPassedValidation() | setPassedValidation(Object passedValidation) |
| `RoutingNumber` | `Integer` | Optional | The routing number for the `account`. | Integer getRoutingNumber() | setRoutingNumber(Integer routingNumber) |
| `SequenceNumber` | `Object` | Optional | The sequence number for the account. | Object getSequenceNumber() | setSequenceNumber(Object sequenceNumber) |
| `TransitNumber` | `Object` | Optional | The five-digit number identifying the branch of a Canadian financial institution. | Object getTransitNumber() | setTransitNumber(Object transitNumber) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "account_guid": "ACT-06d7f44b-caae-0f6e-1384-01f52e75dcb1",
  "member_guid": "MBR-7c6f361b-e582-15b6-60c0-358f12466b4b",
  "user_guid": "USR-fa7537f3-48aa-a683-a02a-b18940482f54",
  "account_number": 6366816006,
  "guid": "ACN-68c0b681-78c2-4731-9b41-d6e8ae2846cf",
  "passed_validation": true,
  "routing_number": 242564563,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

