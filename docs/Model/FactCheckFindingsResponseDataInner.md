# FactCheckFindingsResponseDataInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **int** |  |
**title** | **string** |  |
**truth** | **string** |  | [optional]
**topic** | **string** |  |
**severity** | **string** |  |
**status** | **string** |  |
**run_id** | **int** |  | [optional]
**diff_status** | **string** | Change vs the previous completed run of the same mode and fact sheet; null for the first run or non-confirmed findings | [optional]
**answers** | **int** | Answers in the run that repeat it |
**share** | **float** | Percentage of the answers checked in the run that repeat it, 0 to 100 |
**last_seen_at** | **\DateTime** | The latest answer in the run that repeats it | [optional]
**own_site** | **bool** | A page of the brand&#39;s own site states it, so the fix is on that site | [optional]
**fact_id** | **int** | The fact it contradicts (GET /fact_check/facts) | [optional]
**app_url** | **string** | The finding&#39;s page in the app | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
