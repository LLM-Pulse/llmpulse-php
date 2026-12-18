# ProjectDetails

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **int** |  | [optional]
**name** | **string** | Internal project label (sidebar, settings, admin) | [optional]
**brand_name** | **string** | LLM-facing brand label (used in prompts and customer-facing charts). Null when not set, in which case prompts and charts use &#x60;name&#x60;. | [optional]
**tracked** | **bool** | Whether scheduled runs include this project. False when it is a pitch project, which runs once, when it is paused, or when the plan&#39;s project limit leaves it out (the oldest projects up to the limit run), so its prompts do not run |
**untracked_reason** | **string** | Why tracked is false: pitch_project, paused or project_limit. Null when tracked |
**pitch** | **bool** | Whether this is a pitch project, a one-off snapshot that runs its prompts once, takes no project slot and is deleted at pitch_expires_at unless it is converted (PATCH /projects/{id} with pitch false) | [optional]
**pitch_expires_at** | **\DateTime** | When a pitch project is deleted, with its data, unless it is converted first. Null for a tracked project, and for a pitch project on a full white-label or embed account, which is kept until someone deletes it | [optional]
**url** | **string** |  | [optional]
**description** | **string** |  | [optional]
**matching_names** | **string[]** |  | [optional]
**additional_owned_domains** | **string[]** | Other domains the brand owns (at most 10, each a website&#39;s own domain covering its subdomains), whose citations count as owned like the project website. Empty when none | [optional]
**owned_platform_paths** | **string[]** | The brand&#39;s own accounts on platforms many companies share (at most 10, host and path in lowercase, such as github.com/acme or medium.com/@acme), as in Brand channels &gt; Other platforms. Links on that host under that path count as owned like the project website; the rest of the platform does not. Empty when none | [optional]
**industry** | **mixed** | Industry as stored: one key as a string (e.g. SAAS), or an array of key strings when the project was created with a list or the in-app multi-select. Deliberately untyped so generated clients decode either shape | [optional]
**business_model** | **string** |  | [optional]
**business_model_other** | **string** | Set only when business_model is OTHER | [optional]
**primary_products** | **string[]** |  | [optional]
**target_audience** | **string** |  | [optional]
**brand_voice** | **string** |  | [optional]
**goals** | **string** |  | [optional]
**country_code** | **string** |  | [optional]
**language_code** | **string** |  | [optional]
**paused** | **bool** |  | [optional]
**google_play_id** | **string** |  | [optional]
**app_store_id** | **string** |  | [optional]
**created_at** | **\DateTime** |  | [optional]
**prompt_limit** | **int** | The most prompts this project can hold, set by the account owner or a co-owner (Account Settings &gt; Prompt Limits). Null when the project has no limit of its own; the account&#39;s plan allowance applies either way | [optional]
**project_type** | **string** | The project type it is billed as under the account&#39;s pricing agreement, such as core or lean (its own, else the account&#39;s default type). Null for accounts without per-project types and for pitch projects | [optional]
**stats** | [**\LLMPulse\Model\ProjectDetailsAllOfStats**](ProjectDetailsAllOfStats.md) |  | [optional]
**pitch_run** | [**\LLMPulse\Model\ProjectDetailsAllOfPitchRun**](ProjectDetailsAllOfPitchRun.md) |  | [optional]
**data_coverage** | [**\LLMPulse\Model\ProjectDetailsAllOfDataCoverage**](ProjectDetailsAllOfDataCoverage.md) |  | [optional]
**search_console** | [**\LLMPulse\Model\ProjectDetailsAllOfSearchConsole**](ProjectDetailsAllOfSearchConsole.md) |  | [optional]
**bing_webmaster** | [**\LLMPulse\Model\ProjectDetailsAllOfBingWebmaster**](ProjectDetailsAllOfBingWebmaster.md) |  | [optional]
**ai_traffic** | [**\LLMPulse\Model\ProjectDetailsAllOfAiTraffic**](ProjectDetailsAllOfAiTraffic.md) |  | [optional]
**agent_traffic** | [**\LLMPulse\Model\ProjectDetailsAllOfAgentTraffic**](ProjectDetailsAllOfAgentTraffic.md) |  | [optional]
**request_id** | **string** |  | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
