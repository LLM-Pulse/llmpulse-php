# SearchConsoleBingComparisonResponseDataInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**key** | **string** | The page URL or the query as Google writes it (as Bing does on a row only Bing lists) | [optional]
**presence** | **string** |  | [optional]
**clicks** | **int** | Google and Bing clicks summed | [optional]
**google_clicks** | **int** |  | [optional]
**google_impressions** | **int** |  | [optional]
**google_position** | **float** | Google average position (lower is better) | [optional]
**bing_clicks** | **int** |  | [optional]
**bing_impressions** | **int** |  | [optional]
**bing_position** | **float** | Bing average position when shown, weighted by impressions (lower is better) | [optional]
**bing_share** | **float** | Bing&#39;s part (0..1) of the row&#39;s clicks. Null when Bing does not list it or it has no clicks. | [optional]
**leader** | **string** | The engine ranking the row at least one position higher; null when both rank within one position or one engine does not list it | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
