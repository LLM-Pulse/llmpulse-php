# GetOnDemandCredits200Response

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**enabled** | **bool** |  |
**unlimited** | **bool** |  |
**soft_cap_enabled** | **bool** |  |
**month** | **\DateTime** |  |
**resets_at** | **\DateTime** |  |
**allowance** | **int** |  |
**used** | **int** |  |
**reserved** | **int** |  |
**remaining** | **int** |  |
**overage** | **int** | Credits reserved past the allowance under a soft cap in this calendar month. |
**monthly_allowance** | **int** | Credits agreed with sales for this calendar month, renewed at resets_at. Null when unlimited. |
**pack_allowance** | **int** | Credit-pack credits for the current pack period, prorated when the pack was bought partway through it. 0 outside a paid pack period. |
**pack_used** | **int** |  |
**pack_reserved** | **int** |  |
**pack_period_start** | **\DateTime** |  |
**pack_period_end** | **\DateTime** | When the pack credits of this period end. The next period&#39;s credits are granted once its renewal is paid. |
**models** | [**\LLMPulse\Model\GetOnDemandCredits200ResponseModelsInner[]**](GetOnDemandCredits200ResponseModelsInner.md) |  |
**request_id** | **string** |  |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
