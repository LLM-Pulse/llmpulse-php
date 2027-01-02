# MetricsFiltersEcho

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**metrics** | **string[]** | Requested metrics after alias resolution (mention_rate is echoed as visibility) | [optional]
**granularity** | **string** | day, week or month | [optional]
**model** | **string** | The model filter, or null when absent or not enabled for the project | [optional]
**collection_id** | **string** | The collection_id parameter as sent (one id or a comma-separated list) | [optional]
**collection_ids** | **int[]** |  | [optional]
**domains** | **string[]** |  | [optional]
**country_code** | **string** | Comma-separated country codes | [optional]
**location_id** | **string** | The location_id parameter as sent (one id, none, or a comma-separated list) | [optional]
**language_code** | **string** | Comma-separated language codes | [optional]
**prompt** | **int** | The prompt id filter | [optional]
**prompt_type** | **string** | Comma-separated prompt types | [optional]
**brand_kind** | **string** |  | [optional]
**competitors** | **int[]** | Competitor ids from the competitors parameter; empty when it was not given | [optional]
**include_project** | **bool** |  | [optional]
**query** | **string** | Only present when a query filter was given | [optional]
**source_type** | **string** | Only present when a source_type filter was given | [optional]
**inline_only** | **bool** | Only present when inline_only&#x3D;true was given | [optional]
**site_kind** | **string** | Only present when a site_kind filter was given | [optional]
**owner_type** | **string** | Only present when an owner_type filter was given | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
