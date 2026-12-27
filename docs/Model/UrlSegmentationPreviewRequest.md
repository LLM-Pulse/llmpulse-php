# UrlSegmentationPreviewRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**project_id** | **int** |  |
**rules** | [**\LLMPulse\Model\UrlSegmentationRule[]**](UrlSegmentationRule.md) |  | [optional]
**dsl_source** | **string** |  | [optional]
**strip_www** | **bool** |  | [optional] [default to true]
**other_label** | **string** |  | [optional]
**suggest_unmatched** | **bool** | When true, generates validated additive AI rule suggestions covering unmatched URLs while keeping existing rules intact. They use the monthly LLM Pulse Agent allowance of the account. | [optional] [default to false]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
