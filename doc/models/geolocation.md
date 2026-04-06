
# Geolocation

*This model accepts additional fields of type Object.*

## Structure

`Geolocation`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Country` | `String` | Optional | The country name. | String getCountry() | setCountry(String country) |
| `State` | `String` | Optional | - | String getState() | setState(String state) |
| `City` | `String` | Optional | The city name. | String getCity() | setCity(String city) |
| `PostalCode` | `String` | Optional | - | String getPostalCode() | setPostalCode(String postalCode) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "country": "US",
  "state": "UT",
  "city": "North Kishaberg",
  "postal code": "84043",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

