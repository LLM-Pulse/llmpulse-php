# IntelligenceDocumentResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**project_id** | **int** |  |
**task_id** | **int** |  |
**title** | **string** | Name of the task |
**seo_title** | **string** |  |
**seo_description** | **string** |  |
**revision** | **string** | Which text the document has now, to send back with an edit. Treat it as opaque text |
**edited_at** | **\DateTime** |  |
**version** | **int** | Number of the version these blocks belong to; null while nothing has been saved |
**blocks** | [**\LLMPulse\Model\IntelligenceDocumentBlock[]**](IntelligenceDocumentBlock.md) |  |
**request_id** | **string** |  | [optional]
**versions** | [**\LLMPulse\Model\IntelligenceDocumentVersion[]**](IntelligenceDocumentVersion.md) | The saved versions, newest first. Only with versions&#x3D;true | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
