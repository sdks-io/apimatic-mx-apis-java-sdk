
# Account Owner Response

*This model accepts additional fields of type Object.*

## Structure

`AccountOwnerResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `AccountGuid` | `String` | Optional | The unique identifier for an account. Defined by MX. | String getAccountGuid() | setAccountGuid(String accountGuid) |
| `Address` | `String` | Optional | The account owner's street address. | String getAddress() | setAddress(String address) |
| `City` | `String` | Optional | The account owner's city. | String getCity() | setCity(String city) |
| `Country` | `String` | Optional | The account owner's country. | String getCountry() | setCountry(String country) |
| `Email` | `String` | Optional | The email address associated with the account. | String getEmail() | setEmail(String email) |
| `FirstName` | `String` | Optional | The account owner's first name. This may also include a middle name. This field will be `null` unless name splitting has been enabled. Contact MX to have this feature enabled. | String getFirstName() | setFirstName(String firstName) |
| `Guid` | `String` | Optional | Unique identifier for the account owner. Defined by MX. | String getGuid() | setGuid(String guid) |
| `LastName` | `String` | Optional | The last name of the account holder. | String getLastName() | setLastName(String lastName) |
| `MemberGuid` | `String` | Optional | The unique identifier for the member. Defined by MX. | String getMemberGuid() | setMemberGuid(String memberGuid) |
| `OwnerName` | `String` | Optional | The account owner's name. | String getOwnerName() | setOwnerName(String ownerName) |
| `Phone` | `String` | Optional | The account owner's phone number. | String getPhone() | setPhone(String phone) |
| `PostalCode` | `String` | Optional | The account owner's postal code. | String getPostalCode() | setPostalCode(String postalCode) |
| `State` | `String` | Optional | The account owner's state. | String getState() | setState(String state) |
| `UserGuid` | `String` | Optional | The unique identifier for the user. Defined by MX. | String getUserGuid() | setUserGuid(String userGuid) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "account_guid": "ACT-06d7f44b-caae-0f6e-1384-01f52e75dcb1",
  "address": "3541 Adrian Street",
  "city": "Middlesex",
  "country": "US",
  "email": "example@example.com",
  "first_name": "Josh",
  "guid": "ACO-63dc7714-6fc0-4aa2-a069-c06cdccd1af9",
  "last_name": "Smith",
  "member_guid": "MBR-7c6f361b-e582-15b6-60c0-358f12466b4b",
  "owner_name": "Josh Smith",
  "phone": "555-555-5555",
  "postal_code": "00000-0000",
  "state": "VA",
  "user_guid": "USR-fa7537f3-48aa-a683-a02a-b18940482f54",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

