# IntelligenceTaskDocument

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**title** | **string** | The first heading of the text, or the document&#39;s name when it has none |
**seo_title** | **string** | Title proposed for search results |
**seo_description** | **string** | Description proposed for search results |
**markdown** | **string** | The whole text as Markdown, title included. A chart with the project&#39;s data comes as a table of its figures at the time of the request |
**html** | **string** | The same text as HTML without scripts, styles or images. The MCP tools leave it out | [optional]
**revision** | **string** | Which text this is. Send it with PATCH /intelligence_tasks/{id}/document to have the edit refused when the text has changed since. Treat it as opaque text |
**edited_at** | **\DateTime** | When someone last edited the document; null while the text is as generated |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
