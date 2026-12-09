# SearchConsoleAiComparisonResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**project_id** | **int** |  | [optional]
**property** | [**\LLMPulse\Model\SearchConsoleProperty**](SearchConsoleProperty.md) |  | [optional]
**properties** | [**\LLMPulse\Model\SearchConsoleProperty[]**](SearchConsoleProperty.md) |  | [optional]
**excluded_properties** | [**\LLMPulse\Model\SearchConsoleExcludedProperty[]**](SearchConsoleExcludedProperty.md) |  | [optional]
**property_errors** | [**\LLMPulse\Model\SearchConsolePropertyError[]**](SearchConsolePropertyError.md) |  | [optional]
**from** | **\DateTime** |  | [optional]
**to** | **\DateTime** |  | [optional]
**data_through** | **\DateTime** |  | [optional]
**search_type** | **string** |  | [optional]
**generative_ai_available_since** | **\DateTime** |  | [optional]
**window_predates_generative_ai** | **bool** |  | [optional]
**totals** | [**\LLMPulse\Model\SearchConsoleAiComparisonResponseTotals**](SearchConsoleAiComparisonResponseTotals.md) |  | [optional]
**previous** | [**\LLMPulse\Model\SearchConsoleAiComparisonResponsePrevious**](SearchConsoleAiComparisonResponsePrevious.md) |  | [optional]
**by_device** | [**\LLMPulse\Model\SearchConsoleAiComparisonSlice[]**](SearchConsoleAiComparisonSlice.md) |  | [optional]
**by_country** | [**\LLMPulse\Model\SearchConsoleAiComparisonSlice[]**](SearchConsoleAiComparisonSlice.md) |  | [optional]
**sections** | [**\LLMPulse\Model\SearchConsoleAiComparisonSection[]**](SearchConsoleAiComparisonSection.md) |  | [optional]
**page_coverage** | [**\LLMPulse\Model\SearchConsoleAiComparisonResponsePageCoverage**](SearchConsoleAiComparisonResponsePageCoverage.md) |  | [optional]
**view** | **string** |  | [optional]
**sort** | **string** |  | [optional]
**direction** | **string** |  | [optional]
**page** | **int** |  | [optional]
**per_page** | **int** |  | [optional]
**total** | **int** |  | [optional]
**truncated** | **bool** |  | [optional]
**data** | [**\LLMPulse\Model\SearchConsoleAiComparisonPageRow[]**](SearchConsoleAiComparisonPageRow.md) |  | [optional]
**request_id** | **string** |  | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
