# LLMPulse\FactCheckApi



All URIs are relative to https://api.llmpulse.ai/api/v1, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**getFactCheckFinding()**](FactCheckApi.md#getFactCheckFinding) | **GET** /fact_check/findings/{id} | Get a Fact Check finding (Scale plan or above) |
| [**getFactCheckSummary()**](FactCheckApi.md#getFactCheckSummary) | **GET** /fact_check/summary | Fact Check summary (Scale plan or above) |
| [**listFactCheckFacts()**](FactCheckApi.md#listFactCheckFacts) | **GET** /fact_check/facts | List Fact Check facts (Scale plan or above) |
| [**listFactCheckFindings()**](FactCheckApi.md#listFactCheckFindings) | **GET** /fact_check/findings | List Fact Check findings (Scale plan or above) |
| [**listFactCheckSheets()**](FactCheckApi.md#listFactCheckSheets) | **GET** /fact_check/sheets | List Fact Check fact sheets (Scale plan or above) |


## `getFactCheckFinding()`

```php
getFactCheckFinding($id, $project_id, $range, $from, $to): \LLMPulse\Model\FactCheckFindingResponse
```

Get a Fact Check finding (Scale plan or above)

One finding from GET /fact_check/findings: title (what AI answers say), truth, explanation (why it is wrong) with the evidence quote and URL from the brand's site, the fact it contradicts, answers in the window that repeat it and their share of the answers checked, answers per AI model and the five latest example answers (claim, quote, prompt, model, app_url), all time. pages lists the cited pages that state the error, each with its verdict, quote, ownership (owned, competitor or third_party) and action (update_page, request_correction or publish_correction); pages_checked is false while they are still being read. series is the share per tracking period over the window, and fix_impact, once the finding is marked fixed, compares how often answers repeated it in the 30 days before the fix and since (share null when no answer was checked in that span). series is empty and fix_impact null for a not_error finding. A fact sheet's finding is read with that sheet's results, and fact_sheet names the sheet (null for a finding of the checks against the website). An id the project does not show, or any id while Fact Check is off, returns 404 ERR_NOT_FOUND. Requires the Scale plan or above.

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
$range = 56; // int | Number of days to look back, today included (alternative to from/to, which win when both are given). At most 1500. A value that is not a plain positive number returns 422 ERR_INVALID_PARAM even beside from/to.
$from = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | Start date (YYYY-MM-DD). Without from and to, the window is the last 30 days, today included; with only to, from is 30 days before today.
$to = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | End date (YYYY-MM-DD), inclusive. Defaults to today.

try {
    $result = $apiInstance->getFactCheckFinding($id, $project_id, $range, $from, $to);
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
| **range** | **int**| Number of days to look back, today included (alternative to from/to, which win when both are given). At most 1500. A value that is not a plain positive number returns 422 ERR_INVALID_PARAM even beside from/to. | [optional] |
| **from** | **\DateTime**| Start date (YYYY-MM-DD). Without from and to, the window is the last 30 days, today included; with only to, from is 30 days before today. | [optional] |
| **to** | **\DateTime**| End date (YYYY-MM-DD), inclusive. Defaults to today. | [optional] |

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
getFactCheckSummary($project_id, $fact_sheet_id, $range, $from, $to, $model): \LLMPulse\Model\FactCheckSummaryResponse
```

Fact Check summary (Scale plan or above)

Whether Fact Check is on for the project and, over the window, the accuracy: the percentage of checked AI answers that hold no confirmed error about the brand (null until an answer was checked), with answers_checked and answers_with_error, and the accuracy per tracking period (accuracy_series, granularity day, week or month from the account tracking cadence). findings counts the findings with answers in the window by status: confirmed errors, partly_true claims (true only for some plans or cases, counted against nothing) and not_error (reviewed as correct); pages_stating_errors counts the cited pages that state a confirmed error. Fact Check reads facts from the brand's own website and checks AI answers against them; a second pass against the live site confirms each error before it counts. first_results_at is null until the first check finished, and first_check counts its progress; answers_waiting and findings_verifying count the work still queued. Those three cover the fact sheet named by fact_sheet_id, or the checks against the website without it, whatever the window or model; model narrows every other count to one AI model. With enabled false (Fact Check is off for the project) every count is zero and accuracy null. fact_sheet_id reads one fact sheet (GET /fact_check/sheets) instead of the checks against the website: every count is that sheet's, fact_sheet names it, and facts_status, facts_refreshed_at and first_results_at, which describe the website, are null. Requires the Scale plan or above: otherwise ERR_PLAN_REQUIRED. Not available on a white-label portal domain (ERR_INTEGRATION_UNAVAILABLE).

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
$fact_sheet_id = 56; // int | A fact sheet id from GET /fact_check/sheets. Reads that fact sheet's results or facts instead of the checks against the brand's website. An id the project does not have returns 404 ERR_NOT_FOUND.
$range = 56; // int | Number of days to look back, today included (alternative to from/to, which win when both are given). At most 1500. A value that is not a plain positive number returns 422 ERR_INVALID_PARAM even beside from/to.
$from = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | Start date (YYYY-MM-DD). Without from and to, the window is the last 30 days, today included; with only to, from is 30 days before today.
$to = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | End date (YYYY-MM-DD), inclusive. Defaults to today.
$model = 'model_example'; // string | Filter by one AI model. It must be a model enabled for the API key's user: an unknown value, or a model the user has not enabled, returns 422 ERR_INVALID_PARAM with the valid values in the message.

try {
    $result = $apiInstance->getFactCheckSummary($project_id, $fact_sheet_id, $range, $from, $to, $model);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling FactCheckApi->getFactCheckSummary: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **project_id** | **int**| Project ID | |
| **fact_sheet_id** | **int**| A fact sheet id from GET /fact_check/sheets. Reads that fact sheet&#39;s results or facts instead of the checks against the brand&#39;s website. An id the project does not have returns 404 ERR_NOT_FOUND. | [optional] |
| **range** | **int**| Number of days to look back, today included (alternative to from/to, which win when both are given). At most 1500. A value that is not a plain positive number returns 422 ERR_INVALID_PARAM even beside from/to. | [optional] |
| **from** | **\DateTime**| Start date (YYYY-MM-DD). Without from and to, the window is the last 30 days, today included; with only to, from is 30 days before today. | [optional] |
| **to** | **\DateTime**| End date (YYYY-MM-DD), inclusive. Defaults to today. | [optional] |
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

## `listFactCheckFacts()`

```php
listFactCheckFacts($project_id, $fact_sheet_id, $status, $output): \LLMPulse\Model\FactCheckFactsResponse
```

List Fact Check facts (Scale plan or above)

The facts Fact Check checks AI answers against: statements about the brand read from its own website, or set by the brand's team (team true; origin customer_edit when reworded, with the site's wording in original_statement, manual when added by hand, customer_choice when the team picked a side), each with its topic, source_url and observed_on. status active facts are in use; conflict facts are what the site says against itself or against the team's fact, grouped by conflict_key, waiting for the team to pick the true one in the app; off facts were turned off by the team and are never used until turned back on. Omit status for all three. facts_status says whether the site is being read (building), was read (ready) or the last read failed, and facts_refreshed_at when it was last read; at most max_facts facts are active. fact_sheet_id lists one fact sheet's facts instead (GET /fact_check/sheets), each with its period when it has one; facts_status and facts_refreshed_at are null then. Empty, with enabled false, when Fact Check is off for the project. Requires the Scale plan or above.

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
$fact_sheet_id = 56; // int | A fact sheet id from GET /fact_check/sheets. Reads that fact sheet's results or facts instead of the checks against the brand's website. An id the project does not have returns 404 ERR_NOT_FOUND.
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
| **fact_sheet_id** | **int**| A fact sheet id from GET /fact_check/sheets. Reads that fact sheet&#39;s results or facts instead of the checks against the brand&#39;s website. An id the project does not have returns 404 ERR_NOT_FOUND. | [optional] |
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
listFactCheckFindings($project_id, $fact_sheet_id, $range, $from, $to, $status, $model, $fixed, $page, $per_page, $output): \LLMPulse\Model\FactCheckFindingsResponse
```

List Fact Check findings (Scale plan or above)

The findings with answers in the window: wrong statements AI answers make about the brand, each grouping every answer that repeats it. Each row carries the title (what the answers say), the truth (from the brand's facts), topic, severity (high for pricing, plans and policies, medium for product and coverage, low otherwise), answers in the window, share (percentage of the answers checked in the window that repeat it), last_seen_at, fixed_at (when someone marked its source fixed in the app), own_site (a page of the brand's own site states it, so the fix is on that site), fact_id and app_url. status confirmed (default) lists the errors a second pass against the live site confirmed; partly_true lists claims true only for some plans or cases; not_error lists the ones reviewed as correct. The most serious come first, then the most repeated. fixed=true or false keeps only the findings marked fixed or not; model keeps only the answers of one AI model, for answers and share alike. A finding whose fact the brand's team turned off is left out. fact_sheet_id lists one fact sheet's findings (GET /fact_check/sheets) instead of the checks against the website; a fact sheet's findings are always high severity. Empty, with enabled false, when Fact Check is off for the project. Requires the Scale plan or above.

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
$fact_sheet_id = 56; // int | A fact sheet id from GET /fact_check/sheets. Reads that fact sheet's results or facts instead of the checks against the brand's website. An id the project does not have returns 404 ERR_NOT_FOUND.
$range = 56; // int | Number of days to look back, today included (alternative to from/to, which win when both are given). At most 1500. A value that is not a plain positive number returns 422 ERR_INVALID_PARAM even beside from/to.
$from = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | Start date (YYYY-MM-DD). Without from and to, the window is the last 30 days, today included; with only to, from is 30 days before today.
$to = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | End date (YYYY-MM-DD), inclusive. Defaults to today.
$status = 'confirmed'; // string | confirmed (default): confirmed errors; partly_true: true only for some plans or cases; not_error: reviewed as correct.
$model = 'model_example'; // string | Filter by one AI model. It must be a model enabled for the API key's user: an unknown value, or a model the user has not enabled, returns 422 ERR_INVALID_PARAM with the valid values in the message.
$fixed = True; // bool | true: only findings marked fixed; false: only those not marked fixed. Omit for both.
$page = 1; // int
$per_page = 20; // int
$output = 'output_example'; // string | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. 'flat' returns the same metadata plus 'columns' and 'rows'; 'csv' returns those rows as text/csv. Errors are always returned as JSON.

try {
    $result = $apiInstance->listFactCheckFindings($project_id, $fact_sheet_id, $range, $from, $to, $status, $model, $fixed, $page, $per_page, $output);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling FactCheckApi->listFactCheckFindings: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **project_id** | **int**| Project ID | |
| **fact_sheet_id** | **int**| A fact sheet id from GET /fact_check/sheets. Reads that fact sheet&#39;s results or facts instead of the checks against the brand&#39;s website. An id the project does not have returns 404 ERR_NOT_FOUND. | [optional] |
| **range** | **int**| Number of days to look back, today included (alternative to from/to, which win when both are given). At most 1500. A value that is not a plain positive number returns 422 ERR_INVALID_PARAM even beside from/to. | [optional] |
| **from** | **\DateTime**| Start date (YYYY-MM-DD). Without from and to, the window is the last 30 days, today included; with only to, from is 30 days before today. | [optional] |
| **to** | **\DateTime**| End date (YYYY-MM-DD), inclusive. Defaults to today. | [optional] |
| **status** | **string**| confirmed (default): confirmed errors; partly_true: true only for some plans or cases; not_error: reviewed as correct. | [optional] [default to &#39;confirmed&#39;] |
| **model** | **string**| Filter by one AI model. It must be a model enabled for the API key&#39;s user: an unknown value, or a model the user has not enabled, returns 422 ERR_INVALID_PARAM with the valid values in the message. | [optional] |
| **fixed** | **bool**| true: only findings marked fixed; false: only those not marked fixed. Omit for both. | [optional] |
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

## `listFactCheckSheets()`

```php
listFactCheckSheets($project_id, $status, $page, $per_page, $output): \LLMPulse\Model\FactCheckSheetsResponse
```

List Fact Check fact sheets (Scale plan or above)

The project's fact sheets. A fact sheet holds the facts the brand's team set for one subject, such as its results for a period, a product launch, a policy or an event, and checks the answers to one collection's prompts against them instead of against the facts read from the website. status draft sheets check nothing yet; active sheets check answers from checks_from until checks_until, or until another sheet of the same collection replaces them; archived sheets keep their results. period is null when the facts are simply true now. Each row counts its accepted facts, the answers it checked to date and its confirmed errors. Active sheets come first, then drafts, then archived ones, the latest first. Pass an id as fact_sheet_id to GET /fact_check/summary, /fact_check/findings or /fact_check/facts for its results. Empty, with enabled false, when Fact Check is off for the project. Requires the Scale plan or above.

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
