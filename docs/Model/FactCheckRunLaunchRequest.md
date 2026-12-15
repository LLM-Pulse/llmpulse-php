# FactCheckRunLaunchRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**project_id** | **int** | The project id to check |
**mode** | **string** | website (default) checks against the brand&#39;s website facts; fact_sheet checks against a custom fact sheet (requires fact_sheet_id) | [optional] [default to 'website']
**fact_sheet_id** | **int** | Required when mode is fact_sheet. Id from GET /fact_check/sheets | [optional]
**refresh_facts** | **bool** | When mode is website, force re-reading facts from the brand&#39;s website even if facts were read within the last 14 days | [optional] [default to false]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
