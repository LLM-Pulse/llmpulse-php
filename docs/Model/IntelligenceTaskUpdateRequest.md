# IntelligenceTaskUpdateRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**project_id** | **int** |  |
**title** | **string** | New name of the task. The heading of its text stays as it is | [optional]
**archived** | **bool** | true archives the task, false brings an archived one back | [optional]
**published_url** | **string** | Address of the page the text was published as, on any site. From then on page_citations in GET /intelligence_tasks/{id} counts the AI answers citing it. Empty stops counting | [optional]
**published_on** | **\DateTime** | Day that page was published, not in the future. Today for a new address sent without it | [optional]
**edits** | **array<string,string>** | Dotted result_data paths (title, sections.0.content, key_points.2) mapped to their replacement text. Only string fields that already exist are editable; sections cannot be added or removed. | [optional]
**result_version** | **string** | Optional. The result_version of the task as last read. When sent, the edit is refused with ERR_STALE_CONTENT (409) and nothing is written if the task was regenerated since. Omitted, null or empty, the edits apply to whatever the task holds now | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
