
# Microdeposit Elements

*This model accepts additional fields of type Object.*

## Structure

`MicrodepositElements`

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
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

