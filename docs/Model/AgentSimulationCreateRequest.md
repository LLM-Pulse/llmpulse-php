# AgentSimulationCreateRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**project_id** | **int** |  |
**goal_prompt** | **string** | Task goal for the simulated agent to accomplish on the site (max 1000 characters) |
**target_url** | **string** | Public HTTP or HTTPS starting URL (defaults to the project website URL) | [optional]
**agent_profile** | **string** | Model tier and credit cost: fast (1), standard (5), frontier (20) | [optional]
**access_mode** | **string** | Execution mode: browser (isolated browser sandbox) or fetch (lightweight HTTP) | [optional]
**mode** | **string** | Branded or non-branded task framing | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
