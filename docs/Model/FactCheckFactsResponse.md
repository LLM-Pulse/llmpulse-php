# FactCheckFactsResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**project_id** | **int** |  |
**enabled** | **bool** |  |
**fact_sheet** | [**\LLMPulse\Model\FactCheckSheetRef**](FactCheckSheetRef.md) |  | [optional]
**filters** | [**\LLMPulse\Model\FactCheckFactsResponseFilters**](FactCheckFactsResponseFilters.md) |  | [optional]
**max_facts** | **int** |  | [optional]
**facts_status** | **string** |  | [optional]
**facts_refreshed_at** | **\DateTime** |  | [optional]
**total** | **int** |  |
**data** | [**\LLMPulse\Model\FactCheckFact[]**](FactCheckFact.md) |  |
**request_id** | **string** |  | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
