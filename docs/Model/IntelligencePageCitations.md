# IntelligencePageCitations

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**counted_from** | **\DateTime** | First day counted, the one after published_on; at most the last six months |
**cited_answers** | **int** | Answers since counted_from that cite the page. An answer counts once |
**answers** | **int** | All the answers since counted_from. 0 until the first ones arrive |
**citation_rate** | **float** | cited_answers as a percentage of answers; null without answers |
**first_cited_on** | **\DateTime** | Day of the first of those answers; null while none cites it |
**by_model** | [**\LLMPulse\Model\IntelligencePageCitationsByModelInner[]**](IntelligencePageCitationsByModelInner.md) |  |
**granularity** | **string** | What each entry of over_time covers: week, or month for projects tracked monthly |
**over_time** | [**\LLMPulse\Model\IntelligencePageCitationsOverTimeInner[]**](IntelligencePageCitationsOverTimeInner.md) | Answers citing the page, by the first day of each week or month with answers, those of before included when some cited it then |
**before** | [**\LLMPulse\Model\IntelligencePageCitationsBefore**](IntelligencePageCitationsBefore.md) |  |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
