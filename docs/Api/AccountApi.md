# LLMPulse\AccountApi

Plan, subscription window, quota consumption and API rate limits for the authenticated account. Read it before spending quota so an integration can see its remaining budget instead of discovering the ceiling by hitting it.

All URIs are relative to https://api.llmpulse.ai/api/v1, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**getAccount()**](AccountApi.md#getAccount) | **GET** /account | Account plan, quota usage and rate limits |


## `getAccount()`

```php
getAccount(): \LLMPulse\Model\GetAccount200Response
```

Account plan, quota usage and rate limits

Returns the account plan, tracking cadence, subscription window, how much of each quota is used (prompts, projects, competitors per project, monthly GEO Writer tasks, team members, active recurring GEO audits, manual GEO audit runs in the last 24 hours, AI answers spent in the current tracking window with its reset time, pitch projects created this month, with the account's pitch project access, and the share used of this month's allowance for the in-app AI assistant, which is published as a percentage, never an amount) and the published API rate limits. Limits resolve through the account owner, so a team member sees the capacity that applies to them. An unlimited quota returns limit and remaining as null with unlimited set to true, since Infinity is not representable in JSON. The subscription block is only present for callers who can access Billing and Plans in the app (the account owner, or a team member with billing access); everyone else gets the same response without that key. requests_per_minute is the ceiling of the key used for the call, not a fixed number, and api_key_expires_at is when that key stops working (null when it never expires, and for OAuth). For a key limited to some projects, the response carries nothing about the rest of the account: plan, plan_name, subscription and limits.team_members are absent, api_key_project_ids lists the key's projects, limits.prompts.used counts those projects' prompts, limits.prompts, limits.intelligence_tasks, the two GEO audit quotas and limits.prompt_executions show only remaining and unlimited (the capacity the key can still spend, without the account total), limits.pitch_projects and limits.agent_usage are absent, and the projects quota is capped at the projects it reaches. tracking_frequency stays, as the cadence those projects' data is collected at.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: BearerAuth
$config = LLMPulse\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new LLMPulse\Api\AccountApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->getAccount();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AccountApi->getAccount: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

[**\LLMPulse\Model\GetAccount200Response**](../Model/GetAccount200Response.md)

### Authorization

[BearerAuth](../../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
