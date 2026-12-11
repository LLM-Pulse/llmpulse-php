# OnDemandBatchCreated

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **int** |  |
**status** | **string** |  |
**project_id** | **int** |  |
**models** | **string[]** |  |
**runs** | **int** |  |
**country_code** | **string** |  |
**language_code** | **string** |  |
**items_count** | **int** |  |
**completed_count** | **int** |  |
**failed_count** | **int** |  |
**pending_count** | **int** |  |
**progress_percent** | **int** |  |
**credits_reserved** | **int** |  |
**credits_charged** | **int** |  |
**credits_refunded** | **int** |  |
**credit_month** | **\DateTime** |  |
**metadata** | **array<string,mixed>** |  |
**webhook_url** | **string** |  |
**expires_at** | **\DateTime** |  |
**completed_at** | **\DateTime** |  |
**created_at** | **\DateTime** |  |
**replayed** | **bool** |  |
**webhook_secret** | **string** | Secret that signs the &#x60;webhook_url&#x60; callback of this batch (&#x60;X-LLMPulse-Signature&#x60; is &#x60;sha256&#x3D;&#x60; plus the hex HMAC-SHA256 of the raw request body with this secret). Returned only by this call; &#x60;null&#x60; without &#x60;webhook_url&#x60;. |
**request_id** | **string** |  |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
