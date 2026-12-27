# IntelligenceTaskCreateRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**project_id** | **int** |  |
**task_type** | **string** | Required unless markdown (which takes custom by default) or duplicate_of is sent. product_listing is API-only: it needs product and returns ready-to-apply product page copy | [optional]
**prompt_id** | **int** | Not used by product_listing; send null or omit it | [optional]
**custom_topic** | **string** |  | [optional]
**user_instructions** | **string** |  | [optional]
**output_language_code** | **string** |  | [optional]
**existing_content** | **string** |  | [optional]
**existing_content_url** | **string** |  | [optional]
**product** | [**\LLMPulse\Model\IntelligenceTaskProduct**](IntelligenceTaskProduct.md) |  | [optional]
**prompt_ids** | **int[]** | product_listing only: up to 20 project prompts the copy should answer | [optional]
**markdown** | **string** | The text of the document, title included, for a task the AI does not write; empty for a blank document. Not with the fields that tell the AI what to write | [optional]
**title** | **string** | With markdown or duplicate_of: the name of the task. By default, the first heading of the text or the name of the original | [optional]
**seo_title** | **string** | With markdown: title proposed for search results | [optional]
**seo_description** | **string** | With markdown: description proposed for search results | [optional]
**duplicate_of** | **string** | ID or public_id of the task of the project to copy, with its current text. Its versions are not copied | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
