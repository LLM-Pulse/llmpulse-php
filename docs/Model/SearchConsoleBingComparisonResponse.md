# SearchConsoleBingComparisonResponse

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
**data_through** | **\DateTime** | The last day Google has data for | [optional]
**site** | **string** | The Bing Webmaster Tools site compared (e.g. https://example.com/) | [optional]
**sync_status** | **string** | State of the Bing site&#39;s daily sync: pending, syncing, completed, failed or on_hold | [optional]
**history_current** | **bool** | False right after the Bing site was changed and before its first sync; Bing then has no rows. | [optional]
**dimension** | **string** |  | [optional]
**compared_from** | **\DateTime** | First day compared on both engines, the Saturday opening the first Bing week in the window (from when the window holds no Bing week) | [optional]
**compared_to** | **\DateTime** | Last day compared on both engines, the Friday closing the last Bing week in the window (to when the window holds no Bing week) | [optional]
**bing_weeks** | **int** | Bing weeks whose week_ending falls in the window | [optional]
**counts** | [**\LLMPulse\Model\SearchConsoleBingComparisonResponseCounts**](SearchConsoleBingComparisonResponseCounts.md) |  | [optional]
**leads** | [**\LLMPulse\Model\SearchConsoleBingComparisonResponseLeads**](SearchConsoleBingComparisonResponseLeads.md) |  | [optional]
**shared_bing_share** | **float** | Bing&#39;s part (0..1) of the clicks on rows both engines list. Null without clicks on them. | [optional]
**presence** | **string** |  | [optional]
**sort** | **string** |  | [optional]
**direction** | **string** |  | [optional]
**page** | **int** |  | [optional]
**per_page** | **int** |  | [optional]
**total** | **int** | Rows that match presence and search | [optional]
**truncated** | **bool** | True when Google or Bing listed more than the 1,000 rows by clicks compared | [optional]
**data** | [**\LLMPulse\Model\SearchConsoleBingComparisonResponseDataInner[]**](SearchConsoleBingComparisonResponseDataInner.md) |  | [optional]
**request_id** | **string** |  | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
