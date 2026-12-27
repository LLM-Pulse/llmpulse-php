# IntelligenceDocumentUpdateRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**project_id** | **int** |  |
**revision** | **string** | The revision as last read. When sent, the edit is refused with ERR_STALE_CONTENT (409) if what it changes has changed since | [optional]
**changes** | [**\LLMPulse\Model\IntelligenceDocumentUpdateRequestChangesInner[]**](IntelligenceDocumentUpdateRequestChangesInner.md) | Edits of single blocks. replace and delete take id; insert puts markdown after the block in after (\&quot;start\&quot; for the top, the end without it) | [optional]
**markdown** | **string** | The whole new text, title included. Not with changes | [optional]
**seo_title** | **string** | Empty clears it | [optional]
**seo_description** | **string** | Empty clears it | [optional]
**restore_version** | **int** | Number of the version to put back, as a new version. Not with other text | [optional]
**version_name** | **string** | Name for the version this edit leaves, or for the one in version. Empty clears it | [optional]
**version** | **int** | Number of the version version_name names | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
