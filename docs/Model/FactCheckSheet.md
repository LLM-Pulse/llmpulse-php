# FactCheckSheet

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **int** | Pass it as fact_sheet_id to the other Fact Check endpoints |
**name** | **string** |  |
**period** | **string** | The period its facts cover, such as 9M 2026; null when its facts are simply true now | [optional]
**status** | **string** | draft: checks nothing yet; active: checks answers; archived: replaced, ended or stopped, keeps its results |
**checks_from** | **\DateTime** | It checks answers from this day |
**checks_until** | **\DateTime** | The last day it checks answers, or null to check until another fact sheet replaces it | [optional]
**collection** | [**\LLMPulse\Model\FactCheckSheetCollection**](FactCheckSheetCollection.md) |  | [optional]
**facts** | **int** | Accepted facts it checks answers against |
**answers_checked** | **int** | Answers it checked to date |
**errors** | **int** | Its confirmed errors |
**created_at** | **\DateTime** |  | [optional]
**app_url** | **string** | The fact sheet&#39;s results in the app | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
