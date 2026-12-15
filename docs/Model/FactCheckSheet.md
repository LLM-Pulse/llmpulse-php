# FactCheckSheet

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **int** |  |
**name** | **string** |  |
**period** | **string** |  | [optional]
**status** | **string** |  |
**checks_from** | **\DateTime** |  |
**checks_until** | **\DateTime** |  | [optional]
**collection** | [**\LLMPulse\Model\FactCheckSheetCollection**](FactCheckSheetCollection.md) |  | [optional]
**facts** | **int** |  |
**runs** | **int** | Completed Fact Check runs using this sheet |
**answers_checked** | **int** | Answers checked in its latest completed run |
**errors** | **int** | Confirmed errors in its latest completed run |
**created_at** | **\DateTime** |  | [optional]
**app_url** | **string** | The fact sheet&#39;s page in the app | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
