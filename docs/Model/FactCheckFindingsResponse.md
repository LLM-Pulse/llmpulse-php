# FactCheckFindingsResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**project_id** | **int** |  |
**enabled** | **bool** | Fact Check is on for the project. When false data is empty. |
**from** | **\DateTime** |  | [optional]
**to** | **\DateTime** |  | [optional]
**filters** | [**\LLMPulse\Model\FactCheckFindingsResponseFilters**](FactCheckFindingsResponseFilters.md) |  | [optional]
**page** | **int** |  | [optional]
**per_page** | **int** |  | [optional]
**total** | **int** |  |
**data** | [**\LLMPulse\Model\FactCheckFindingsResponseDataInner[]**](FactCheckFindingsResponseDataInner.md) |  |
**request_id** | **string** |  | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
