
# Micro Deposit

*This model accepts additional fields of type Object.*

## Structure

`MicroDeposit`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `AccountName` | `String` | Optional | The human-readable name for the account. | String getAccountName() | setAccountName(String accountName) |
| `AccountNumber` | `String` | Required | The account number associated with the account. This will typically be a masked or partial account number. | String getAccountNumber() | setAccountNumber(String accountNumber) |
| `AccountType` | [`AccountType`](../../doc/models/account-type.md) | Required | The type of account. Some account types may include subtypes. | AccountType getAccountType() | setAccountType(AccountType accountType) |
| `Email` | `String` | Optional | The email address associated with the account. | String getEmail() | setEmail(String email) |
| `FirstName` | `String` | Optional | The account owner's first name. This may also include a middle name. This field will be `null` unless name splitting has been enabled. Contact MX to have this feature enabled. | String getFirstName() | setFirstName(String firstName) |
| `LastName` | `String` | Optional | The last name of the account holder. | String getLastName() | setLastName(String lastName) |
| `RoutingNumber` | `String` | Required | The routing number for the `account`. | String getRoutingNumber() | setRoutingNumber(String routingNumber) |
| `ErrorMessage` | `String` | Optional | A message describing an error that occurred. | String getErrorMessage() | setErrorMessage(String errorMessage) |
| `Guid` | `String` | Optional | The unique identifier for the microdeposit. Defined by MX. | String getGuid() | setGuid(String guid) |
| `InstitutionCode` | `String` | Optional | The code identifying a financial institution. | String getInstitutionCode() | setInstitutionCode(String institutionCode) |
| `InstitutionName` | `String` | Optional | An easy-to-read name for an institution. May be `null` for institutions that are not in the MX system. | String getInstitutionName() | setInstitutionName(String institutionName) |
| `Status` | `String` | Optional | The name of the current status. See [Microdeposit Statuses](/api-reference/platform-api/reference/microdeposits#microdeposit-statuseses). | String getStatus() | setStatus(String status) |
| `UpdatedAt` | `String` | Optional | The date and time the resource was last updated in ISO 8601 format with a timestamp.<br><br>For categories, this field will always be `null` when `is_default` is `true`. | String getUpdatedAt() | setUpdatedAt(String updatedAt) |
| `VerifiedAt` | `String` | Optional | The date and time at which the microdeposit status changed from `DEPOSITED` to `VERIFIED`. | String getVerifiedAt() | setVerifiedAt(String verifiedAt) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "account_name": "My test account",
  "account_number": "3331261",
  "account_type": "CHECKING",
  "email": "example@example.com",
  "first_name": "Josh",
  "last_name": "Grobanne",
  "routing_number": "091000019",
  "guid": "MIC-09ba578e-8448-4f7f-89e1-b62ff2517edb",
  "institution_code": "mxbank",
  "institution_name": "MX Bank",
  "status": "INITIATED",
  "updated_at": "02/13/2025 18:09:00",
  "error_message": "error_message6",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

