# LocationCreateRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**project_id** | **int** |  |
**query** | **string** | City name to resolve when an unambiguous match exists (alternative to latitude and longitude) | [optional]
**label** | **string** | Display label unique within the project (required when creating from coordinates; optional override when creating from query) | [optional]
**kind** | **string** | Location precision. Only city (~10 km) can be created; defaults to city | [optional]
**latitude** | **float** | Latitude in decimal degrees (-90 to 90). Required when query is omitted | [optional]
**longitude** | **float** | Longitude in decimal degrees (-180 to 180). Required when query is omitted | [optional]
**country_code** | **string** | ISO 3166-1 alpha-2 country code (defaults to the project country when creating from coordinates; narrows matches when creating from query) | [optional]
**region** | **string** | Optional state, province or region name | [optional]
**city** | **string** | Optional city name | [optional]
**district** | **string** | Optional district or neighborhood name (not stored for a city) | [optional]
**postal_code** | **string** | Optional postal code (not stored for a city) | [optional]
**timezone** | **string** | Optional IANA timezone identifier (e.g. America/New_York) | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
