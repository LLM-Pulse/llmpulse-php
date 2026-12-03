# FactCheckFactsResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**project_id** | **int** |  |
**enabled** | **bool** | Fact Check is on for the project. When false data is empty. |
**fact_sheet** | [**\LLMPulse\Model\FactCheckSheetRef**](FactCheckSheetRef.md) |  | [optional]
**filters** | [**\LLMPulse\Model\FactCheckFactsResponseFilters**](FactCheckFactsResponseFilters.md) |  | [optional]
**max_facts** | **int** | The most facts that can be active at once | [optional]
**facts_status** | **string** | idle, building, ready or failed, as in GET /fact_check/summary; null while Fact Check is off and for a fact sheet | [optional]
**facts_refreshed_at** | **\DateTime** |  | [optional]
**total** | **int** |  |
**data** | [**\LLMPulse\Model\FactCheckFact[]**](FactCheckFact.md) |  |
**request_id** | **string** |  | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
