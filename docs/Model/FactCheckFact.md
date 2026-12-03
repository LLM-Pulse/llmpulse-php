# FactCheckFact

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **int** |  |
**statement** | **string** |  |
**topic** | **string** |  |
**status** | **string** | active (in use), conflict (waiting for the team to pick a side), off (turned off by the team); a finding&#39;s fact may also be superseded or rejected |
**period** | **string** | The period a fact sheet&#39;s figure covers, such as 9M 2026 or FY 2025; null for a fact that is simply true now and for every fact read from the website | [optional]
**origin** | **string** | site or verification: read from the brand&#39;s website; customer_choice, customer_edit, manual: set by the brand&#39;s team |
**team** | **bool** | Set by the brand&#39;s team rather than read from the site |
**source_url** | **string** |  | [optional]
**observed_on** | **\DateTime** | When the site was read for it | [optional]
**original_statement** | **string** | The site&#39;s wording, when the team reworded the fact | [optional]
**conflict_key** | **string** | Groups a conflict&#39;s options (the team&#39;s fact and what the site says against it) | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
