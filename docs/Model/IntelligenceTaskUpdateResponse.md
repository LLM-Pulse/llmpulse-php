# IntelligenceTaskUpdateResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **int** |  | [optional]
**public_id** | **string** |  | [optional]
**project_id** | **int** |  | [optional]
**task_type** | **string** |  | [optional]
**title** | **string** |  | [optional]
**status** | **string** |  | [optional]
**prompt_id** | **int** |  | [optional]
**prompt_text** | **string** |  | [optional]
**agentic_mode** | **bool** |  | [optional]
**custom_topic** | **string** |  | [optional]
**user_instructions** | **string** |  | [optional]
**output_language_code** | **string** |  | [optional]
**word_count** | **int** |  | [optional]
**result_data** | **object** | The content as the AI wrote it, once status is completed; null before that. Edits of the document live in document, not here. A product_listing task returns title, summary, description_html (p, ul, ol, li, strong, em, h3 and br only), faq (question and answer pairs), seo_title, seo_description, image_alts (image_id and alt), changes (field and reason) and labels | [optional]
**document** | [**\LLMPulse\Model\IntelligenceTaskDocument**](IntelligenceTaskDocument.md) |  | [optional]
**error_message** | **string** |  | [optional]
**estimated_time** | **string** |  | [optional]
**created_at** | **\DateTime** |  | [optional]
**processed_at** | **\DateTime** |  | [optional]
**archived_at** | **\DateTime** | When the task was archived; null unless it is | [optional]
**published_url** | **string** | Address of the page the text was published as, once someone says it; null until then | [optional]
**published_on** | **\DateTime** | Day that page was published | [optional]
**manually_edited_at** | **\DateTime** | When the content was last edited by hand; null while the output is as generated | [optional]
**edited_by_user_id** | **int** | User behind the last manual edit; null for an unedited task or an edit made from an embedded portal | [optional]
**result_version** | **string** | Concurrency token for content edits: send it back as result_version on PATCH /intelligence_tasks/{id} so an edit composed before a regeneration is refused with ERR_STALE_CONTENT (409). It is \&quot;0\&quot; until the task first completes, then changes each time a generation or regeneration replaces result_data, never on a manual edit or a revert. Treat it as opaque text | [optional]
**cms_drafts** | [**\LLMPulse\Model\CmsPublication[]**](CmsPublication.md) | Drafts sent from this task to the connected WordPress site, newest first (up to 10). Only GET /intelligence_tasks/{id} returns it, and never on a white-label portal host | [optional]
**request_id** | **string** |  | [optional]
**changed_paths** | **string[]** | Paths whose text actually changed; empty when every value matched the stored text | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
