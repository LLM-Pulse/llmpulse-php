# ProjectProfile

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **int** |  |
**name** | **string** |  |
**brand_name** | **string** |  | [optional]
**description** | **string** |  | [optional]
**industry** | **mixed** | Industry as stored: one key as a string (e.g. SAAS), or an array of key strings. Deliberately untyped so generated clients decode either shape | [optional]
**business_model** | **string** |  | [optional]
**business_model_other** | **string** | Set only when business_model is OTHER | [optional]
**target_audience** | **string** |  | [optional]
**primary_products** | **string[]** |  | [optional]
**brand_voice** | **string** |  | [optional]
**goals** | **string** |  | [optional]
**matching_names** | **string[]** |  |
**additional_owned_domains** | **string[]** | Other domains the brand owns (at most 10, each a website&#39;s own domain covering its subdomains), whose citations count as owned like the project website. Empty when none |
**owned_platform_paths** | **string[]** | The brand&#39;s own accounts on platforms many companies share (at most 10, host and path in lowercase, such as github.com/acme or medium.com/@acme), as in Brand channels &gt; Other platforms. Links on that host under that path count as owned like the project website; the rest of the platform does not. Empty when none |
**prompt_limit** | **int** | The most prompts this project can hold, set by the account owner or a co-owner (Account Settings &gt; Prompt Limits). Null when the project has no limit of its own; the account&#39;s plan allowance applies either way |
**project_type** | **string** | The project type it is billed as under the account&#39;s pricing agreement, such as core or lean. Null for accounts without per-project types and for pitch projects |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
