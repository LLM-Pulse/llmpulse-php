# FactCheckSheetsResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**project_id** | **int** |  |
**enabled** | **bool** | Fact Check is on for the project. When false data is empty. |
**filters** | [**\LLMPulse\Model\FactCheckFactsResponseFilters**](FactCheckFactsResponseFilters.md) |  | [optional]
**page** | **int** |  | [optional]
**per_page** | **int** |  | [optional]
**total** | **int** |  |
**data** | [**\LLMPulse\Model\FactCheckSheet[]**](FactCheckSheet.md) |  |
**request_id** | **string** |  | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
