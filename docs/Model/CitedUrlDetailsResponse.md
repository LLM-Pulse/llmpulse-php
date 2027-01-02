# CitedUrlDetailsResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**project_id** | **int** |  |
**url_sha256** | **string** |  |
**url** | **string** | The URL as first cited |
**normalized_url** | **string** |  |
**domain** | **string** |  |
**host** | **string** |  |
**page_kind** | **string** | Cited page kind; null until classified | [optional]
**authorship** | **string** | Cited page authorship; null until classified | [optional]
**site_kind** | **string** | Domain site kind; null until classified | [optional]
**owner_type** | **string** | Domain owner type; null until classified | [optional]
**stats** | [**\LLMPulse\Model\CitedUrlDetailsResponseStats**](CitedUrlDetailsResponseStats.md) |  |
**urls** | **string[]** | Up to 20 spellings of the URL as cited, alphabetically |
**page_details** | [**\LLMPulse\Model\CitationPageDetails**](CitationPageDetails.md) |  |
**citation_series** | [**\LLMPulse\Model\CitationSeries**](CitationSeries.md) |  | [optional]
**request_id** | **string** |  |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
