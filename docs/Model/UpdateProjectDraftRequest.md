# UpdateProjectDraftRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**step** | **string** |  |
**name** | **string** |  | [optional]
**brand_name** | **string** | Defaults to name. Up to 100 characters, the name included when it stands in; finalize refuses a longer one with ERR_INVALID_PARAM | [optional]
**description** | **string** |  | [optional]
**industry** | **string[]** |  | [optional]
**matching_names** | **string[]** | Brand-name variants used to detect mentions (details step). At most 50 names of up to 100 characters each; the step stores the list as sent, and finalize refuses a longer list or name with ERR_INVALID_PARAM (422) | [optional]
**external_identifier** | **string** |  | [optional]
**prompts** | **string[]** | Prompts step, each prompt up to 2,000 bytes of UTF-8 text (about 2,000 characters in English, fewer with accented letters or non-Latin scripts). A longer one returns ERR_INVALID_PARAM with error.meta.reason prompt_too_long and the step stays open | [optional]
**competitors** | **object[]** | Competitors step: objects {domain, brand_name, matching_names}, capped by plan. Each competitor&#39;s matching_names takes at most 50 names of up to 100 characters, checked at finalize like POST /projects | [optional]
**youtube_channel_url** | **string** |  | [optional]
**instagram_profile_url** | **string** |  | [optional]
**facebook_page_url** | **string** |  | [optional]
**tiktok_profile_url** | **string** |  | [optional]
**app_store_url** | **string** |  | [optional]
**google_play_url** | **string** |  | [optional]
**owned_media** | [**\LLMPulse\Model\UpdateProjectDraftRequestOwnedMedia**](UpdateProjectDraftRequestOwnedMedia.md) |  | [optional]
**suggest** | **bool** |  | [optional] [default to true]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
