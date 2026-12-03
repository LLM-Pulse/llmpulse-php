# TrackingLocationListItem

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **int** |  |
**label** | **string** | Display label unique within the project |
**kind** | **string** | Location precision: city (~10 km), neighborhood (~1.5 km) or point (~300 m) |
**latitude** | **float** | Latitude in decimal degrees (-90 to 90), rounded to 6 decimal places |
**longitude** | **float** | Longitude in decimal degrees (-180 to 180), rounded to 6 decimal places |
**radius_m** | **int** | Radius in meters implied by kind (10000 for city, 1500 for neighborhood, 300 for point) |
**country_code** | **string** | ISO 3166-1 alpha-2 country code |
**region** | **string** | State, province or region name |
**city** | **string** | City name |
**district** | **string** | District or neighborhood name |
**postal_code** | **string** | Postal code |
**timezone** | **string** | IANA timezone identifier (e.g. Europe/Madrid) |
**prompts_count** | **int** | Active prompts attached to this location |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
