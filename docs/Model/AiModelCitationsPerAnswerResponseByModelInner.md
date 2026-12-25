# AiModelCitationsPerAnswerResponseByModelInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**answers** | **int** | Finished answers with a result |
**average_citations** | **float** | Cited URLs per answer, background sources included |
**no_citations_rate** | **float** |  |
**more_than_5_rate** | **float** |  |
**more_than_10_rate** | **float** |  |
**citations** | **int** | URLs cited in the answers, background sources included; a URL counts once per answer |
**visible_citations** | **int** | The part of citations the answers show, without background sources |
**average_visible_citations** | **float** | Visible citations per answer |
**no_citations** | **int** | Answers that cite no URL |
**more_than_5** | **int** | Answers that cite more than 5 URLs |
**more_than_10** | **int** | Answers that cite more than 10 URLs |
**distribution** | [**\LLMPulse\Model\AiModelCitationTotalsAllOfDistribution**](AiModelCitationTotalsAllOfDistribution.md) |  |
**model** | **string** |  |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
