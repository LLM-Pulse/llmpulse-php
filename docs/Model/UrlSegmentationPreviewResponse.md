# UrlSegmentationPreviewResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**project_id** | **int** |  | [optional]
**valid** | **bool** |  | [optional]
**total_urls** | **int** |  | [optional]
**total_requests** | **int** |  | [optional]
**matched_urls** | **int** |  | [optional]
**matched_requests** | **int** |  | [optional]
**coverage_urls_pct** | **float** |  | [optional]
**coverage_requests_pct** | **float** |  | [optional]
**sample_source** | **string** |  | [optional]
**truncated** | **bool** |  | [optional]
**query_stripped_warning** | **bool** |  | [optional]
**duration_ms** | **float** |  | [optional]
**dsl_source** | **string** |  | [optional]
**segments** | [**\LLMPulse\Model\UrlSegmentationPreviewSegment[]**](UrlSegmentationPreviewSegment.md) |  | [optional]
**unmatched_urls** | [**\LLMPulse\Model\UrlSegmentationSampleUrl[]**](UrlSegmentationSampleUrl.md) |  | [optional]
**suggested_additions** | [**\LLMPulse\Model\UrlSegmentationSuggestedAddition[]**](UrlSegmentationSuggestedAddition.md) | Present when suggest_unmatched&#x3D;true; validated additive AI rule suggestions covering unmatched URLs. | [optional]
**request_id** | **string** |  | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
