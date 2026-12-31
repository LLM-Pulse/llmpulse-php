# LLMPulse\GEOAuditsApi



All URIs are relative to https://api.llmpulse.ai/api/v1, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**checkUrlReadiness()**](GEOAuditsApi.md#checkUrlReadiness) | **POST** /agent_readiness/check_url | Check a URL for Agent Readiness |
| [**compareGeoAuditRuns()**](GEOAuditsApi.md#compareGeoAuditRuns) | **GET** /geo_audits/{id}/comparison | Compare two GEO audit runs |
| [**createGeoAudits()**](GEOAuditsApi.md#createGeoAudits) | **POST** /geo_audits | Create GEO audits |
| [**deleteGeoAudit()**](GEOAuditsApi.md#deleteGeoAudit) | **DELETE** /geo_audits/{id} | Delete (archive) a GEO audit |
| [**getAgentReadiness()**](GEOAuditsApi.md#getAgentReadiness) | **GET** /agent_readiness | Get Agent Readiness snapshot |
| [**getAgentSimulation()**](GEOAuditsApi.md#getAgentSimulation) | **GET** /agent_simulations/{id} | Get an Agent Simulation run and trace |
| [**getGeoAudit()**](GEOAuditsApi.md#getGeoAudit) | **GET** /geo_audits/{id} | Get a GEO audit |
| [**getGeoAuditRun()**](GEOAuditsApi.md#getGeoAuditRun) | **GET** /geo_audits/{geo_audit_id}/runs/{sequence} | Get a GEO audit run |
| [**listAgentReadinessPages()**](GEOAuditsApi.md#listAgentReadinessPages) | **GET** /agent_readiness/pages | List Agent Readiness page checks |
| [**listAgentSimulations()**](GEOAuditsApi.md#listAgentSimulations) | **GET** /agent_simulations | List Agent Simulation runs |
| [**listGeoAlerts()**](GEOAuditsApi.md#listGeoAlerts) | **GET** /geo_alerts | List GEO audit alerts |
| [**listGeoAuditFindings()**](GEOAuditsApi.md#listGeoAuditFindings) | **GET** /geo_audits/{geo_audit_id}/runs/{sequence}/findings | List the findings of a GEO audit run |
| [**listGeoAuditIssues()**](GEOAuditsApi.md#listGeoAuditIssues) | **GET** /geo_audits/{geo_audit_id}/issues | List the issues of a GEO audit |
| [**listGeoAuditRuns()**](GEOAuditsApi.md#listGeoAuditRuns) | **GET** /geo_audits/{geo_audit_id}/runs | List the runs of a GEO audit |
| [**listGeoAudits()**](GEOAuditsApi.md#listGeoAudits) | **GET** /geo_audits | List GEO audits |
| [**runAgentReadiness()**](GEOAuditsApi.md#runAgentReadiness) | **POST** /agent_readiness/scan | Run Agent Readiness scan |
| [**runAgentSimulation()**](GEOAuditsApi.md#runAgentSimulation) | **POST** /agent_simulations | Launch an Agent Simulation run |
| [**runGeoAudit()**](GEOAuditsApi.md#runGeoAudit) | **POST** /geo_audits/{geo_audit_id}/runs | Run a GEO audit now |
| [**updateGeoAudit()**](GEOAuditsApi.md#updateGeoAudit) | **PATCH** /geo_audits/{id} | Update a GEO audit |
| [**updateGeoAuditIssue()**](GEOAuditsApi.md#updateGeoAuditIssue) | **PATCH** /geo_audits/{geo_audit_id}/issues/{id} | Accept or reopen a GEO audit issue |


## `checkUrlReadiness()`

```php
checkUrlReadiness($agent_readiness_check_url_request): \LLMPulse\Model\AgentReadinessCheckUrlResponse
```

Check a URL for Agent Readiness

Queues an ad-hoc Agent Readiness check for a single public HTTP or HTTPS URL in the project. Private, loopback and non-HTTP URLs are refused with 422 ERR_INVALID_PARAM. Up to 20 checks per project per hour and 100 per account per day (429 ERR_RATE_LIMITED). Requires a `read_write` scope API key.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: BearerAuth
$config = LLMPulse\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new LLMPulse\Api\GEOAuditsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$agent_readiness_check_url_request = new \LLMPulse\Model\AgentReadinessCheckUrlRequest(); // \LLMPulse\Model\AgentReadinessCheckUrlRequest

try {
    $result = $apiInstance->checkUrlReadiness($agent_readiness_check_url_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling GEOAuditsApi->checkUrlReadiness: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **agent_readiness_check_url_request** | [**\LLMPulse\Model\AgentReadinessCheckUrlRequest**](../Model/AgentReadinessCheckUrlRequest.md)|  | |

### Return type

[**\LLMPulse\Model\AgentReadinessCheckUrlResponse**](../Model/AgentReadinessCheckUrlResponse.md)

### Authorization

[BearerAuth](../../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `compareGeoAuditRuns()`

```php
compareGeoAuditRuns($project_id, $id, $from_run, $to_run): \LLMPulse\Model\GeoAuditComparison
```

Compare two GEO audit runs

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: BearerAuth
$config = LLMPulse\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new LLMPulse\Api\GEOAuditsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$project_id = 56; // int | Project ID
$id = 'id_example'; // string | Audit id
$from_run = 56; // int | Run number to compare from (default the run before to_run)
$to_run = 56; // int | Run number to compare to (default the latest completed run)

try {
    $result = $apiInstance->compareGeoAuditRuns($project_id, $id, $from_run, $to_run);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling GEOAuditsApi->compareGeoAuditRuns: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **project_id** | **int**| Project ID | |
| **id** | **string**| Audit id | |
| **from_run** | **int**| Run number to compare from (default the run before to_run) | [optional] |
| **to_run** | **int**| Run number to compare to (default the latest completed run) | [optional] |

### Return type

[**\LLMPulse\Model\GeoAuditComparison**](../Model/GeoAuditComparison.md)

### Authorization

[BearerAuth](../../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `createGeoAudits()`

```php
createGeoAudits($geo_audit_create_request): \LLMPulse\Model\GeoAuditCreateResponse
```

Create GEO audits

Creates one audit per entry of audit_types (content_readiness or discoverability) and starts the first run of each (counts against the manual run limits: 6 per audit per hour, 200 per account per day). Retired types (agent_readiness, robots_txt, crawlability, schema, site_structure) are rejected with 422 ERR_INVALID_PARAM; use /agent_readiness endpoints instead. Creating an audit that was archived restores it with its history. Requires a `read_write` scope API key.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: BearerAuth
$config = LLMPulse\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new LLMPulse\Api\GEOAuditsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$geo_audit_create_request = new \LLMPulse\Model\GeoAuditCreateRequest(); // \LLMPulse\Model\GeoAuditCreateRequest

try {
    $result = $apiInstance->createGeoAudits($geo_audit_create_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling GEOAuditsApi->createGeoAudits: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **geo_audit_create_request** | [**\LLMPulse\Model\GeoAuditCreateRequest**](../Model/GeoAuditCreateRequest.md)|  | |

### Return type

[**\LLMPulse\Model\GeoAuditCreateResponse**](../Model/GeoAuditCreateResponse.md)

### Authorization

[BearerAuth](../../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `deleteGeoAudit()`

```php
deleteGeoAudit($project_id, $id): \LLMPulse\Model\GeoAuditArchived
```

Delete (archive) a GEO audit

Archives the audit. Requires a `read_write` scope API key and, for team members, delete permission on Agent Readiness.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: BearerAuth
$config = LLMPulse\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new LLMPulse\Api\GEOAuditsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$project_id = 56; // int | Project ID
$id = 'id_example'; // string | Audit id

try {
    $result = $apiInstance->deleteGeoAudit($project_id, $id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling GEOAuditsApi->deleteGeoAudit: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **project_id** | **int**| Project ID | |
| **id** | **string**| Audit id | |

### Return type

[**\LLMPulse\Model\GeoAuditArchived**](../Model/GeoAuditArchived.md)

### Authorization

[BearerAuth](../../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getAgentReadiness()`

```php
getAgentReadiness($project_id, $include_checks, $level, $status): \LLMPulse\Model\AgentReadinessResponse
```

Get Agent Readiness snapshot

Returns the latest completed (or in-flight) Agent Readiness scan for a project, including its 5-level progressive readiness score, grade, blocking check IDs for the next level, level breakdown, and individual checks.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: BearerAuth
$config = LLMPulse\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new LLMPulse\Api\GEOAuditsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$project_id = 56; // int | Project ID
$include_checks = True; // bool | Include the full checks array in the response (default true).
$level = 56; // int | Filter checks to one readiness level (1 Reachable through 5 Transactable).
$status = 'status_example'; // string | Filter checks by status.

try {
    $result = $apiInstance->getAgentReadiness($project_id, $include_checks, $level, $status);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling GEOAuditsApi->getAgentReadiness: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **project_id** | **int**| Project ID | |
| **include_checks** | **bool**| Include the full checks array in the response (default true). | [optional] |
| **level** | **int**| Filter checks to one readiness level (1 Reachable through 5 Transactable). | [optional] |
| **status** | **string**| Filter checks by status. | [optional] |

### Return type

[**\LLMPulse\Model\AgentReadinessResponse**](../Model/AgentReadinessResponse.md)

### Authorization

[BearerAuth](../../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getAgentSimulation()`

```php
getAgentSimulation($id, $project_id): \LLMPulse\Model\AgentSimulationRunDetail
```

Get an Agent Simulation run and trace

Returns a single Agent Simulation run and its ordered step-by-step trace. Requires Scale+ plan or above.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: BearerAuth
$config = LLMPulse\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new LLMPulse\Api\GEOAuditsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string | Simulation run public ID.
$project_id = 56; // int | Project ID

try {
    $result = $apiInstance->getAgentSimulation($id, $project_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling GEOAuditsApi->getAgentSimulation: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **id** | **string**| Simulation run public ID. | |
| **project_id** | **int**| Project ID | |

### Return type

[**\LLMPulse\Model\AgentSimulationRunDetail**](../Model/AgentSimulationRunDetail.md)

### Authorization

[BearerAuth](../../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getGeoAudit()`

```php
getGeoAudit($project_id, $id): \LLMPulse\Model\GeoAuditResponse
```

Get a GEO audit

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: BearerAuth
$config = LLMPulse\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new LLMPulse\Api\GEOAuditsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$project_id = 56; // int | Project ID
$id = 'id_example'; // string | Audit id

try {
    $result = $apiInstance->getGeoAudit($project_id, $id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling GEOAuditsApi->getGeoAudit: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **project_id** | **int**| Project ID | |
| **id** | **string**| Audit id | |

### Return type

[**\LLMPulse\Model\GeoAuditResponse**](../Model/GeoAuditResponse.md)

### Authorization

[BearerAuth](../../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getGeoAuditRun()`

```php
getGeoAuditRun($project_id, $geo_audit_id, $sequence): \LLMPulse\Model\GeoAuditRunDetail
```

Get a GEO audit run

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: BearerAuth
$config = LLMPulse\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new LLMPulse\Api\GEOAuditsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$project_id = 56; // int | Project ID
$geo_audit_id = 'geo_audit_id_example'; // string | Audit id
$sequence = 56; // int | Run number within the audit

try {
    $result = $apiInstance->getGeoAuditRun($project_id, $geo_audit_id, $sequence);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling GEOAuditsApi->getGeoAuditRun: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **project_id** | **int**| Project ID | |
| **geo_audit_id** | **string**| Audit id | |
| **sequence** | **int**| Run number within the audit | |

### Return type

[**\LLMPulse\Model\GeoAuditRunDetail**](../Model/GeoAuditRunDetail.md)

### Authorization

[BearerAuth](../../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listAgentReadinessPages()`

```php
listAgentReadinessPages($project_id, $source, $status, $page, $per_page, $output): \LLMPulse\Model\AgentReadinessPageCheckList
```

List Agent Readiness page checks

Lists sampled and ad-hoc Agent Readiness page checks for a project, newest first. Supports flat and CSV output.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: BearerAuth
$config = LLMPulse\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new LLMPulse\Api\GEOAuditsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$project_id = 56; // int | Project ID
$source = 'source_example'; // string | Filter by how the URL entered the check set.
$status = 'status_example'; // string | Filter by page check status.
$page = 1; // int
$per_page = 20; // int
$output = 'output_example'; // string | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. 'flat' returns the same metadata plus 'columns' and 'rows'; 'csv' returns those rows as text/csv. Errors are always returned as JSON.

try {
    $result = $apiInstance->listAgentReadinessPages($project_id, $source, $status, $page, $per_page, $output);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling GEOAuditsApi->listAgentReadinessPages: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **project_id** | **int**| Project ID | |
| **source** | **string**| Filter by how the URL entered the check set. | [optional] |
| **status** | **string**| Filter by page check status. | [optional] |
| **page** | **int**|  | [optional] [default to 1] |
| **per_page** | **int**|  | [optional] [default to 20] |
| **output** | **string**| Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. &#39;flat&#39; returns the same metadata plus &#39;columns&#39; and &#39;rows&#39;; &#39;csv&#39; returns those rows as text/csv. Errors are always returned as JSON. | [optional] |

### Return type

[**\LLMPulse\Model\AgentReadinessPageCheckList**](../Model/AgentReadinessPageCheckList.md)

### Authorization

[BearerAuth](../../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listAgentSimulations()`

```php
listAgentSimulations($project_id, $status, $outcome, $agent_profile, $page, $per_page, $output): \LLMPulse\Model\AgentSimulationRunList
```

List Agent Simulation runs

Lists synthetic Agent Simulation runs for a project, newest first. Requires Scale+ plan or above.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: BearerAuth
$config = LLMPulse\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new LLMPulse\Api\GEOAuditsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$project_id = 56; // int | Project ID
$status = 'status_example'; // string | Filter by run status.
$outcome = 'outcome_example'; // string | Filter by final simulation outcome.
$agent_profile = 'agent_profile_example'; // string | Filter by model tier (`fast`, `standard`, `frontier`).
$page = 1; // int
$per_page = 20; // int
$output = 'output_example'; // string | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. 'flat' returns the same metadata plus 'columns' and 'rows'; 'csv' returns those rows as text/csv. Errors are always returned as JSON.

try {
    $result = $apiInstance->listAgentSimulations($project_id, $status, $outcome, $agent_profile, $page, $per_page, $output);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling GEOAuditsApi->listAgentSimulations: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **project_id** | **int**| Project ID | |
| **status** | **string**| Filter by run status. | [optional] |
| **outcome** | **string**| Filter by final simulation outcome. | [optional] |
| **agent_profile** | **string**| Filter by model tier (&#x60;fast&#x60;, &#x60;standard&#x60;, &#x60;frontier&#x60;). | [optional] |
| **page** | **int**|  | [optional] [default to 1] |
| **per_page** | **int**|  | [optional] [default to 20] |
| **output** | **string**| Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. &#39;flat&#39; returns the same metadata plus &#39;columns&#39; and &#39;rows&#39;; &#39;csv&#39; returns those rows as text/csv. Errors are always returned as JSON. | [optional] |

### Return type

[**\LLMPulse\Model\AgentSimulationRunList**](../Model/AgentSimulationRunList.md)

### Authorization

[BearerAuth](../../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listGeoAlerts()`

```php
listGeoAlerts($project_id, $audit_id, $page, $per_page): \LLMPulse\Model\GeoAlertList
```

List GEO audit alerts

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: BearerAuth
$config = LLMPulse\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new LLMPulse\Api\GEOAuditsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$project_id = 56; // int | Project ID
$audit_id = 'audit_id_example'; // string | Only alerts of this audit
$page = 1; // int
$per_page = 20; // int

try {
    $result = $apiInstance->listGeoAlerts($project_id, $audit_id, $page, $per_page);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling GEOAuditsApi->listGeoAlerts: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **project_id** | **int**| Project ID | |
| **audit_id** | **string**| Only alerts of this audit | [optional] |
| **page** | **int**|  | [optional] [default to 1] |
| **per_page** | **int**|  | [optional] [default to 20] |

### Return type

[**\LLMPulse\Model\GeoAlertList**](../Model/GeoAlertList.md)

### Authorization

[BearerAuth](../../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listGeoAuditFindings()`

```php
listGeoAuditFindings($project_id, $geo_audit_id, $sequence, $page, $per_page, $output): \LLMPulse\Model\GeoAuditFindingList
```

List the findings of a GEO audit run

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: BearerAuth
$config = LLMPulse\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new LLMPulse\Api\GEOAuditsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$project_id = 56; // int | Project ID
$geo_audit_id = 'geo_audit_id_example'; // string | Audit id
$sequence = 56; // int | Run number within the audit
$page = 1; // int
$per_page = 20; // int
$output = 'output_example'; // string | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. 'flat' returns the same metadata plus 'columns' and 'rows'; 'csv' returns those rows as text/csv. Errors are always returned as JSON.

try {
    $result = $apiInstance->listGeoAuditFindings($project_id, $geo_audit_id, $sequence, $page, $per_page, $output);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling GEOAuditsApi->listGeoAuditFindings: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **project_id** | **int**| Project ID | |
| **geo_audit_id** | **string**| Audit id | |
| **sequence** | **int**| Run number within the audit | |
| **page** | **int**|  | [optional] [default to 1] |
| **per_page** | **int**|  | [optional] [default to 20] |
| **output** | **string**| Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. &#39;flat&#39; returns the same metadata plus &#39;columns&#39; and &#39;rows&#39;; &#39;csv&#39; returns those rows as text/csv. Errors are always returned as JSON. | [optional] |

### Return type

[**\LLMPulse\Model\GeoAuditFindingList**](../Model/GeoAuditFindingList.md)

### Authorization

[BearerAuth](../../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listGeoAuditIssues()`

```php
listGeoAuditIssues($project_id, $geo_audit_id, $state, $page, $per_page): \LLMPulse\Model\GeoAuditIssueList
```

List the issues of a GEO audit

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: BearerAuth
$config = LLMPulse\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new LLMPulse\Api\GEOAuditsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$project_id = 56; // int | Project ID
$geo_audit_id = 'geo_audit_id_example'; // string | Audit id
$state = 'state_example'; // string | open means open and not accepted; default all
$page = 1; // int
$per_page = 20; // int

try {
    $result = $apiInstance->listGeoAuditIssues($project_id, $geo_audit_id, $state, $page, $per_page);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling GEOAuditsApi->listGeoAuditIssues: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **project_id** | **int**| Project ID | |
| **geo_audit_id** | **string**| Audit id | |
| **state** | **string**| open means open and not accepted; default all | [optional] |
| **page** | **int**|  | [optional] [default to 1] |
| **per_page** | **int**|  | [optional] [default to 20] |

### Return type

[**\LLMPulse\Model\GeoAuditIssueList**](../Model/GeoAuditIssueList.md)

### Authorization

[BearerAuth](../../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listGeoAuditRuns()`

```php
listGeoAuditRuns($project_id, $geo_audit_id, $page, $per_page, $output): \LLMPulse\Model\GeoAuditRunList
```

List the runs of a GEO audit

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: BearerAuth
$config = LLMPulse\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new LLMPulse\Api\GEOAuditsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$project_id = 56; // int | Project ID
$geo_audit_id = 'geo_audit_id_example'; // string | Audit id
$page = 1; // int
$per_page = 20; // int
$output = 'output_example'; // string | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. 'flat' returns the same metadata plus 'columns' and 'rows'; 'csv' returns those rows as text/csv. Errors are always returned as JSON.

try {
    $result = $apiInstance->listGeoAuditRuns($project_id, $geo_audit_id, $page, $per_page, $output);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling GEOAuditsApi->listGeoAuditRuns: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **project_id** | **int**| Project ID | |
| **geo_audit_id** | **string**| Audit id | |
| **page** | **int**|  | [optional] [default to 1] |
| **per_page** | **int**|  | [optional] [default to 20] |
| **output** | **string**| Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. &#39;flat&#39; returns the same metadata plus &#39;columns&#39; and &#39;rows&#39;; &#39;csv&#39; returns those rows as text/csv. Errors are always returned as JSON. | [optional] |

### Return type

[**\LLMPulse\Model\GeoAuditRunList**](../Model/GeoAuditRunList.md)

### Authorization

[BearerAuth](../../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listGeoAudits()`

```php
listGeoAudits($project_id, $audit_type, $status, $cadence, $page, $per_page): \LLMPulse\Model\GeoAuditList
```

List GEO audits

Lists the project's audits, most recently updated first, including historical audits of retired types (agent_readiness, robots_txt, crawlability, schema, site_structure). Archived audits are left out unless status=archived.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: BearerAuth
$config = LLMPulse\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new LLMPulse\Api\GEOAuditsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$project_id = 56; // int | Project ID
$audit_type = 'audit_type_example'; // string
$status = 'status_example'; // string
$cadence = 'cadence_example'; // string
$page = 1; // int
$per_page = 20; // int

try {
    $result = $apiInstance->listGeoAudits($project_id, $audit_type, $status, $cadence, $page, $per_page);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling GEOAuditsApi->listGeoAudits: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **project_id** | **int**| Project ID | |
| **audit_type** | **string**|  | [optional] |
| **status** | **string**|  | [optional] |
| **cadence** | **string**|  | [optional] |
| **page** | **int**|  | [optional] [default to 1] |
| **per_page** | **int**|  | [optional] [default to 20] |

### Return type

[**\LLMPulse\Model\GeoAuditList**](../Model/GeoAuditList.md)

### Authorization

[BearerAuth](../../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `runAgentReadiness()`

```php
runAgentReadiness($agent_readiness_scan_launch_request): \LLMPulse\Model\AgentReadinessScanLaunchResponse
```

Run Agent Readiness scan

Queues a new Agent Readiness scan for the project domain, returning the queued scan immediately (or the existing in-flight scan when one is already running). Subject to a 15-minute cooldown, 6 manual scans per hour per project and 50 per day per account. Requires a `read_write` scope API key.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: BearerAuth
$config = LLMPulse\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new LLMPulse\Api\GEOAuditsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$agent_readiness_scan_launch_request = new \LLMPulse\Model\AgentReadinessScanLaunchRequest(); // \LLMPulse\Model\AgentReadinessScanLaunchRequest

try {
    $result = $apiInstance->runAgentReadiness($agent_readiness_scan_launch_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling GEOAuditsApi->runAgentReadiness: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **agent_readiness_scan_launch_request** | [**\LLMPulse\Model\AgentReadinessScanLaunchRequest**](../Model/AgentReadinessScanLaunchRequest.md)|  | |

### Return type

[**\LLMPulse\Model\AgentReadinessScanLaunchResponse**](../Model/AgentReadinessScanLaunchResponse.md)

### Authorization

[BearerAuth](../../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `runAgentSimulation()`

```php
runAgentSimulation($agent_simulation_create_request): \LLMPulse\Model\AgentSimulationRunCreated
```

Launch an Agent Simulation run

Queues a synthetic Agent Simulation run against a public HTTP or HTTPS URL. Spends monthly simulation credits (`fast`: 1, `standard`: 5, `frontier`: 20; credits expire monthly with no rollover). Requires Scale+ plan or above and a `read_write` scope API key.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: BearerAuth
$config = LLMPulse\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new LLMPulse\Api\GEOAuditsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$agent_simulation_create_request = new \LLMPulse\Model\AgentSimulationCreateRequest(); // \LLMPulse\Model\AgentSimulationCreateRequest

try {
    $result = $apiInstance->runAgentSimulation($agent_simulation_create_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling GEOAuditsApi->runAgentSimulation: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **agent_simulation_create_request** | [**\LLMPulse\Model\AgentSimulationCreateRequest**](../Model/AgentSimulationCreateRequest.md)|  | |

### Return type

[**\LLMPulse\Model\AgentSimulationRunCreated**](../Model/AgentSimulationRunCreated.md)

### Authorization

[BearerAuth](../../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `runGeoAudit()`

```php
runGeoAudit($project_id, $geo_audit_id): \LLMPulse\Model\GeoAuditRunResponse
```

Run a GEO audit now

Starts a run of an active audit (content_readiness or discoverability) and returns it with status queued; poll GET /geo_audits/{geo_audit_id}/runs/{sequence} until status is completed, failed or unreachable. Retired audit types (agent_readiness, robots_txt, crawlability, schema, site_structure) return 422 ERR_INVALID_PARAM; use POST /agent_readiness/scan or POST /agent_readiness/check_url instead. Limited to 6 manual runs per audit per rolling hour and 200 per account per day (ERR_LIMIT_REACHED). Requires a `read_write` scope API key.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: BearerAuth
$config = LLMPulse\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new LLMPulse\Api\GEOAuditsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$project_id = 56; // int | Project ID
$geo_audit_id = 'geo_audit_id_example'; // string | Audit id

try {
    $result = $apiInstance->runGeoAudit($project_id, $geo_audit_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling GEOAuditsApi->runGeoAudit: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **project_id** | **int**| Project ID | |
| **geo_audit_id** | **string**| Audit id | |

### Return type

[**\LLMPulse\Model\GeoAuditRunResponse**](../Model/GeoAuditRunResponse.md)

### Authorization

[BearerAuth](../../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `updateGeoAudit()`

```php
updateGeoAudit($id, $geo_audit_update_request): \LLMPulse\Model\GeoAuditResponse
```

Update a GEO audit

Updates email alerts, status, or schedule on an audit. Retired audit types can only be paused, archived, or have email alerts toggled (rescheduling or resuming returns `422 ERR_INVALID_PARAM`). Current creatable audit types are one-off. Requires a `read_write` scope API key and, for team members, update permission on Agent Readiness (archiving also requires delete permission).

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: BearerAuth
$config = LLMPulse\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new LLMPulse\Api\GEOAuditsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string | Audit id
$geo_audit_update_request = new \LLMPulse\Model\GeoAuditUpdateRequest(); // \LLMPulse\Model\GeoAuditUpdateRequest

try {
    $result = $apiInstance->updateGeoAudit($id, $geo_audit_update_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling GEOAuditsApi->updateGeoAudit: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **id** | **string**| Audit id | |
| **geo_audit_update_request** | [**\LLMPulse\Model\GeoAuditUpdateRequest**](../Model/GeoAuditUpdateRequest.md)|  | |

### Return type

[**\LLMPulse\Model\GeoAuditResponse**](../Model/GeoAuditResponse.md)

### Authorization

[BearerAuth](../../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `updateGeoAuditIssue()`

```php
updateGeoAuditIssue($geo_audit_id, $id, $geo_audit_issue_update_request): \LLMPulse\Model\GeoAuditIssueResponse
```

Accept or reopen a GEO audit issue

Requires a `read_write` scope API key and, for team members, update permission on Agent Readiness.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: BearerAuth
$config = LLMPulse\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new LLMPulse\Api\GEOAuditsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$geo_audit_id = 'geo_audit_id_example'; // string | Audit id
$id = 56; // int | Issue id
$geo_audit_issue_update_request = new \LLMPulse\Model\GeoAuditIssueUpdateRequest(); // \LLMPulse\Model\GeoAuditIssueUpdateRequest

try {
    $result = $apiInstance->updateGeoAuditIssue($geo_audit_id, $id, $geo_audit_issue_update_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling GEOAuditsApi->updateGeoAuditIssue: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **geo_audit_id** | **string**| Audit id | |
| **id** | **int**| Issue id | |
| **geo_audit_issue_update_request** | [**\LLMPulse\Model\GeoAuditIssueUpdateRequest**](../Model/GeoAuditIssueUpdateRequest.md)|  | |

### Return type

[**\LLMPulse\Model\GeoAuditIssueResponse**](../Model/GeoAuditIssueResponse.md)

### Authorization

[BearerAuth](../../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
