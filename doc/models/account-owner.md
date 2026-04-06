
# Account Owner

*This model accepts additional fields of type Object.*

## Structure

`AccountOwner`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `AccountGuid` | `String` | Optional | The unique identifier for an account. Defined by MX. | String getAccountGuid() | setAccountGuid(String accountGuid) |
| `MemberGuid` | `String` | Optional | The unique identifier for the member. Defined by MX. | String getMemberGuid() | setMemberGuid(String memberGuid) |
| `UserGuid` | `String` | Optional | The unique identifier for the user. Defined by MX. | String getUserGuid() | setUserGuid(String userGuid) |
| `Guid` | `String` | Optional | The unique identifier for an account owner. Defined by MX. | String getGuid() | setGuid(String guid) |
| `OwnerName` | `String` | Optional | The account owner's name. | String getOwnerName() | setOwnerName(String ownerName) |
| `Address` | `String` | Optional | The account owner's street address. | String getAddress() | setAddress(String address) |
| `City` | `String` | Optional | The account owner's city. | String getCity() | setCity(String city) |
| `State` | `String` | Optional | The account owner's state. | String getState() | setState(String state) |
| `PostalCode` | `String` | Optional | The account owner's postal code. | String getPostalCode() | setPostalCode(String postalCode) |
| `Country` | `String` | Optional | The country name. | String getCountry() | setCountry(String country) |
| `Email` | `String` | Optional | The email address associated with the account. | String getEmail() | setEmail(String email) |
| `Phone` | `String` | Optional | The phone number associated with the account owner. | String getPhone() | setPhone(String phone) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "account_guid": "ACT-06d7f44b-caae-0f6e-1384-01f52e75dcb1",
  "member_guid": "MBR-7c6f361b-e582-15b6-60c0-358f12466b4b",
  "user_guid": "USR-fa7537f3-48aa-a683-a02a-b18940482f54",
  "guid": "AOW-e9f9cd45-7d14-4fbf-b23c-7f4a6d7671d6",
  "owner_name": "Janita Pollich",
  "address": "3541 Adrian Street",
  "city": "North Kishaberg",
  "state": "Maine",
  "postal_code": "45054-7764",
  "country": "US",
  "email": "example@example.com",
  "phone": "676-932-5861",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

