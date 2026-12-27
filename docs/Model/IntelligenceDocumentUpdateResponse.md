# IntelligenceDocumentUpdateResponse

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
**changed** | **bool** | Whether the text or the SEO fields changed. blocks holds only the blocks this edit wrote |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
