# CreateOnDemandBatchRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**prompts** | **string[]** | Non-empty array of prompt strings to execute. |
**models** | **string[]** | Non-empty array of AI models to execute for each prompt. |
**runs** | **int** | Independent executions per prompt and model (1 to 10, default 1). | [optional]
**country_code** | **string** | 2-letter ISO country code (default US). | [optional]
**language_code** | **string** | ISO language code such as &#x60;en&#x60; (default), &#x60;es&#x60; or &#x60;pt-br&#x60;. Only Google AI Mode, Google AI Overviews, Gemini, Claude, DeepSeek and Mistral use it, and Grok when the batch has a location; the other models answer in the language of the prompt. | [optional]
**project_id** | **int** | Optional project ID to run brand and competitor mention detection against the project&#39;s configured matchers. | [optional]
**location_id** | **int** | Optional saved tracking location ID belonging to project_id. | [optional]
**location** | [**\LLMPulse\Model\CreateOnDemandBatchRequestLocation**](CreateOnDemandBatchRequestLocation.md) |  | [optional]
**brand** | [**\LLMPulse\Model\CreateOnDemandBatchRequestBrand**](CreateOnDemandBatchRequestBrand.md) |  | [optional]
**competitors** | [**\LLMPulse\Model\CreateOnDemandBatchRequestCompetitorsInner[]**](CreateOnDemandBatchRequestCompetitorsInner.md) | Optional stateless list of up to 25 competitors for mention matching (REST also accepts plain strings). Cannot be combined with project_id. | [optional]
**webhook_url** | **string** | Optional public HTTPS URL notified when the batch finishes, signed with the &#x60;webhook_secret&#x60; returned by this call. | [optional]
**metadata** | **array<string,mixed>** | Optional custom JSON object echoed back on batch reads and webhooks (max 8 KB). | [optional]
**idempotency_key** | **string** | Optional idempotency key if not passed in the Idempotency-Key header. | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
