# AiModelCitationsPerAnswerResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**project_id** | **int** |  |
**from** | **\DateTime** | Start of the tracking period holding the first day asked for |
**to** | **\DateTime** |  |
**cadence** | **string** | The account&#39;s current tracking cadence: daily, weekly or monthly. Chart periods before a switch from weekly to daily stay weekly. |
**filters** | [**\LLMPulse\Model\AiModelCitationsPerAnswerResponseFilters**](AiModelCitationsPerAnswerResponseFilters.md) |  |
**summary** | [**\LLMPulse\Model\AiModelCitationTotals**](AiModelCitationTotals.md) |  |
**by_model** | [**\LLMPulse\Model\AiModelCitationsPerAnswerResponseByModelInner[]**](AiModelCitationsPerAnswerResponseByModelInner.md) | One row per model read, in the order of the AI Model Insights page. A model without answers in the window keeps its row, with counts at 0 and averages and rates null. |
**chart** | [**\LLMPulse\Model\AiModelCitationsPerAnswerResponseChartInner[]**](AiModelCitationsPerAnswerResponseChartInner.md) | One row per tracking period and model holding an answer, oldest first. A period in which a model did not answer has no row for it; a rate of 0 is a real 0. |
**request_id** | **string** |  | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
