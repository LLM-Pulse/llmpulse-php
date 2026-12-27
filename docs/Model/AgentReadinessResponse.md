# AgentReadinessResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**project_id** | **int** |  |
**scan_id** | **string** |  | [optional]
**domain** | **string** |  | [optional]
**status** | **string** |  |
**trigger** | **string** |  | [optional]
**level** | **int** |  | [optional]
**level_key** | **string** |  | [optional]
**next_level** | **int** |  | [optional]
**next_level_key** | **string** |  | [optional]
**overall_score** | **int** |  | [optional]
**grade** | **string** |  | [optional]
**blocking_check_ids** | **string[]** |  |
**pages_count** | **int** |  |
**failing_pages_count** | **int** |  |
**summary** | [**\LLMPulse\Model\AgentReadinessResponseSummary**](AgentReadinessResponseSummary.md) |  |
**levels** | [**\LLMPulse\Model\AgentReadinessLevelSummary[]**](AgentReadinessLevelSummary.md) |  |
**edge_mismatches_count** | **int** |  |
**checks** | [**\LLMPulse\Model\AgentReadinessCheck[]**](AgentReadinessCheck.md) |  |
**completed_at** | **\DateTime** |  | [optional]
**app_url** | **string** |  |
**request_id** | **string** |  | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
