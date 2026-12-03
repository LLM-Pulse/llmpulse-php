# PromptsCreateRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**project_id** | **int** |  |
**prompts** | **string[]** | Prompt texts (max 100). Each can be up to 2,000 bytes of UTF-8 text (about 2,000 characters in English, fewer with accented letters or non-Latin scripts). A new prompt over that returns ERR_INVALID_PARAM with error.meta.reason prompt_too_long and creates none of the batch; a text the project already tracks still comes back as exists. |
**country_code** | **string** |  |
**language_code** | **string** |  |
**location_ids** | **int[]** | Optional saved tracking location IDs (same country_code as the request) to create prompts for. Each prompt text is created once per target. Currently rolling out; accounts outside the rollout receive 403 ERR_INTEGRATION_UNAVAILABLE. | [optional]
**include_country** | **bool** | When location_ids is given, whether to also create the country-level prompt without a location (defaults to true). Set false to create prompts only for the selected location_ids. | [optional] [default to true]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
