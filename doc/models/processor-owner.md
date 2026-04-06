
# Processor Owner

*This model accepts additional fields of type Object.*

## Structure

`ProcessorOwner`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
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

