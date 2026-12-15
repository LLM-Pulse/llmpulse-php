# FactCheckFindingResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **int** |  |
**title** | **string** |  |
**truth** | **string** |  | [optional]
**topic** | **string** |  |
**severity** | **string** |  |
**status** | **string** |  |
**project_id** | **int** |  |
**run_id** | **int** |  | [optional]
**fact_sheet** | [**\LLMPulse\Model\FactCheckSheetRef**](FactCheckSheetRef.md) |  | [optional]
**diff_status** | **string** |  | [optional]
**explanation** | **string** |  | [optional]
**evidence_quote** | **string** |  | [optional]
**evidence_url** | **string** |  | [optional]
**outdated** | **bool** |  | [optional]
**first_seen_at** | **\DateTime** |  | [optional]
**last_seen_at** | **\DateTime** |  | [optional]
**own_site** | **bool** |  | [optional]
**fact** | [**\LLMPulse\Model\FactCheckFindingResponseAllOfFact**](FactCheckFindingResponseAllOfFact.md) |  | [optional]
**answers** | **int** |  |
**share** | **float** |  |
**models** | [**\LLMPulse\Model\FactCheckFindingResponseAllOfModels[]**](FactCheckFindingResponseAllOfModels.md) |  |
**examples** | [**\LLMPulse\Model\FactCheckFindingResponseAllOfExamples[]**](FactCheckFindingResponseAllOfExamples.md) |  |
**pages_checked** | **bool** |  | [optional]
**pages** | [**\LLMPulse\Model\FactCheckFindingResponseAllOfPages[]**](FactCheckFindingResponseAllOfPages.md) |  |
**app_url** | **string** |  | [optional]
**request_id** | **string** |  | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
