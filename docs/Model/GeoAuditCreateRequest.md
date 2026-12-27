# GeoAuditCreateRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**project_id** | **int** |  |
**target** | **string** | The page URL to audit |
**audit_types** | **string[]** | One or more creatable audit types (content_readiness, discoverability); each becomes its own audit and starts its first run. Site-wide readiness, robots.txt, crawlability and schema are retired from GEO Audits and live under /agent_readiness |
**cadence** | **string** | once (default). Creatable audit types run once only; weekly and monthly cadences are rejected with 422 ERR_INVALID_PARAM | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
