# LLMPulse\SiteCrawlerApi



All URIs are relative to https://api.llmpulse.ai/api/v1, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**compareSiteCrawls()**](SiteCrawlerApi.md#compareSiteCrawls) | **GET** /site_crawls/{id}/compare | Compare two Site Crawler runs |
| [**controlSiteCrawl()**](SiteCrawlerApi.md#controlSiteCrawl) | **POST** /site_crawls/{id}/control | Control an active Site Crawler run |
| [**createSiteCrawlExport()**](SiteCrawlerApi.md#createSiteCrawlExport) | **POST** /site_crawls/{id}/exports | Create a Site Crawler bulk export |
| [**createSiteCrawlExtraction()**](SiteCrawlerApi.md#createSiteCrawlExtraction) | **POST** /site_crawl_extractions | Create a custom Site Crawler extraction |
| [**deleteSiteCrawlExtraction()**](SiteCrawlerApi.md#deleteSiteCrawlExtraction) | **DELETE** /site_crawl_extractions/{id} | Delete a custom Site Crawler extraction |
| [**getSiteCrawl()**](SiteCrawlerApi.md#getSiteCrawl) | **GET** /site_crawls/{id} | Get a Site Crawler run summary |
| [**getSiteCrawlExport()**](SiteCrawlerApi.md#getSiteCrawlExport) | **GET** /site_crawls/{id}/exports/{export_id} | Get Site Crawler export status &amp; download URL |
| [**getSiteCrawlInlinks()**](SiteCrawlerApi.md#getSiteCrawlInlinks) | **GET** /site_crawls/{id}/inlinks | List internal body inlinks for a URL |
| [**getSiteCrawlIssues()**](SiteCrawlerApi.md#getSiteCrawlIssues) | **GET** /site_crawls/{id}/issues | List Site Crawler issues (5-state diff) |
| [**getSiteCrawlLiveTelemetry()**](SiteCrawlerApi.md#getSiteCrawlLiveTelemetry) | **GET** /site_crawls/{id}/live | Get live Site Crawler telemetry |
| [**getSiteCrawlLogsJoin()**](SiteCrawlerApi.md#getSiteCrawlLogsJoin) | **GET** /site_crawls/{id}/logs_join | Get Crawl x Logs cross-join report |
| [**getSiteCrawlPageContent()**](SiteCrawlerApi.md#getSiteCrawlPageContent) | **GET** /site_crawls/{id}/page_content | Fetch archived page Markdown or HTML (+ optional diff) |
| [**getSiteCrawlSegments()**](SiteCrawlerApi.md#getSiteCrawlSegments) | **GET** /site_crawls/{id}/segments | Get Site Crawler metrics by URL Segment |
| [**getSiteCrawlStructure()**](SiteCrawlerApi.md#getSiteCrawlStructure) | **GET** /site_crawls/{id}/structure | Get Site Crawler structure report |
| [**inspectSiteCrawlUrl()**](SiteCrawlerApi.md#inspectSiteCrawlUrl) | **GET** /site_crawls/{id}/url | Inspect a single crawled URL (360-degree dossier) |
| [**listSiteCrawlExtractions()**](SiteCrawlerApi.md#listSiteCrawlExtractions) | **GET** /site_crawl_extractions | List custom Site Crawler extractions |
| [**listSiteCrawls()**](SiteCrawlerApi.md#listSiteCrawls) | **GET** /site_crawls | List Site Crawler runs |
| [**querySiteCrawlUrls()**](SiteCrawlerApi.md#querySiteCrawlUrls) | **POST** /site_crawls/{id}/urls/query | Query crawled URLs |
| [**runSiteCrawlExtractions()**](SiteCrawlerApi.md#runSiteCrawlExtractions) | **POST** /site_crawls/{id}/extractions/run | Re-run custom extractions on 30-day HTML archive |
| [**startSiteCrawl()**](SiteCrawlerApi.md#startSiteCrawl) | **POST** /site_crawls | Start a Site Crawler run |


## `compareSiteCrawls()`

```php
compareSiteCrawls($id, $project_id, $base_run_id, $sample_limit): \LLMPulse\Model\CompareSiteCrawls200Response
```

Compare two Site Crawler runs

Compares a crawl run against `base_run_id` (defaults to `previous`), returning executive deltas, robots.txt diff and sample URL transitions.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: BearerAuth
$config = LLMPulse\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new LLMPulse\Api\SiteCrawlerApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string
$project_id = 56; // int | Project ID
$base_run_id = 'previous'; // string
$sample_limit = 25; // int

try {
    $result = $apiInstance->compareSiteCrawls($id, $project_id, $base_run_id, $sample_limit);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling SiteCrawlerApi->compareSiteCrawls: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **id** | **string**|  | |
| **project_id** | **int**| Project ID | |
| **base_run_id** | **string**|  | [optional] [default to &#39;previous&#39;] |
| **sample_limit** | **int**|  | [optional] [default to 25] |

### Return type

[**\LLMPulse\Model\CompareSiteCrawls200Response**](../Model/CompareSiteCrawls200Response.md)

### Authorization

[BearerAuth](../../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `controlSiteCrawl()`

```php
controlSiteCrawl($id, $control_site_crawl_request): \LLMPulse\Model\ControlSiteCrawl200Response
```

Control an active Site Crawler run

Sends a live control command (`pause`, `resume`, `cancel`, or `speed`) to an active crawl run.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: BearerAuth
$config = LLMPulse\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new LLMPulse\Api\SiteCrawlerApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string
$control_site_crawl_request = new \LLMPulse\Model\ControlSiteCrawlRequest(); // \LLMPulse\Model\ControlSiteCrawlRequest

try {
    $result = $apiInstance->controlSiteCrawl($id, $control_site_crawl_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling SiteCrawlerApi->controlSiteCrawl: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **id** | **string**|  | |
| **control_site_crawl_request** | [**\LLMPulse\Model\ControlSiteCrawlRequest**](../Model/ControlSiteCrawlRequest.md)|  | |

### Return type

[**\LLMPulse\Model\ControlSiteCrawl200Response**](../Model/ControlSiteCrawl200Response.md)

### Authorization

[BearerAuth](../../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `createSiteCrawlExport()`

```php
createSiteCrawlExport($id, $create_site_crawl_export_request): \LLMPulse\Model\CreateSiteCrawlExport201Response
```

Create a Site Crawler bulk export

Creates an async (or inline for small files) bulk export in Parquet or gzipped CSV format.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: BearerAuth
$config = LLMPulse\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new LLMPulse\Api\SiteCrawlerApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string
$create_site_crawl_export_request = new \LLMPulse\Model\CreateSiteCrawlExportRequest(); // \LLMPulse\Model\CreateSiteCrawlExportRequest

try {
    $result = $apiInstance->createSiteCrawlExport($id, $create_site_crawl_export_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling SiteCrawlerApi->createSiteCrawlExport: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **id** | **string**|  | |
| **create_site_crawl_export_request** | [**\LLMPulse\Model\CreateSiteCrawlExportRequest**](../Model/CreateSiteCrawlExportRequest.md)|  | |

### Return type

[**\LLMPulse\Model\CreateSiteCrawlExport201Response**](../Model/CreateSiteCrawlExport201Response.md)

### Authorization

[BearerAuth](../../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `createSiteCrawlExtraction()`

```php
createSiteCrawlExtraction($create_site_crawl_extraction_request): \LLMPulse\Model\CreateSiteCrawlExtraction201Response
```

Create a custom Site Crawler extraction

Creates a project custom extraction rule (`css`, `regex`, or `jsonld`).

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: BearerAuth
$config = LLMPulse\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new LLMPulse\Api\SiteCrawlerApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$create_site_crawl_extraction_request = new \LLMPulse\Model\CreateSiteCrawlExtractionRequest(); // \LLMPulse\Model\CreateSiteCrawlExtractionRequest

try {
    $result = $apiInstance->createSiteCrawlExtraction($create_site_crawl_extraction_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling SiteCrawlerApi->createSiteCrawlExtraction: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **create_site_crawl_extraction_request** | [**\LLMPulse\Model\CreateSiteCrawlExtractionRequest**](../Model/CreateSiteCrawlExtractionRequest.md)|  | |

### Return type

[**\LLMPulse\Model\CreateSiteCrawlExtraction201Response**](../Model/CreateSiteCrawlExtraction201Response.md)

### Authorization

[BearerAuth](../../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `deleteSiteCrawlExtraction()`

```php
deleteSiteCrawlExtraction($id, $project_id): \LLMPulse\Model\DeleteSiteCrawlExtraction200Response
```

Delete a custom Site Crawler extraction

Permanently deletes a custom extraction rule belonging to the project.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: BearerAuth
$config = LLMPulse\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new LLMPulse\Api\SiteCrawlerApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 56; // int
$project_id = 56; // int | Project ID

try {
    $result = $apiInstance->deleteSiteCrawlExtraction($id, $project_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling SiteCrawlerApi->deleteSiteCrawlExtraction: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **id** | **int**|  | |
| **project_id** | **int**| Project ID | |

### Return type

[**\LLMPulse\Model\DeleteSiteCrawlExtraction200Response**](../Model/DeleteSiteCrawlExtraction200Response.md)

### Authorization

[BearerAuth](../../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getSiteCrawl()`

```php
getSiteCrawl($id, $project_id, $include_overview, $logs_days): \LLMPulse\Model\GetSiteCrawl200Response
```

Get a Site Crawler run summary

Returns the complete summary for one crawl run (or `latest`), including category Health Scores, robots.txt diff and optional overview distributions.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: BearerAuth
$config = LLMPulse\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new LLMPulse\Api\SiteCrawlerApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string | Crawl run numeric ID or `latest`.
$project_id = 56; // int | Project ID
$include_overview = true; // bool
$logs_days = 30; // int

try {
    $result = $apiInstance->getSiteCrawl($id, $project_id, $include_overview, $logs_days);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling SiteCrawlerApi->getSiteCrawl: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **id** | **string**| Crawl run numeric ID or &#x60;latest&#x60;. | |
| **project_id** | **int**| Project ID | |
| **include_overview** | **bool**|  | [optional] [default to true] |
| **logs_days** | **int**|  | [optional] [default to 30] |

### Return type

[**\LLMPulse\Model\GetSiteCrawl200Response**](../Model/GetSiteCrawl200Response.md)

### Authorization

[BearerAuth](../../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getSiteCrawlExport()`

```php
getSiteCrawlExport($id, $export_id, $project_id): \LLMPulse\Model\CreateSiteCrawlExport201Response
```

Get Site Crawler export status & download URL

Returns the current status, row count, file size and a fresh download URL for an export.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: BearerAuth
$config = LLMPulse\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new LLMPulse\Api\SiteCrawlerApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string
$export_id = 'export_id_example'; // string
$project_id = 56; // int | Project ID

try {
    $result = $apiInstance->getSiteCrawlExport($id, $export_id, $project_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling SiteCrawlerApi->getSiteCrawlExport: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **id** | **string**|  | |
| **export_id** | **string**|  | |
| **project_id** | **int**| Project ID | |

### Return type

[**\LLMPulse\Model\CreateSiteCrawlExport201Response**](../Model/CreateSiteCrawlExport201Response.md)

### Authorization

[BearerAuth](../../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getSiteCrawlInlinks()`

```php
getSiteCrawlInlinks($id, $project_id, $url_id, $path, $limit, $offset, $output): \LLMPulse\Model\GetSiteCrawlInlinks200Response
```

List internal body inlinks for a URL

Lists internal body inlinks pointing to a target URL. Supports `output=flat` and `output=csv`.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: BearerAuth
$config = LLMPulse\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new LLMPulse\Api\SiteCrawlerApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string
$project_id = 56; // int | Project ID
$url_id = 'url_id_example'; // string
$path = 'path_example'; // string
$limit = 50; // int
$offset = 0; // int
$output = 'output_example'; // string | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. 'flat' returns the same metadata plus 'columns' and 'rows'; 'csv' returns those rows as text/csv. Errors are always returned as JSON.

try {
    $result = $apiInstance->getSiteCrawlInlinks($id, $project_id, $url_id, $path, $limit, $offset, $output);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling SiteCrawlerApi->getSiteCrawlInlinks: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **id** | **string**|  | |
| **project_id** | **int**| Project ID | |
| **url_id** | **string**|  | [optional] |
| **path** | **string**|  | [optional] |
| **limit** | **int**|  | [optional] [default to 50] |
| **offset** | **int**|  | [optional] [default to 0] |
| **output** | **string**| Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. &#39;flat&#39; returns the same metadata plus &#39;columns&#39; and &#39;rows&#39;; &#39;csv&#39; returns those rows as text/csv. Errors are always returned as JSON. | [optional] |

### Return type

[**\LLMPulse\Model\GetSiteCrawlInlinks200Response**](../Model/GetSiteCrawlInlinks200Response.md)

### Authorization

[BearerAuth](../../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getSiteCrawlIssues()`

```php
getSiteCrawlIssues($id, $project_id, $compare_run_id, $issue_code, $state, $logs_days, $limit, $offset, $output): \LLMPulse\Model\GetSiteCrawlIssues200Response
```

List Site Crawler issues (5-state diff)

Lists issues detected in a crawl run with optional 5-state diff against `compare_run_id`. Supports `output=flat` and `output=csv`.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: BearerAuth
$config = LLMPulse\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new LLMPulse\Api\SiteCrawlerApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string
$project_id = 56; // int | Project ID
$compare_run_id = 'compare_run_id_example'; // string
$issue_code = 'issue_code_example'; // string
$state = 'state_example'; // string
$logs_days = 30; // int
$limit = 50; // int
$offset = 0; // int
$output = 'output_example'; // string | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. 'flat' returns the same metadata plus 'columns' and 'rows'; 'csv' returns those rows as text/csv. Errors are always returned as JSON.

try {
    $result = $apiInstance->getSiteCrawlIssues($id, $project_id, $compare_run_id, $issue_code, $state, $logs_days, $limit, $offset, $output);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling SiteCrawlerApi->getSiteCrawlIssues: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **id** | **string**|  | |
| **project_id** | **int**| Project ID | |
| **compare_run_id** | **string**|  | [optional] |
| **issue_code** | **string**|  | [optional] |
| **state** | **string**|  | [optional] |
| **logs_days** | **int**|  | [optional] [default to 30] |
| **limit** | **int**|  | [optional] [default to 50] |
| **offset** | **int**|  | [optional] [default to 0] |
| **output** | **string**| Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. &#39;flat&#39; returns the same metadata plus &#39;columns&#39; and &#39;rows&#39;; &#39;csv&#39; returns those rows as text/csv. Errors are always returned as JSON. | [optional] |

### Return type

[**\LLMPulse\Model\GetSiteCrawlIssues200Response**](../Model/GetSiteCrawlIssues200Response.md)

### Authorization

[BearerAuth](../../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getSiteCrawlLiveTelemetry()`

```php
getSiteCrawlLiveTelemetry($id, $project_id): \LLMPulse\Model\GetSiteCrawlLiveTelemetry200Response
```

Get live Site Crawler telemetry

Returns a real-time telemetry snapshot for an active or recently finished crawl run.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: BearerAuth
$config = LLMPulse\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new LLMPulse\Api\SiteCrawlerApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string
$project_id = 56; // int | Project ID

try {
    $result = $apiInstance->getSiteCrawlLiveTelemetry($id, $project_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling SiteCrawlerApi->getSiteCrawlLiveTelemetry: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **id** | **string**|  | |
| **project_id** | **int**| Project ID | |

### Return type

[**\LLMPulse\Model\GetSiteCrawlLiveTelemetry200Response**](../Model/GetSiteCrawlLiveTelemetry200Response.md)

### Authorization

[BearerAuth](../../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getSiteCrawlLogsJoin()`

```php
getSiteCrawlLogsJoin($id, $project_id, $logs_days, $sample_limit): \LLMPulse\Model\GetSiteCrawlLogsJoin200Response
```

Get Crawl x Logs cross-join report

Cross-joins crawled pages with Agent Analytics server logs to measure bot coverage, crawl waste and orphan URLs.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: BearerAuth
$config = LLMPulse\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new LLMPulse\Api\SiteCrawlerApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string
$project_id = 56; // int | Project ID
$logs_days = 30; // int
$sample_limit = 25; // int

try {
    $result = $apiInstance->getSiteCrawlLogsJoin($id, $project_id, $logs_days, $sample_limit);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling SiteCrawlerApi->getSiteCrawlLogsJoin: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **id** | **string**|  | |
| **project_id** | **int**| Project ID | |
| **logs_days** | **int**|  | [optional] [default to 30] |
| **sample_limit** | **int**|  | [optional] [default to 25] |

### Return type

[**\LLMPulse\Model\GetSiteCrawlLogsJoin200Response**](../Model/GetSiteCrawlLogsJoin200Response.md)

### Authorization

[BearerAuth](../../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getSiteCrawlPageContent()`

```php
getSiteCrawlPageContent($id, $project_id, $url_id, $path, $content_format, $source, $diff_mode, $max_chars, $compare_run_id): \LLMPulse\Model\GetSiteCrawlPageContent200Response
```

Fetch archived page Markdown or HTML (+ optional diff)

Reads a single crawled page from the 30-day HTML archive (`source=raw` or `source=rendered`), returning clean Markdown (`content_format=markdown`) or HTML, plus an optional unified diff against `compare_run_id` (`diff_mode=previous_run`) or between raw HTTP and JavaScript-rendered HTML (`diff_mode=raw_vs_rendered`).

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: BearerAuth
$config = LLMPulse\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new LLMPulse\Api\SiteCrawlerApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string
$project_id = 56; // int | Project ID
$url_id = 'url_id_example'; // string
$path = 'path_example'; // string
$content_format = 'markdown'; // string
$source = 'raw'; // string
$diff_mode = 'diff_mode_example'; // string
$max_chars = 12000; // int
$compare_run_id = 'compare_run_id_example'; // string

try {
    $result = $apiInstance->getSiteCrawlPageContent($id, $project_id, $url_id, $path, $content_format, $source, $diff_mode, $max_chars, $compare_run_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling SiteCrawlerApi->getSiteCrawlPageContent: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **id** | **string**|  | |
| **project_id** | **int**| Project ID | |
| **url_id** | **string**|  | [optional] |
| **path** | **string**|  | [optional] |
| **content_format** | **string**|  | [optional] [default to &#39;markdown&#39;] |
| **source** | **string**|  | [optional] [default to &#39;raw&#39;] |
| **diff_mode** | **string**|  | [optional] |
| **max_chars** | **int**|  | [optional] [default to 12000] |
| **compare_run_id** | **string**|  | [optional] |

### Return type

[**\LLMPulse\Model\GetSiteCrawlPageContent200Response**](../Model/GetSiteCrawlPageContent200Response.md)

### Authorization

[BearerAuth](../../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getSiteCrawlSegments()`

```php
getSiteCrawlSegments($id, $project_id, $dimension_id, $logs_days, $output): \LLMPulse\Model\GetSiteCrawlSegments200Response
```

Get Site Crawler metrics by URL Segment

Evaluates a project's Shared URL Segmentation dimension against the crawl run. Supports `output=flat` and `output=csv`.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: BearerAuth
$config = LLMPulse\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new LLMPulse\Api\SiteCrawlerApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string
$project_id = 56; // int | Project ID
$dimension_id = 56; // int
$logs_days = 30; // int
$output = 'output_example'; // string | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. 'flat' returns the same metadata plus 'columns' and 'rows'; 'csv' returns those rows as text/csv. Errors are always returned as JSON.

try {
    $result = $apiInstance->getSiteCrawlSegments($id, $project_id, $dimension_id, $logs_days, $output);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling SiteCrawlerApi->getSiteCrawlSegments: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **id** | **string**|  | |
| **project_id** | **int**| Project ID | |
| **dimension_id** | **int**|  | [optional] |
| **logs_days** | **int**|  | [optional] [default to 30] |
| **output** | **string**| Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. &#39;flat&#39; returns the same metadata plus &#39;columns&#39; and &#39;rows&#39;; &#39;csv&#39; returns those rows as text/csv. Errors are always returned as JSON. | [optional] |

### Return type

[**\LLMPulse\Model\GetSiteCrawlSegments200Response**](../Model/GetSiteCrawlSegments200Response.md)

### Authorization

[BearerAuth](../../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getSiteCrawlStructure()`

```php
getSiteCrawlStructure($id, $project_id, $section, $compare_run_id, $logs_days, $limit, $offset, $output): \LLMPulse\Model\GetSiteCrawlStructure200Response
```

Get Site Crawler structure report

Returns one structural diagnostics table selected via `section`. Supports `output=flat` and `output=csv`.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: BearerAuth
$config = LLMPulse\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new LLMPulse\Api\SiteCrawlerApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string
$project_id = 56; // int | Project ID
$section = 'robots'; // string
$compare_run_id = 'compare_run_id_example'; // string
$logs_days = 30; // int
$limit = 50; // int
$offset = 0; // int
$output = 'output_example'; // string | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. 'flat' returns the same metadata plus 'columns' and 'rows'; 'csv' returns those rows as text/csv. Errors are always returned as JSON.

try {
    $result = $apiInstance->getSiteCrawlStructure($id, $project_id, $section, $compare_run_id, $logs_days, $limit, $offset, $output);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling SiteCrawlerApi->getSiteCrawlStructure: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **id** | **string**|  | |
| **project_id** | **int**| Project ID | |
| **section** | **string**|  | [optional] [default to &#39;robots&#39;] |
| **compare_run_id** | **string**|  | [optional] |
| **logs_days** | **int**|  | [optional] [default to 30] |
| **limit** | **int**|  | [optional] [default to 50] |
| **offset** | **int**|  | [optional] [default to 0] |
| **output** | **string**| Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. &#39;flat&#39; returns the same metadata plus &#39;columns&#39; and &#39;rows&#39;; &#39;csv&#39; returns those rows as text/csv. Errors are always returned as JSON. | [optional] |

### Return type

[**\LLMPulse\Model\GetSiteCrawlStructure200Response**](../Model/GetSiteCrawlStructure200Response.md)

### Authorization

[BearerAuth](../../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `inspectSiteCrawlUrl()`

```php
inspectSiteCrawlUrl($id, $project_id, $url_id, $url, $path, $logs_days): \LLMPulse\Model\InspectSiteCrawlUrl200Response
```

Inspect a single crawled URL (360-degree dossier)

Returns the complete 360-degree diagnostic dossier for one URL identified by `url_id`, `url`, or `path`.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: BearerAuth
$config = LLMPulse\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new LLMPulse\Api\SiteCrawlerApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string
$project_id = 56; // int | Project ID
$url_id = 'url_id_example'; // string
$url = 'url_example'; // string
$path = 'path_example'; // string
$logs_days = 30; // int

try {
    $result = $apiInstance->inspectSiteCrawlUrl($id, $project_id, $url_id, $url, $path, $logs_days);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling SiteCrawlerApi->inspectSiteCrawlUrl: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **id** | **string**|  | |
| **project_id** | **int**| Project ID | |
| **url_id** | **string**|  | [optional] |
| **url** | **string**|  | [optional] |
| **path** | **string**|  | [optional] |
| **logs_days** | **int**|  | [optional] [default to 30] |

### Return type

[**\LLMPulse\Model\InspectSiteCrawlUrl200Response**](../Model/InspectSiteCrawlUrl200Response.md)

### Authorization

[BearerAuth](../../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listSiteCrawlExtractions()`

```php
listSiteCrawlExtractions($project_id, $output): \LLMPulse\Model\ListSiteCrawlExtractions200Response
```

List custom Site Crawler extractions

Lists custom extraction rules configured for the project. Supports `output=flat` and `output=csv`.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: BearerAuth
$config = LLMPulse\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new LLMPulse\Api\SiteCrawlerApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$project_id = 56; // int | Project ID
$output = 'output_example'; // string | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. 'flat' returns the same metadata plus 'columns' and 'rows'; 'csv' returns those rows as text/csv. Errors are always returned as JSON.

try {
    $result = $apiInstance->listSiteCrawlExtractions($project_id, $output);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling SiteCrawlerApi->listSiteCrawlExtractions: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **project_id** | **int**| Project ID | |
| **output** | **string**| Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. &#39;flat&#39; returns the same metadata plus &#39;columns&#39; and &#39;rows&#39;; &#39;csv&#39; returns those rows as text/csv. Errors are always returned as JSON. | [optional] |

### Return type

[**\LLMPulse\Model\ListSiteCrawlExtractions200Response**](../Model/ListSiteCrawlExtractions200Response.md)

### Authorization

[BearerAuth](../../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listSiteCrawls()`

```php
listSiteCrawls($project_id, $limit, $output): \LLMPulse\Model\ListSiteCrawls200Response
```

List Site Crawler runs

Lists Site Crawler runs for the specified project in reverse chronological order, along with non-secret crawler configuration and the account monthly URL crawl envelope. Supports `output=flat` and `output=csv`.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: BearerAuth
$config = LLMPulse\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new LLMPulse\Api\SiteCrawlerApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$project_id = 56; // int | Project ID
$limit = 50; // int
$output = 'output_example'; // string | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. 'flat' returns the same metadata plus 'columns' and 'rows'; 'csv' returns those rows as text/csv. Errors are always returned as JSON.

try {
    $result = $apiInstance->listSiteCrawls($project_id, $limit, $output);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling SiteCrawlerApi->listSiteCrawls: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **project_id** | **int**| Project ID | |
| **limit** | **int**|  | [optional] [default to 50] |
| **output** | **string**| Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. &#39;flat&#39; returns the same metadata plus &#39;columns&#39; and &#39;rows&#39;; &#39;csv&#39; returns those rows as text/csv. Errors are always returned as JSON. | [optional] |

### Return type

[**\LLMPulse\Model\ListSiteCrawls200Response**](../Model/ListSiteCrawls200Response.md)

### Authorization

[BearerAuth](../../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `querySiteCrawlUrls()`

```php
querySiteCrawlUrls($id, $query_site_crawl_urls_request, $output): \LLMPulse\Model\QuerySiteCrawlUrls200Response
```

Query crawled URLs

Read-only POST endpoint that queries crawled URLs using structured AND/OR filters, presets, or natural-language queries. Supports `output=flat` and `output=csv`.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: BearerAuth
$config = LLMPulse\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new LLMPulse\Api\SiteCrawlerApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string
$query_site_crawl_urls_request = new \LLMPulse\Model\QuerySiteCrawlUrlsRequest(); // \LLMPulse\Model\QuerySiteCrawlUrlsRequest
$output = 'output_example'; // string | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. 'flat' returns the same metadata plus 'columns' and 'rows'; 'csv' returns those rows as text/csv. Errors are always returned as JSON.

try {
    $result = $apiInstance->querySiteCrawlUrls($id, $query_site_crawl_urls_request, $output);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling SiteCrawlerApi->querySiteCrawlUrls: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **id** | **string**|  | |
| **query_site_crawl_urls_request** | [**\LLMPulse\Model\QuerySiteCrawlUrlsRequest**](../Model/QuerySiteCrawlUrlsRequest.md)|  | |
| **output** | **string**| Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. &#39;flat&#39; returns the same metadata plus &#39;columns&#39; and &#39;rows&#39;; &#39;csv&#39; returns those rows as text/csv. Errors are always returned as JSON. | [optional] |

### Return type

[**\LLMPulse\Model\QuerySiteCrawlUrls200Response**](../Model/QuerySiteCrawlUrls200Response.md)

### Authorization

[BearerAuth](../../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `runSiteCrawlExtractions()`

```php
runSiteCrawlExtractions($id, $run_site_crawl_extractions_request): \LLMPulse\Model\RunSiteCrawlExtractions200Response
```

Re-run custom extractions on 30-day HTML archive

Scans archived raw or JavaScript-rendered HTML snapshots (`source=raw|rendered`) for the crawl run and regenerates custom extraction results.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: BearerAuth
$config = LLMPulse\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new LLMPulse\Api\SiteCrawlerApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string
$run_site_crawl_extractions_request = new \LLMPulse\Model\RunSiteCrawlExtractionsRequest(); // \LLMPulse\Model\RunSiteCrawlExtractionsRequest

try {
    $result = $apiInstance->runSiteCrawlExtractions($id, $run_site_crawl_extractions_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling SiteCrawlerApi->runSiteCrawlExtractions: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **id** | **string**|  | |
| **run_site_crawl_extractions_request** | [**\LLMPulse\Model\RunSiteCrawlExtractionsRequest**](../Model/RunSiteCrawlExtractionsRequest.md)|  | |

### Return type

[**\LLMPulse\Model\RunSiteCrawlExtractions200Response**](../Model/RunSiteCrawlExtractions200Response.md)

### Authorization

[BearerAuth](../../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `startSiteCrawl()`

```php
startSiteCrawl($start_site_crawl_request): \LLMPulse\Model\StartSiteCrawl200Response
```

Start a Site Crawler run

Starts a new Site Crawler run for the project in `standard`, `list`, or `sitemap_only` mode with optional JavaScript rendering (`render_mode`: `off`, `smart`, or `full`). Pass `dry_run: true` to validate monthly crawl envelope usage and RPS caps without starting a crawl.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: BearerAuth
$config = LLMPulse\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new LLMPulse\Api\SiteCrawlerApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$start_site_crawl_request = new \LLMPulse\Model\StartSiteCrawlRequest(); // \LLMPulse\Model\StartSiteCrawlRequest

try {
    $result = $apiInstance->startSiteCrawl($start_site_crawl_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling SiteCrawlerApi->startSiteCrawl: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **start_site_crawl_request** | [**\LLMPulse\Model\StartSiteCrawlRequest**](../Model/StartSiteCrawlRequest.md)|  | |

### Return type

[**\LLMPulse\Model\StartSiteCrawl200Response**](../Model/StartSiteCrawl200Response.md)

### Authorization

[BearerAuth](../../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
