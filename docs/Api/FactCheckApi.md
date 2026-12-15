# LLMPulse\FactCheckApi



All URIs are relative to https://api.llmpulse.ai/api/v1, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**getFactCheckFinding()**](FactCheckApi.md#getFactCheckFinding) | **GET** /fact_check/findings/{id} | Get a Fact Check finding (Scale plan or above) |
| [**getFactCheckSummary()**](FactCheckApi.md#getFactCheckSummary) | **GET** /fact_check/summary | Fact Check summary (Scale plan or above) |
| [**launchFactCheck()**](FactCheckApi.md#launchFactCheck) | **POST** /fact_check/runs | Launch a Fact Check run (Scale plan or above) |
| [**listFactCheckFacts()**](FactCheckApi.md#listFactCheckFacts) | **GET** /fact_check/facts | List Fact Check facts (Scale plan or above) |
| [**listFactCheckFindings()**](FactCheckApi.md#listFactCheckFindings) | **GET** /fact_check/findings | List Fact Check findings (Scale plan or above) |
| [**listFactCheckRuns()**](FactCheckApi.md#listFactCheckRuns) | **GET** /fact_check/runs | List Fact Check runs (Scale plan or above) |
| [**listFactCheckSheets()**](FactCheckApi.md#listFactCheckSheets) | **GET** /fact_check/sheets | List Fact Check fact sheets (Scale plan or above) |


## `getFactCheckFinding()`

```php
getFactCheckFinding($id, $project_id): \LLMPulse\Model\FactCheckFindingResponse
```

Get a Fact Check finding (Scale plan or above)

One finding from GET /fact_check/findings: title (what AI answers say), truth, plain-text explanation (why it is wrong) with evidence quote and URL from the brand's site, the fact it contradicts, diff_status vs the previous completed run, answers in the run and share, answers per AI model, up to five example answers (claim, quote, prompt, model, app_url), and cited pages stating the error with ownership and recommended action (update_page, request_correction or publish_correction). An id the project does not show returns 404 ERR_NOT_FOUND. Requires the Scale plan or above.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: BearerAuth
$config = LLMPulse\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new LLMPulse\Api\FactCheckApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 56; // int | The finding id from GET /fact_check/findings
$project_id = 56; // int | Project ID

try {
    $result = $apiInstance->getFactCheckFinding($id, $project_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling FactCheckApi->getFactCheckFinding: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **id** | **int**| The finding id from GET /fact_check/findings | |
| **project_id** | **int**| Project ID | |

### Return type

[**\LLMPulse\Model\FactCheckFindingResponse**](../Model/FactCheckFindingResponse.md)

### Authorization

[BearerAuth](../../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getFactCheckSummary()`

```php
getFactCheckSummary($project_id, $run_id, $fact_sheet_id, $model): \LLMPulse\Model\FactCheckSummaryResponse
```

Fact Check summary (Scale plan or above)

Summary of the latest completed Fact Check run of a project (or a specific run via run_id, or the latest completed run for a custom fact sheet via fact_sheet_id): accuracy (percentage of checked AI answers holding no confirmed error, null until a run completes), answers_checked, answers_with_error, findings by status (confirmed, partly_true, not_error), pages_stating_errors, diff against the previous completed run of the same mode and fact sheet (new, persists, resolved, accuracy_delta), any currently executing in_flight_run, and the account monthly quota. model narrows accuracy and finding counts to one AI model. Requires the Scale plan or above: otherwise ERR_PLAN_REQUIRED. Not available on a white-label portal domain (ERR_INTEGRATION_UNAVAILABLE).

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: BearerAuth
$config = LLMPulse\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new LLMPulse\Api\FactCheckApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$project_id = 56; // int | Project ID
$run_id = 56; // int | A Fact Check run id from GET /fact_check/runs. Omit to read the latest completed run. An id the project does not have returns 404 ERR_NOT_FOUND.
$fact_sheet_id = 56; // int | A fact sheet id from GET /fact_check/sheets. Reads that fact sheet's runs, latest results or facts instead of the checks against the brand's website. An id the project does not have returns 404 ERR_NOT_FOUND.
$model = 'model_example'; // string | Filter by one AI model. It must be a model enabled for the API key's user: an unknown value, or a model the user has not enabled, returns 422 ERR_INVALID_PARAM with the valid values in the message.

try {
    $result = $apiInstance->getFactCheckSummary($project_id, $run_id, $fact_sheet_id, $model);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling FactCheckApi->getFactCheckSummary: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **project_id** | **int**| Project ID | |
| **run_id** | **int**| A Fact Check run id from GET /fact_check/runs. Omit to read the latest completed run. An id the project does not have returns 404 ERR_NOT_FOUND. | [optional] |
| **fact_sheet_id** | **int**| A fact sheet id from GET /fact_check/sheets. Reads that fact sheet&#39;s runs, latest results or facts instead of the checks against the brand&#39;s website. An id the project does not have returns 404 ERR_NOT_FOUND. | [optional] |
| **model** | **string**| Filter by one AI model. It must be a model enabled for the API key&#39;s user: an unknown value, or a model the user has not enabled, returns 422 ERR_INVALID_PARAM with the valid values in the message. | [optional] |

### Return type

[**\LLMPulse\Model\FactCheckSummaryResponse**](../Model/FactCheckSummaryResponse.md)

### Authorization

[BearerAuth](../../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `launchFactCheck()`

```php
launchFactCheck($fact_check_run_launch_request): \LLMPulse\Model\FactCheckRunLaunchResponse
```

Launch a Fact Check run (Scale plan or above)

Launches an on-demand real-time Fact Check run for a project, sampling up to 300 recent brand-mentioning AI answers from the last 30 days (prioritizing brand prompts). Choose mode website (default) to check against facts read from the brand's website, or mode fact_sheet with fact_sheet_id to check against a custom fact sheet. Spends 1 run from the account's monthly Fact Check run allowance (shared across all projects; failed runs do not count). Typically completes in 2 to 4 minutes; poll GET /fact_check/runs until status is completed. Requires a read and write API key and the Scale plan or above.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: BearerAuth
$config = LLMPulse\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new LLMPulse\Api\FactCheckApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$fact_check_run_launch_request = new \LLMPulse\Model\FactCheckRunLaunchRequest(); // \LLMPulse\Model\FactCheckRunLaunchRequest

try {
    $result = $apiInstance->launchFactCheck($fact_check_run_launch_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling FactCheckApi->launchFactCheck: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **fact_check_run_launch_request** | [**\LLMPulse\Model\FactCheckRunLaunchRequest**](../Model/FactCheckRunLaunchRequest.md)|  | |

### Return type

[**\LLMPulse\Model\FactCheckRunLaunchResponse**](../Model/FactCheckRunLaunchResponse.md)

### Authorization

[BearerAuth](../../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listFactCheckFacts()`

```php
listFactCheckFacts($project_id, $fact_sheet_id, $status, $output): \LLMPulse\Model\FactCheckFactsResponse
```

List Fact Check facts (Scale plan or above)

The facts Fact Check checks AI answers against: statements about the brand read from its own website, or set by the brand's team (team true; origin customer_edit when reworded, with the site's wording in original_statement, manual when added by hand, customer_choice when the team picked a side), each with its topic, source_url and observed_on. status active facts are in use; conflict facts are what the site says against itself or against the team's fact, grouped by conflict_key, waiting for the team to pick the true one in the app; off facts were turned off by the team and are never used until turned back on. Omit status for all three. facts_status says whether the site is being read (building), was read (ready) or the last read failed, and facts_refreshed_at when it was last read; at most max_facts facts are active. fact_sheet_id lists one fact sheet's facts instead (GET /fact_check/sheets), each with its period when it has one; facts_status and facts_refreshed_at are null then. Requires the Scale plan or above.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: BearerAuth
$config = LLMPulse\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new LLMPulse\Api\FactCheckApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$project_id = 56; // int | Project ID
$fact_sheet_id = 56; // int | A fact sheet id from GET /fact_check/sheets. Reads that fact sheet's runs, latest results or facts instead of the checks against the brand's website. An id the project does not have returns 404 ERR_NOT_FOUND.
$status = 'status_example'; // string | active (in use), conflict (waiting for the team to pick a side) or off (turned off). Omit for all three.
$output = 'output_example'; // string | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. 'flat' returns the same metadata plus 'columns' and 'rows'; 'csv' returns those rows as text/csv. Errors are always returned as JSON.

try {
    $result = $apiInstance->listFactCheckFacts($project_id, $fact_sheet_id, $status, $output);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling FactCheckApi->listFactCheckFacts: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **project_id** | **int**| Project ID | |
| **fact_sheet_id** | **int**| A fact sheet id from GET /fact_check/sheets. Reads that fact sheet&#39;s runs, latest results or facts instead of the checks against the brand&#39;s website. An id the project does not have returns 404 ERR_NOT_FOUND. | [optional] |
| **status** | **string**| active (in use), conflict (waiting for the team to pick a side) or off (turned off). Omit for all three. | [optional] |
| **output** | **string**| Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. &#39;flat&#39; returns the same metadata plus &#39;columns&#39; and &#39;rows&#39;; &#39;csv&#39; returns those rows as text/csv. Errors are always returned as JSON. | [optional] |

### Return type

[**\LLMPulse\Model\FactCheckFactsResponse**](../Model/FactCheckFactsResponse.md)

### Authorization

[BearerAuth](../../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listFactCheckFindings()`

```php
listFactCheckFindings($project_id, $run_id, $fact_sheet_id, $status, $model, $page, $per_page, $output): \LLMPulse\Model\FactCheckFindingsResponse
```

List Fact Check findings (Scale plan or above)

Lists findings from the latest completed Fact Check run (or a specific run_id, or the latest completed run for fact_sheet_id), ranked most serious first (pricing, plans, policies), then most repeated. Each row includes title (what the AI answers say), truth (from the brand's facts), topic, severity, status, diff_status (new or persists vs the previous completed run), answers, share, last_seen_at, own_site (a page of the brand's own site states it), fact_id and app_url. Filter by status (confirmed default, partly_true, not_error) and model. A finding whose fact the brand's team turned off is omitted. Requires the Scale plan or above.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: BearerAuth
$config = LLMPulse\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new LLMPulse\Api\FactCheckApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$project_id = 56; // int | Project ID
$run_id = 56; // int | A Fact Check run id from GET /fact_check/runs. Omit to read the latest completed run. An id the project does not have returns 404 ERR_NOT_FOUND.
$fact_sheet_id = 56; // int | A fact sheet id from GET /fact_check/sheets. Reads that fact sheet's runs, latest results or facts instead of the checks against the brand's website. An id the project does not have returns 404 ERR_NOT_FOUND.
$status = 'confirmed'; // string | confirmed (default): confirmed errors; partly_true: true only for some plans or cases; not_error: reviewed as correct.
$model = 'model_example'; // string | Filter by one AI model. It must be a model enabled for the API key's user: an unknown value, or a model the user has not enabled, returns 422 ERR_INVALID_PARAM with the valid values in the message.
$page = 1; // int
$per_page = 20; // int
$output = 'output_example'; // string | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. 'flat' returns the same metadata plus 'columns' and 'rows'; 'csv' returns those rows as text/csv. Errors are always returned as JSON.

try {
    $result = $apiInstance->listFactCheckFindings($project_id, $run_id, $fact_sheet_id, $status, $model, $page, $per_page, $output);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling FactCheckApi->listFactCheckFindings: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **project_id** | **int**| Project ID | |
| **run_id** | **int**| A Fact Check run id from GET /fact_check/runs. Omit to read the latest completed run. An id the project does not have returns 404 ERR_NOT_FOUND. | [optional] |
| **fact_sheet_id** | **int**| A fact sheet id from GET /fact_check/sheets. Reads that fact sheet&#39;s runs, latest results or facts instead of the checks against the brand&#39;s website. An id the project does not have returns 404 ERR_NOT_FOUND. | [optional] |
| **status** | **string**| confirmed (default): confirmed errors; partly_true: true only for some plans or cases; not_error: reviewed as correct. | [optional] [default to &#39;confirmed&#39;] |
| **model** | **string**| Filter by one AI model. It must be a model enabled for the API key&#39;s user: an unknown value, or a model the user has not enabled, returns 422 ERR_INVALID_PARAM with the valid values in the message. | [optional] |
| **page** | **int**|  | [optional] [default to 1] |
| **per_page** | **int**|  | [optional] [default to 20] |
| **output** | **string**| Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. &#39;flat&#39; returns the same metadata plus &#39;columns&#39; and &#39;rows&#39;; &#39;csv&#39; returns those rows as text/csv. Errors are always returned as JSON. | [optional] |

### Return type

[**\LLMPulse\Model\FactCheckFindingsResponse**](../Model/FactCheckFindingsResponse.md)

### Authorization

[BearerAuth](../../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listFactCheckRuns()`

```php
listFactCheckRuns($project_id, $mode, $status, $fact_sheet_id, $page, $per_page, $output): \LLMPulse\Model\FactCheckRunsResponse
```

List Fact Check runs (Scale plan or above)

Lists on-demand Fact Check runs of a project, most recent first, together with the account's monthly Fact Check run quota (shared across all projects; omitted for project-scoped API keys). Each run samples up to 300 recent brand-mentioning AI answers (last 30 days) and checks them in real time against either the brand's website facts (mode website) or a custom fact sheet (mode fact_sheet). Failed runs and admin runs do not count against the monthly allowance. Requires the Scale plan or above: otherwise ERR_PLAN_REQUIRED. Not available on a white-label portal domain (ERR_INTEGRATION_UNAVAILABLE).

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: BearerAuth
$config = LLMPulse\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new LLMPulse\Api\FactCheckApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$project_id = 56; // int | Project ID
$mode = 'mode_example'; // string | Filter by launch mode (website or fact_sheet).
$status = 'status_example'; // string | Filter by run status.
$fact_sheet_id = 56; // int | A fact sheet id from GET /fact_check/sheets. Reads that fact sheet's runs, latest results or facts instead of the checks against the brand's website. An id the project does not have returns 404 ERR_NOT_FOUND.
$page = 1; // int
$per_page = 20; // int
$output = 'output_example'; // string | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. 'flat' returns the same metadata plus 'columns' and 'rows'; 'csv' returns those rows as text/csv. Errors are always returned as JSON.

try {
    $result = $apiInstance->listFactCheckRuns($project_id, $mode, $status, $fact_sheet_id, $page, $per_page, $output);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling FactCheckApi->listFactCheckRuns: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **project_id** | **int**| Project ID | |
| **mode** | **string**| Filter by launch mode (website or fact_sheet). | [optional] |
| **status** | **string**| Filter by run status. | [optional] |
| **fact_sheet_id** | **int**| A fact sheet id from GET /fact_check/sheets. Reads that fact sheet&#39;s runs, latest results or facts instead of the checks against the brand&#39;s website. An id the project does not have returns 404 ERR_NOT_FOUND. | [optional] |
| **page** | **int**|  | [optional] [default to 1] |
| **per_page** | **int**|  | [optional] [default to 20] |
| **output** | **string**| Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. &#39;flat&#39; returns the same metadata plus &#39;columns&#39; and &#39;rows&#39;; &#39;csv&#39; returns those rows as text/csv. Errors are always returned as JSON. | [optional] |

### Return type

[**\LLMPulse\Model\FactCheckRunsResponse**](../Model/FactCheckRunsResponse.md)

### Authorization

[BearerAuth](../../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listFactCheckSheets()`

```php
listFactCheckSheets($project_id, $status, $page, $per_page, $output): \LLMPulse\Model\FactCheckSheetsResponse
```

List Fact Check fact sheets (Scale plan or above)

Lists the project's custom fact sheets. A fact sheet holds the facts the brand's team set for one subject (results for a period, product launch, policy, pricing update), optionally scoped to one collection's prompts (null checks all brand-mentioning prompts). Each row counts its accepted facts, completed runs, answers checked in its latest run and confirmed errors in its latest run. Pass an id as fact_sheet_id to POST /fact_check/runs to launch a run with it, or to GET /fact_check/runs, /fact_check/summary, /fact_check/findings or /fact_check/facts to read its results. Requires the Scale plan or above.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: BearerAuth
$config = LLMPulse\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new LLMPulse\Api\FactCheckApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$project_id = 56; // int | Project ID
$status = 'status_example'; // string | draft, active or archived. Omit for all three.
$page = 1; // int
$per_page = 20; // int
$output = 'output_example'; // string | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. 'flat' returns the same metadata plus 'columns' and 'rows'; 'csv' returns those rows as text/csv. Errors are always returned as JSON.

try {
    $result = $apiInstance->listFactCheckSheets($project_id, $status, $page, $per_page, $output);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling FactCheckApi->listFactCheckSheets: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **project_id** | **int**| Project ID | |
| **status** | **string**| draft, active or archived. Omit for all three. | [optional] |
| **page** | **int**|  | [optional] [default to 1] |
| **per_page** | **int**|  | [optional] [default to 20] |
| **output** | **string**| Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. &#39;flat&#39; returns the same metadata plus &#39;columns&#39; and &#39;rows&#39;; &#39;csv&#39; returns those rows as text/csv. Errors are always returned as JSON. | [optional] |

### Return type

[**\LLMPulse\Model\FactCheckSheetsResponse**](../Model/FactCheckSheetsResponse.md)

### Authorization

[BearerAuth](../../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
