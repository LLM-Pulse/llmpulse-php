# FactCheckSummaryResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**project_id** | **int** |  |
**enabled** | **bool** |  |
**fact_sheet** | [**\LLMPulse\Model\FactCheckSheetRef**](FactCheckSheetRef.md) |  | [optional]
**run** | [**\LLMPulse\Model\FactCheckRun**](FactCheckRun.md) |  | [optional]
**in_flight_run** | [**\LLMPulse\Model\FactCheckRun**](FactCheckRun.md) |  | [optional]
**quota** | [**\LLMPulse\Model\FactCheckQuota**](FactCheckQuota.md) |  | [optional]
**model** | **string** |  | [optional]
**facts_status** | **string** |  | [optional]
**facts_refreshed_at** | **\DateTime** |  | [optional]
**answers_checked** | **int** |  |
**answers_with_error** | **int** |  | [optional]
**accuracy** | **float** |  |
**findings** | [**\LLMPulse\Model\FactCheckSummaryResponseFindings**](FactCheckSummaryResponseFindings.md) |  |
**pages_stating_errors** | **int** |  | [optional]
**diff** | [**\LLMPulse\Model\FactCheckDiffSummary**](FactCheckDiffSummary.md) |  | [optional]
**app_url** | **string** |  | [optional]
**request_id** | **string** |  | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
