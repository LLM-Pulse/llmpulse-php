# FactCheckFindingResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **int** |  |
**title** | **string** | What the AI answers say |
**truth** | **string** | What is true, from the brand&#39;s facts | [optional]
**topic** | **string** |  |
**severity** | **string** |  |
**status** | **string** |  |
**fixed_at** | **\DateTime** | When someone marked the source of the error fixed | [optional]
**project_id** | **int** |  |
**fact_sheet** | [**\LLMPulse\Model\FactCheckSheetRef**](FactCheckSheetRef.md) |  | [optional]
**from** | **\DateTime** |  | [optional]
**to** | **\DateTime** |  | [optional]
**explanation** | **string** | Why the claim is wrong | [optional]
**evidence_quote** | **string** | What the brand&#39;s site says | [optional]
**evidence_url** | **string** |  | [optional]
**outdated** | **bool** | The claim was true once; the site has since changed | [optional]
**first_seen_at** | **\DateTime** |  | [optional]
**last_seen_at** | **\DateTime** |  | [optional]
**own_site** | **bool** | A page of the brand&#39;s own site states it | [optional]
**fact** | [**\LLMPulse\Model\FactCheckFindingResponseAllOfFact**](FactCheckFindingResponseAllOfFact.md) |  | [optional]
**answers** | **int** | Answers in the window that repeat it |
**share** | **float** | Percentage of the answers checked in the window that repeat it, 0 to 100 |
**models** | [**\LLMPulse\Model\FactCheckFindingResponseAllOfModels[]**](FactCheckFindingResponseAllOfModels.md) | Answers that repeat it per AI model, all time |
**examples** | [**\LLMPulse\Model\FactCheckFindingResponseAllOfExamples[]**](FactCheckFindingResponseAllOfExamples.md) | The latest answers that repeat it, all time (at most 5) |
**pages_checked** | **bool** | False while the cited pages are still being read | [optional]
**pages** | [**\LLMPulse\Model\FactCheckFindingResponseAllOfPages[]**](FactCheckFindingResponseAllOfPages.md) | Cited pages that state the error |
**granularity** | **string** | The tracking period of series: day, week or month; null for a not_error finding | [optional]
**series** | [**\LLMPulse\Model\FactCheckSeriesPoint[]**](FactCheckSeriesPoint.md) | Share of the answers checked that repeat it, per tracking period |
**fix_impact** | [**\LLMPulse\Model\FactCheckFindingResponseAllOfFixImpact**](FactCheckFindingResponseAllOfFixImpact.md) |  | [optional]
**app_url** | **string** |  | [optional]
**request_id** | **string** |  | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
