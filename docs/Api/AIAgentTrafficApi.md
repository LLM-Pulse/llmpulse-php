# LLMPulse\AIAgentTrafficApi



All URIs are relative to https://api.llmpulse.ai/api/v1, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**createAgentTrafficExport()**](AIAgentTrafficApi.md#createAgentTrafficExport) | **POST** /agent_traffic/exports | Create an Agent Analytics bulk export (Scale plan or above) |
| [**createUrlSegmentation()**](AIAgentTrafficApi.md#createUrlSegmentation) | **POST** /url_segmentations | Create a Shared URL Segmentation (Scale plan or above) |
| [**deleteUrlSegmentation()**](AIAgentTrafficApi.md#deleteUrlSegmentation) | **DELETE** /url_segmentations/{id} | Delete a Shared URL Segmentation (Scale plan or above) |
| [**getAgentTraffic()**](AIAgentTrafficApi.md#getAgentTraffic) | **GET** /metrics/agent_traffic | AI bot crawler traffic (Scale plan or above) |
| [**getAgentTrafficDiagnostics()**](AIAgentTrafficApi.md#getAgentTrafficDiagnostics) | **GET** /agent_traffic/diagnostics | Agent crawl diagnostics &amp; waste audit (Scale plan or above) |
| [**getAgentTrafficExport()**](AIAgentTrafficApi.md#getAgentTrafficExport) | **GET** /agent_traffic/exports/{export_id} | Get an Agent Analytics export status &amp; download URL (Scale plan or above) |
| [**getAgentTrafficReferrals()**](AIAgentTrafficApi.md#getAgentTrafficReferrals) | **GET** /agent_traffic/referrals | Crawl-to-Human-Referral Ratio by AI operator (Scale plan or above) |
| [**getAgentTrafficSegments()**](AIAgentTrafficApi.md#getAgentTrafficSegments) | **GET** /agent_traffic/segments | Segmented AI bot &amp; crawler traffic (Scale plan or above) |
| [**getAiTraffic()**](AIAgentTrafficApi.md#getAiTraffic) | **GET** /metrics/ai_traffic | AI referral traffic (Scale plan or above) |
| [**getWebAnalyticsSchema()**](AIAgentTrafficApi.md#getWebAnalyticsSchema) | **GET** /web_analytics/schema | Web analytics query format (Growth+) |
| [**listAgentBots()**](AIAgentTrafficApi.md#listAgentBots) | **GET** /dimensions/agent_bots | AI bot catalog (Scale plan or above) |
| [**listAgentTrafficUrls()**](AIAgentTrafficApi.md#listAgentTrafficUrls) | **GET** /agent_traffic/urls | Per-URL AI bot &amp; crawler traffic (Scale plan or above) |
| [**listUrlSegmentations()**](AIAgentTrafficApi.md#listUrlSegmentations) | **GET** /url_segmentations | List Shared URL Segmentations (Scale plan or above) |
| [**previewUrlSegmentation()**](AIAgentTrafficApi.md#previewUrlSegmentation) | **POST** /url_segmentations/preview | Preview Shared URL Segmentation rules (Scale plan or above) |
| [**queryWebAnalytics()**](AIAgentTrafficApi.md#queryWebAnalytics) | **POST** /web_analytics/query | Live web analytics query (Growth+) |
| [**updateUrlSegmentation()**](AIAgentTrafficApi.md#updateUrlSegmentation) | **PATCH** /url_segmentations/{id} | Update a Shared URL Segmentation (Scale plan or above) |


## `createAgentTrafficExport()`

```php
createAgentTrafficExport($agent_traffic_export_create_request): \LLMPulse\Model\AgentTrafficExportResponse
```

Create an Agent Analytics bulk export (Scale plan or above)

Creates an Agent Analytics bulk export in EU R2 storage (csv.gz, csv, or Enterprise-only parquet) across 6 datasets (per_url, bots_summary, segments_breakdown, crawl_x_logs, diagnostics_waste, referrals_ratio). Scale exports up to 14 days and Googlebot + OAI-SearchBot in csv.gz/csv; Scale+ through Partner++ export up to 30 days plus ChatGPT-User, PerplexityBot and Claude-SearchBot; Enterprise unlocks all 47 bots, 180 days, parquet, and crawl_x_logs. Requires a read_write API key and the Scale plan or above.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: BearerAuth
$config = LLMPulse\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new LLMPulse\Api\AIAgentTrafficApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$agent_traffic_export_create_request = new \LLMPulse\Model\AgentTrafficExportCreateRequest(); // \LLMPulse\Model\AgentTrafficExportCreateRequest

try {
    $result = $apiInstance->createAgentTrafficExport($agent_traffic_export_create_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AIAgentTrafficApi->createAgentTrafficExport: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **agent_traffic_export_create_request** | [**\LLMPulse\Model\AgentTrafficExportCreateRequest**](../Model/AgentTrafficExportCreateRequest.md)|  | |

### Return type

[**\LLMPulse\Model\AgentTrafficExportResponse**](../Model/AgentTrafficExportResponse.md)

### Authorization

[BearerAuth](../../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `createUrlSegmentation()`

```php
createUrlSegmentation($url_segmentation_create_request): \LLMPulse\Model\UrlSegmentationMutationResponse
```

Create a Shared URL Segmentation (Scale plan or above)

Creates a Shared URL Segmentation dimension for a project from either structured rules or Segment Language DSL (dsl_source). Scale supports 1 dimension with up to 20 rules; Scale+ through Partner++ support up to 3 dimensions with 30 rules each; Enterprise supports up to 10 dimensions with 50 rules each. Exceeding the dimension cap returns 422 ERR_LIMIT_REACHED. Requires a read_write API key, the Scale plan or above, and Project Settings update permission for team members.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: BearerAuth
$config = LLMPulse\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new LLMPulse\Api\AIAgentTrafficApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$url_segmentation_create_request = new \LLMPulse\Model\UrlSegmentationCreateRequest(); // \LLMPulse\Model\UrlSegmentationCreateRequest

try {
    $result = $apiInstance->createUrlSegmentation($url_segmentation_create_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AIAgentTrafficApi->createUrlSegmentation: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **url_segmentation_create_request** | [**\LLMPulse\Model\UrlSegmentationCreateRequest**](../Model/UrlSegmentationCreateRequest.md)|  | |

### Return type

[**\LLMPulse\Model\UrlSegmentationMutationResponse**](../Model/UrlSegmentationMutationResponse.md)

### Authorization

[BearerAuth](../../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `deleteUrlSegmentation()`

```php
deleteUrlSegmentation($project_id, $id): \LLMPulse\Model\UrlSegmentationDeleteResponse
```

Delete a Shared URL Segmentation (Scale plan or above)

Deletes a Shared URL Segmentation dimension and its rules irreversibly. Underlying bot logs are not affected. Requires a read_write API key, the Scale plan or above, and Project Settings update permission for team members.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: BearerAuth
$config = LLMPulse\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new LLMPulse\Api\AIAgentTrafficApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$project_id = 56; // int | Project ID
$id = 56; // int | Dimension ID

try {
    $result = $apiInstance->deleteUrlSegmentation($project_id, $id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AIAgentTrafficApi->deleteUrlSegmentation: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **project_id** | **int**| Project ID | |
| **id** | **int**| Dimension ID | |

### Return type

[**\LLMPulse\Model\UrlSegmentationDeleteResponse**](../Model/UrlSegmentationDeleteResponse.md)

### Authorization

[BearerAuth](../../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getAgentTraffic()`

```php
getAgentTraffic($project_id, $range, $from, $to, $bot, $company, $group_by, $granularity): \LLMPulse\Model\AgentTrafficResponse
```

AI bot crawler traffic (Scale plan or above)

Aggregated AI bot and search crawler traffic hitting the project's origin server (Googlebot, OAI-SearchBot, GPTBot, PerplexityBot, ClaudeBot, Google-Extended, etc.). Sourced from Cloudflare, Bunny CDN, log drains, S3/CloudFront, EU R2 Dropzone, or log uploads. Requires the Scale plan or above; lower tiers receive ERR_PLAN_REQUIRED. Scale returns Googlebot and OAI-SearchBot over the last 14 days; Scale+ through Partner++ unlock 30 days plus ChatGPT-User, PerplexityBot and Claude-SearchBot; Enterprise unlocks all 47 bots and up to 180 days. A range below 1, or a window whose from is later than its to, returns ERR_INVALID_PARAM.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: BearerAuth
$config = LLMPulse\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new LLMPulse\Api\AIAgentTrafficApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$project_id = 56; // int | Project ID
$range = 56; // int | Number of days to look back (alternative to from/to, which win when both are given). A value that is not a plain positive number returns 422 ERR_INVALID_PARAM, even beside from/to.
$from = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$to = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | End of the window. A date-only value such as 2026-09-01 covers that whole day. Pass a full timestamp to end the window earlier.
$bot = 'bot_example'; // string | Filter by bot slug (e.g. gptbot, claudebot, perplexitybot)
$company = 'company_example'; // string | Filter by company (e.g. openai, anthropic, google)
$group_by = 'bot'; // string
$granularity = 'granularity_example'; // string

try {
    $result = $apiInstance->getAgentTraffic($project_id, $range, $from, $to, $bot, $company, $group_by, $granularity);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AIAgentTrafficApi->getAgentTraffic: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **project_id** | **int**| Project ID | |
| **range** | **int**| Number of days to look back (alternative to from/to, which win when both are given). A value that is not a plain positive number returns 422 ERR_INVALID_PARAM, even beside from/to. | [optional] |
| **from** | **\DateTime**|  | [optional] |
| **to** | **\DateTime**| End of the window. A date-only value such as 2026-09-01 covers that whole day. Pass a full timestamp to end the window earlier. | [optional] |
| **bot** | **string**| Filter by bot slug (e.g. gptbot, claudebot, perplexitybot) | [optional] |
| **company** | **string**| Filter by company (e.g. openai, anthropic, google) | [optional] |
| **group_by** | **string**|  | [optional] [default to &#39;bot&#39;] |
| **granularity** | **string**|  | [optional] |

### Return type

[**\LLMPulse\Model\AgentTrafficResponse**](../Model/AgentTrafficResponse.md)

### Authorization

[BearerAuth](../../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getAgentTrafficDiagnostics()`

```php
getAgentTrafficDiagnostics($project_id, $range, $from, $to, $bot, $bot_category, $host, $dimension, $segment, $verified_only, $granularity): \LLMPulse\Model\AgentTrafficDiagnosticsResponse
```

Agent crawl diagnostics & waste audit (Scale plan or above)

Crawl health diagnostics for AI bots and search crawlers: waste scorecard (2xx/3xx/4xx/5xx), exact HTTP status codes, bot verification breakdown (RFC 9421, IP CIDR, edge, unverified), TTFB latency histogram, content-type buckets, cache statuses, HTTP methods, and slowest URLs. Requires the Scale plan or above and a connected or imported agent traffic source.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: BearerAuth
$config = LLMPulse\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new LLMPulse\Api\AIAgentTrafficApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$project_id = 56; // int | Project ID
$range = 56; // int | Number of days to look back (alternative to from/to, which win when both are given). A value that is not a plain positive number returns 422 ERR_INVALID_PARAM, even beside from/to.
$from = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$to = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | End of the window. A date-only value such as 2026-09-01 covers that whole day. Pass a full timestamp to end the window earlier.
$bot = 'bot_example'; // string | Filter by bot slug (e.g. googlebot, oai_searchbot, gptbot).
$bot_category = 'bot_category_example'; // string | Filter by bot intent category.
$host = 'host_example'; // string | Filter by exact host.
$dimension = 'dimension_example'; // string | Optional Shared URL segmentation dimension slug.
$segment = 'segment_example'; // string | Optional segment slug filter within the dimension.
$verified_only = false; // bool | Only include requests verified as authentic crawlers.
$granularity = 'granularity_example'; // string

try {
    $result = $apiInstance->getAgentTrafficDiagnostics($project_id, $range, $from, $to, $bot, $bot_category, $host, $dimension, $segment, $verified_only, $granularity);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AIAgentTrafficApi->getAgentTrafficDiagnostics: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **project_id** | **int**| Project ID | |
| **range** | **int**| Number of days to look back (alternative to from/to, which win when both are given). A value that is not a plain positive number returns 422 ERR_INVALID_PARAM, even beside from/to. | [optional] |
| **from** | **\DateTime**|  | [optional] |
| **to** | **\DateTime**| End of the window. A date-only value such as 2026-09-01 covers that whole day. Pass a full timestamp to end the window earlier. | [optional] |
| **bot** | **string**| Filter by bot slug (e.g. googlebot, oai_searchbot, gptbot). | [optional] |
| **bot_category** | **string**| Filter by bot intent category. | [optional] |
| **host** | **string**| Filter by exact host. | [optional] |
| **dimension** | **string**| Optional Shared URL segmentation dimension slug. | [optional] |
| **segment** | **string**| Optional segment slug filter within the dimension. | [optional] |
| **verified_only** | **bool**| Only include requests verified as authentic crawlers. | [optional] [default to false] |
| **granularity** | **string**|  | [optional] |

### Return type

[**\LLMPulse\Model\AgentTrafficDiagnosticsResponse**](../Model/AgentTrafficDiagnosticsResponse.md)

### Authorization

[BearerAuth](../../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getAgentTrafficExport()`

```php
getAgentTrafficExport($project_id, $export_id): \LLMPulse\Model\AgentTrafficExportResponse
```

Get an Agent Analytics export status & download URL (Scale plan or above)

Returns the status, row count, file size, expiry, and a fresh presigned download URL for a completed Agent Analytics export. Requires the Scale plan or above.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: BearerAuth
$config = LLMPulse\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new LLMPulse\Api\AIAgentTrafficApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$project_id = 56; // int | Project ID
$export_id = 'export_id_example'; // string | Export public_id (e.g. aae_...).

try {
    $result = $apiInstance->getAgentTrafficExport($project_id, $export_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AIAgentTrafficApi->getAgentTrafficExport: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **project_id** | **int**| Project ID | |
| **export_id** | **string**| Export public_id (e.g. aae_...). | |

### Return type

[**\LLMPulse\Model\AgentTrafficExportResponse**](../Model/AgentTrafficExportResponse.md)

### Authorization

[BearerAuth](../../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getAgentTrafficReferrals()`

```php
getAgentTrafficReferrals($project_id, $range, $from, $to, $dimension, $segment, $output): \LLMPulse\Model\AgentTrafficReferralsResponse
```

Crawl-to-Human-Referral Ratio by AI operator (Scale plan or above)

Compares AI bot crawl volume against human referral visits by operator (OpenAI, Anthropic, Perplexity, Google, Bing), combining server-log human referrers and connected GA4 AI referral sessions. Supports output=flat and output=csv. Requires the Scale plan or above and a connected or imported agent traffic source.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: BearerAuth
$config = LLMPulse\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new LLMPulse\Api\AIAgentTrafficApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$project_id = 56; // int | Project ID
$range = 56; // int | Number of days to look back (alternative to from/to, which win when both are given). A value that is not a plain positive number returns 422 ERR_INVALID_PARAM, even beside from/to.
$from = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$to = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | End of the window. A date-only value such as 2026-09-01 covers that whole day. Pass a full timestamp to end the window earlier.
$dimension = 'dimension_example'; // string | Optional Shared URL segmentation dimension slug.
$segment = 'segment_example'; // string | Optional segment slug filter within the dimension.
$output = 'output_example'; // string | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. 'flat' returns the same metadata plus 'columns' and 'rows'; 'csv' returns those rows as text/csv. Errors are always returned as JSON.

try {
    $result = $apiInstance->getAgentTrafficReferrals($project_id, $range, $from, $to, $dimension, $segment, $output);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AIAgentTrafficApi->getAgentTrafficReferrals: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **project_id** | **int**| Project ID | |
| **range** | **int**| Number of days to look back (alternative to from/to, which win when both are given). A value that is not a plain positive number returns 422 ERR_INVALID_PARAM, even beside from/to. | [optional] |
| **from** | **\DateTime**|  | [optional] |
| **to** | **\DateTime**| End of the window. A date-only value such as 2026-09-01 covers that whole day. Pass a full timestamp to end the window earlier. | [optional] |
| **dimension** | **string**| Optional Shared URL segmentation dimension slug. | [optional] |
| **segment** | **string**| Optional segment slug filter within the dimension. | [optional] |
| **output** | **string**| Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. &#39;flat&#39; returns the same metadata plus &#39;columns&#39; and &#39;rows&#39;; &#39;csv&#39; returns those rows as text/csv. Errors are always returned as JSON. | [optional] |

### Return type

[**\LLMPulse\Model\AgentTrafficReferralsResponse**](../Model/AgentTrafficReferralsResponse.md)

### Authorization

[BearerAuth](../../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getAgentTrafficSegments()`

```php
getAgentTrafficSegments($project_id, $range, $from, $to, $dimension, $bot, $company, $host, $path, $path_match, $status, $verified_only, $active_pages_only, $output): \LLMPulse\Model\AgentTrafficSegmentsResponse
```

Segmented AI bot & crawler traffic (Scale plan or above)

Aggregated AI bot and search crawler traffic grouped by a project's Shared URL Segmentation dimension. Returns requests, unique URL count, 4xx/5xx errors, bytes, average TTFB, and traffic/URL shares per segment (including __other__). When the project has no shared dimension configured, dimension is null and data is empty. Supports output=flat and output=csv. Requires the Scale plan or above and a connected or imported agent traffic source.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: BearerAuth
$config = LLMPulse\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new LLMPulse\Api\AIAgentTrafficApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$project_id = 56; // int | Project ID
$range = 56; // int | Number of days to look back (alternative to from/to, which win when both are given). A value that is not a plain positive number returns 422 ERR_INVALID_PARAM, even beside from/to.
$from = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$to = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | End of the window. A date-only value such as 2026-09-01 covers that whole day. Pass a full timestamp to end the window earlier.
$dimension = 'dimension_example'; // string | Shared URL segmentation dimension slug (defaults to the project's primary shared dimension).
$bot = 'bot_example'; // string | Filter by bot slug (e.g. googlebot, oai_searchbot, gptbot, claudebot, perplexitybot).
$company = 'company_example'; // string | Filter by bot company (e.g. openai, anthropic, google, perplexity).
$host = 'host_example'; // string | Filter by exact host.
$path = 'path_example'; // string | Filter by URL path (substring match by default; exact match when path_match=exact).
$path_match = 'contains'; // string | How to match the path filter.
$status = 'status_example'; // string | Filter to URLs with hits in a specific HTTP status class.
$verified_only = false; // bool | Restrict to requests verified as authentic crawlers.
$active_pages_only = false; // bool | Restrict to Active Pages (crawled URLs that also received search or AI referral traffic).
$output = 'output_example'; // string | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. 'flat' returns the same metadata plus 'columns' and 'rows'; 'csv' returns those rows as text/csv. Errors are always returned as JSON.

try {
    $result = $apiInstance->getAgentTrafficSegments($project_id, $range, $from, $to, $dimension, $bot, $company, $host, $path, $path_match, $status, $verified_only, $active_pages_only, $output);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AIAgentTrafficApi->getAgentTrafficSegments: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **project_id** | **int**| Project ID | |
| **range** | **int**| Number of days to look back (alternative to from/to, which win when both are given). A value that is not a plain positive number returns 422 ERR_INVALID_PARAM, even beside from/to. | [optional] |
| **from** | **\DateTime**|  | [optional] |
| **to** | **\DateTime**| End of the window. A date-only value such as 2026-09-01 covers that whole day. Pass a full timestamp to end the window earlier. | [optional] |
| **dimension** | **string**| Shared URL segmentation dimension slug (defaults to the project&#39;s primary shared dimension). | [optional] |
| **bot** | **string**| Filter by bot slug (e.g. googlebot, oai_searchbot, gptbot, claudebot, perplexitybot). | [optional] |
| **company** | **string**| Filter by bot company (e.g. openai, anthropic, google, perplexity). | [optional] |
| **host** | **string**| Filter by exact host. | [optional] |
| **path** | **string**| Filter by URL path (substring match by default; exact match when path_match&#x3D;exact). | [optional] |
| **path_match** | **string**| How to match the path filter. | [optional] [default to &#39;contains&#39;] |
| **status** | **string**| Filter to URLs with hits in a specific HTTP status class. | [optional] |
| **verified_only** | **bool**| Restrict to requests verified as authentic crawlers. | [optional] [default to false] |
| **active_pages_only** | **bool**| Restrict to Active Pages (crawled URLs that also received search or AI referral traffic). | [optional] [default to false] |
| **output** | **string**| Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. &#39;flat&#39; returns the same metadata plus &#39;columns&#39; and &#39;rows&#39;; &#39;csv&#39; returns those rows as text/csv. Errors are always returned as JSON. | [optional] |

### Return type

[**\LLMPulse\Model\AgentTrafficSegmentsResponse**](../Model/AgentTrafficSegmentsResponse.md)

### Authorization

[BearerAuth](../../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getAiTraffic()`

```php
getAiTraffic($project_id, $range, $from, $to, $source, $granularity): \LLMPulse\Model\AiTrafficResponse
```

AI referral traffic (Scale plan or above)

AI referral traffic for a project: human visits arriving from AI assistants (ChatGPT, Perplexity, Gemini, Claude, etc.), measured from the connected web analytics provider (Google Analytics 4, Adobe Analytics, PostHog, Plausible, Matomo or Piano). Sessions with a paid medium (such as cpc) are left out on Google Analytics 4 and Piano, the providers that report one. Returns per-source users, sessions and conversions with totals and a conversion rate. Requires a connected provider and the Scale plan; otherwise returns ERR_AI_TRAFFIC_NOT_CONNECTED or ERR_PLAN_REQUIRED. A range below 1, or a window whose from is later than its to, returns ERR_INVALID_PARAM.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: BearerAuth
$config = LLMPulse\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new LLMPulse\Api\AIAgentTrafficApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$project_id = 56; // int | Project ID
$range = 56; // int | Number of days to look back (alternative to from/to, which win when both are given). A value that is not a plain positive number returns 422 ERR_INVALID_PARAM, even beside from/to.
$from = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$to = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | End of the window. A date-only value such as 2026-09-01 covers that whole day. Pass a full timestamp to end the window earlier.
$source = 'source_example'; // string | Filter by a single AI source slug (e.g. chatgpt, perplexity, gemini, claude)
$granularity = 'granularity_example'; // string

try {
    $result = $apiInstance->getAiTraffic($project_id, $range, $from, $to, $source, $granularity);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AIAgentTrafficApi->getAiTraffic: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **project_id** | **int**| Project ID | |
| **range** | **int**| Number of days to look back (alternative to from/to, which win when both are given). A value that is not a plain positive number returns 422 ERR_INVALID_PARAM, even beside from/to. | [optional] |
| **from** | **\DateTime**|  | [optional] |
| **to** | **\DateTime**| End of the window. A date-only value such as 2026-09-01 covers that whole day. Pass a full timestamp to end the window earlier. | [optional] |
| **source** | **string**| Filter by a single AI source slug (e.g. chatgpt, perplexity, gemini, claude) | [optional] |
| **granularity** | **string**|  | [optional] |

### Return type

[**\LLMPulse\Model\AiTrafficResponse**](../Model/AiTrafficResponse.md)

### Authorization

[BearerAuth](../../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getWebAnalyticsSchema()`

```php
getWebAnalyticsSchema($project_id): \LLMPulse\Model\WebAnalyticsSchemaResponse
```

Web analytics query format (Growth+)

How to query the web analytics provider connected to the project, live: the provider, the property every query runs on, the native query format it accepts, the allowed top-level fields, the rules the bridge enforces (the connected property is always used, only reads run, row limits), a worked example and, where the provider offers it, its live field list. Cached for an hour. Supported providers: Google Analytics 4, Adobe Analytics or Customer Journey Analytics, Matomo, PostHog, Plausible and Piano, connected on the AI Traffic page. Requires the Growth plan or above; otherwise ERR_PLAN_REQUIRED. Without a connected provider returns ERR_WEB_ANALYTICS_NOT_CONNECTED (404); a provider that refuses the stored credentials returns ERR_WEB_ANALYTICS_ACCESS_REVOKED (403); an unavailable provider, an exhausted provider quota, more than 20 uncached queries a minute or too many running at once for the project returns ERR_WEB_ANALYTICS_UPSTREAM (503): wait for the number of seconds in Retry-After before retrying.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: BearerAuth
$config = LLMPulse\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new LLMPulse\Api\AIAgentTrafficApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$project_id = 56; // int | Project ID

try {
    $result = $apiInstance->getWebAnalyticsSchema($project_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AIAgentTrafficApi->getWebAnalyticsSchema: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **project_id** | **int**| Project ID | |

### Return type

[**\LLMPulse\Model\WebAnalyticsSchemaResponse**](../Model/WebAnalyticsSchemaResponse.md)

### Authorization

[BearerAuth](../../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listAgentBots()`

```php
listAgentBots($project_id, $output): \LLMPulse\Model\AgentBotsResponse
```

AI bot catalog (Scale plan or above)

Static catalog of AI bots and search crawlers that Agent Analytics identifies. Useful for rendering filter UIs that mirror our internal classification (slug, display name, company, category, Cloudflare verified-bot mapping, description). Requires the Scale plan or above; lower tiers receive ERR_PLAN_REQUIRED. The equivalent MCP tool list_agent_bots is available on the Scale plan or above.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: BearerAuth
$config = LLMPulse\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new LLMPulse\Api\AIAgentTrafficApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$project_id = 56; // int | Accepted for compatibility and ignored. The catalog is the same for every project, so any value returns the same list and the project is not checked.
$output = 'output_example'; // string | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. 'flat' returns the same metadata plus 'columns' and 'rows'; 'csv' returns those rows as text/csv. Errors are always returned as JSON.

try {
    $result = $apiInstance->listAgentBots($project_id, $output);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AIAgentTrafficApi->listAgentBots: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **project_id** | **int**| Accepted for compatibility and ignored. The catalog is the same for every project, so any value returns the same list and the project is not checked. | |
| **output** | **string**| Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. &#39;flat&#39; returns the same metadata plus &#39;columns&#39; and &#39;rows&#39;; &#39;csv&#39; returns those rows as text/csv. Errors are always returned as JSON. | [optional] |

### Return type

[**\LLMPulse\Model\AgentBotsResponse**](../Model/AgentBotsResponse.md)

### Authorization

[BearerAuth](../../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listAgentTrafficUrls()`

```php
listAgentTrafficUrls($project_id, $range, $from, $to, $view, $bot, $company, $host, $path, $path_match, $status, $dimension, $segment, $verified_only, $active_pages_only, $sort, $sort_dir, $page, $per_page, $output): \LLMPulse\Model\AgentTrafficUrlsResponse
```

Per-URL AI bot & crawler traffic (Scale plan or above)

Paginated per-URL AI bot and search crawler traffic hitting the project's origin server. Returns requests, HTTP status breakdown (2xx/3xx/4xx/5xx and errors), bytes, average TTFB, verified request count, active-page flag, per-bot counts, and matched URL segment. Filter by bot, company, host, path, HTTP status class, URL segmentation dimension/segment, verified crawlers, or active pages; view aggregated (per host+path) or by_day (per day+host+path). Supports output=flat and output=csv. Requires the Scale plan or above (Scale: Googlebot and OAI-SearchBot over the last 14 days; Scale+ through Partner++: 30 days plus ChatGPT-User, PerplexityBot and Claude-SearchBot; Enterprise: all 47 bots over up to 180 days). Projects with no connected or imported agent traffic source receive ERR_AGENT_TRAFFIC_NOT_CONNECTED (404).

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: BearerAuth
$config = LLMPulse\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new LLMPulse\Api\AIAgentTrafficApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$project_id = 56; // int | Project ID
$range = 56; // int | Number of days to look back (alternative to from/to, which win when both are given). A value that is not a plain positive number returns 422 ERR_INVALID_PARAM, even beside from/to.
$from = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$to = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | End of the window. A date-only value such as 2026-09-01 covers that whole day. Pass a full timestamp to end the window earlier.
$view = 'aggregated'; // string | Grouping granularity for rows (aggregated per host+path, or by_day per day+host+path).
$bot = 'bot_example'; // string | Filter by bot slug (e.g. googlebot, oai_searchbot, gptbot, claudebot, perplexitybot).
$company = 'company_example'; // string | Filter by bot company (e.g. openai, anthropic, google, perplexity).
$host = 'host_example'; // string | Filter by exact host (e.g. www.example.com).
$path = 'path_example'; // string | Filter by URL path (substring match by default; exact match when path_match=exact).
$path_match = 'contains'; // string | How to match the path filter.
$status = 'status_example'; // string | Filter to URLs with hits in a specific HTTP status class.
$dimension = 'dimension_example'; // string | Shared URL segmentation dimension slug (defaults to the project's primary shared dimension; pass none to disable).
$segment = 'segment_example'; // string | Filter to a single segment slug within the active dimension (including __other__).
$verified_only = false; // bool | Restrict to requests verified as authentic crawlers.
$active_pages_only = false; // bool | Restrict to Active Pages (crawled URLs that also received search or AI referral traffic).
$sort = 'sort_example'; // string | Sort field (default requests for aggregated, day for by_day; day is valid only when view=by_day).
$sort_dir = 'desc'; // string | Sort direction.
$page = 1; // int
$per_page = 20; // int
$output = 'output_example'; // string | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. 'flat' returns the same metadata plus 'columns' and 'rows'; 'csv' returns those rows as text/csv. Errors are always returned as JSON.

try {
    $result = $apiInstance->listAgentTrafficUrls($project_id, $range, $from, $to, $view, $bot, $company, $host, $path, $path_match, $status, $dimension, $segment, $verified_only, $active_pages_only, $sort, $sort_dir, $page, $per_page, $output);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AIAgentTrafficApi->listAgentTrafficUrls: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **project_id** | **int**| Project ID | |
| **range** | **int**| Number of days to look back (alternative to from/to, which win when both are given). A value that is not a plain positive number returns 422 ERR_INVALID_PARAM, even beside from/to. | [optional] |
| **from** | **\DateTime**|  | [optional] |
| **to** | **\DateTime**| End of the window. A date-only value such as 2026-09-01 covers that whole day. Pass a full timestamp to end the window earlier. | [optional] |
| **view** | **string**| Grouping granularity for rows (aggregated per host+path, or by_day per day+host+path). | [optional] [default to &#39;aggregated&#39;] |
| **bot** | **string**| Filter by bot slug (e.g. googlebot, oai_searchbot, gptbot, claudebot, perplexitybot). | [optional] |
| **company** | **string**| Filter by bot company (e.g. openai, anthropic, google, perplexity). | [optional] |
| **host** | **string**| Filter by exact host (e.g. www.example.com). | [optional] |
| **path** | **string**| Filter by URL path (substring match by default; exact match when path_match&#x3D;exact). | [optional] |
| **path_match** | **string**| How to match the path filter. | [optional] [default to &#39;contains&#39;] |
| **status** | **string**| Filter to URLs with hits in a specific HTTP status class. | [optional] |
| **dimension** | **string**| Shared URL segmentation dimension slug (defaults to the project&#39;s primary shared dimension; pass none to disable). | [optional] |
| **segment** | **string**| Filter to a single segment slug within the active dimension (including __other__). | [optional] |
| **verified_only** | **bool**| Restrict to requests verified as authentic crawlers. | [optional] [default to false] |
| **active_pages_only** | **bool**| Restrict to Active Pages (crawled URLs that also received search or AI referral traffic). | [optional] [default to false] |
| **sort** | **string**| Sort field (default requests for aggregated, day for by_day; day is valid only when view&#x3D;by_day). | [optional] |
| **sort_dir** | **string**| Sort direction. | [optional] [default to &#39;desc&#39;] |
| **page** | **int**|  | [optional] [default to 1] |
| **per_page** | **int**|  | [optional] [default to 20] |
| **output** | **string**| Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. &#39;flat&#39; returns the same metadata plus &#39;columns&#39; and &#39;rows&#39;; &#39;csv&#39; returns those rows as text/csv. Errors are always returned as JSON. | [optional] |

### Return type

[**\LLMPulse\Model\AgentTrafficUrlsResponse**](../Model/AgentTrafficUrlsResponse.md)

### Authorization

[BearerAuth](../../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listUrlSegmentations()`

```php
listUrlSegmentations($project_id, $output): \LLMPulse\Model\UrlSegmentationsListResponse
```

List Shared URL Segmentations (Scale plan or above)

Lists the Shared URL Segmentation dimensions configured for a project, with their structured rules, Segment Language DSL source, version, rule counts, and account dimension/rule limits. Supports output=flat and output=csv. Requires the Scale plan or above; team members need Project Settings read permission.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: BearerAuth
$config = LLMPulse\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new LLMPulse\Api\AIAgentTrafficApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$project_id = 56; // int | Project ID
$output = 'output_example'; // string | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. 'flat' returns the same metadata plus 'columns' and 'rows'; 'csv' returns those rows as text/csv. Errors are always returned as JSON.

try {
    $result = $apiInstance->listUrlSegmentations($project_id, $output);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AIAgentTrafficApi->listUrlSegmentations: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **project_id** | **int**| Project ID | |
| **output** | **string**| Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. &#39;flat&#39; returns the same metadata plus &#39;columns&#39; and &#39;rows&#39;; &#39;csv&#39; returns those rows as text/csv. Errors are always returned as JSON. | [optional] |

### Return type

[**\LLMPulse\Model\UrlSegmentationsListResponse**](../Model/UrlSegmentationsListResponse.md)

### Authorization

[BearerAuth](../../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `previewUrlSegmentation()`

```php
previewUrlSegmentation($url_segmentation_preview_request): \LLMPulse\Model\UrlSegmentationPreviewResponse
```

Preview Shared URL Segmentation rules (Scale plan or above)

Evaluates candidate Shared URL Segmentation rules or Segment Language DSL (dsl_source) against real project URLs (up to 50,000 log URLs or owned cited URLs) without saving. Returns per-segment URL and request coverage, sample matched URLs, and top unmatched URLs. Pass suggest_unmatched=true to receive validated additive AI rule suggestions (new_rule or extend_rule) covering unmatched URLs while keeping existing rules intact (requires an active spendable account, Project Settings update permission for team members, and is unavailable on client portals). Suggestions use the monthly LLM Pulse Agent allowance of the account, and return ERR_QUOTA_EXCEEDED once it is used up. Read-only POST: works with read-only API keys. Requires the Scale plan or above and Project Settings read permission for team members.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: BearerAuth
$config = LLMPulse\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new LLMPulse\Api\AIAgentTrafficApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$url_segmentation_preview_request = new \LLMPulse\Model\UrlSegmentationPreviewRequest(); // \LLMPulse\Model\UrlSegmentationPreviewRequest

try {
    $result = $apiInstance->previewUrlSegmentation($url_segmentation_preview_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AIAgentTrafficApi->previewUrlSegmentation: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **url_segmentation_preview_request** | [**\LLMPulse\Model\UrlSegmentationPreviewRequest**](../Model/UrlSegmentationPreviewRequest.md)|  | |

### Return type

[**\LLMPulse\Model\UrlSegmentationPreviewResponse**](../Model/UrlSegmentationPreviewResponse.md)

### Authorization

[BearerAuth](../../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `queryWebAnalytics()`

```php
queryWebAnalytics($query_web_analytics_request): \LLMPulse\Model\WebAnalyticsQueryResponse
```

Live web analytics query (Growth+)

Runs a read-only query, written in the connected provider's native format, against the project's property and returns columns and rows: a GA4 Data API runReport body, an Adobe Analytics or Customer Journey Analytics report request, Matomo Reporting API parameters (get methods only), PostHog HogQL, a Plausible Stats API v2 query or a Piano getData body. The connected property, site, report suite or project is always used and any property field in the query is ignored. Rows default to 100 and are capped at 5,000. Identical queries are answered from a 10-minute cache (cached: true). A query the provider rejects returns ERR_WEB_ANALYTICS_INVALID_QUERY (422) with the provider's own validation message. Each uncached query spends the customer's provider API quota. A read: no writable key is needed. Supported providers: Google Analytics 4, Adobe Analytics or Customer Journey Analytics, Matomo, PostHog, Plausible and Piano, connected on the AI Traffic page. Requires the Growth plan or above; otherwise ERR_PLAN_REQUIRED. Without a connected provider returns ERR_WEB_ANALYTICS_NOT_CONNECTED (404); a provider that refuses the stored credentials returns ERR_WEB_ANALYTICS_ACCESS_REVOKED (403); an unavailable provider, an exhausted provider quota, more than 20 uncached queries a minute or too many running at once for the project returns ERR_WEB_ANALYTICS_UPSTREAM (503): wait for the number of seconds in Retry-After before retrying.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: BearerAuth
$config = LLMPulse\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new LLMPulse\Api\AIAgentTrafficApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$query_web_analytics_request = {"project_id":123,"query":{"dateRanges":[{"startDate":"28daysAgo","endDate":"yesterday"}],"dimensions":[{"name":"sessionDefaultChannelGroup"}],"metrics":[{"name":"sessions"},{"name":"keyEvents"}],"limit":20}}; // \LLMPulse\Model\QueryWebAnalyticsRequest

try {
    $result = $apiInstance->queryWebAnalytics($query_web_analytics_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AIAgentTrafficApi->queryWebAnalytics: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **query_web_analytics_request** | [**\LLMPulse\Model\QueryWebAnalyticsRequest**](../Model/QueryWebAnalyticsRequest.md)|  | |

### Return type

[**\LLMPulse\Model\WebAnalyticsQueryResponse**](../Model/WebAnalyticsQueryResponse.md)

### Authorization

[BearerAuth](../../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `updateUrlSegmentation()`

```php
updateUrlSegmentation($id, $url_segmentation_update_request): \LLMPulse\Model\UrlSegmentationMutationResponse
```

Update a Shared URL Segmentation (Scale plan or above)

Updates a Shared URL Segmentation dimension's name, strip_www, other_label, and/or rules (or dsl_source). Changing the rules automatically increments the dimension version. Requires a read_write API key, the Scale plan or above, and Project Settings update permission for team members.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: BearerAuth
$config = LLMPulse\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new LLMPulse\Api\AIAgentTrafficApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 56; // int | Dimension ID
$url_segmentation_update_request = new \LLMPulse\Model\UrlSegmentationUpdateRequest(); // \LLMPulse\Model\UrlSegmentationUpdateRequest

try {
    $result = $apiInstance->updateUrlSegmentation($id, $url_segmentation_update_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AIAgentTrafficApi->updateUrlSegmentation: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **id** | **int**| Dimension ID | |
| **url_segmentation_update_request** | [**\LLMPulse\Model\UrlSegmentationUpdateRequest**](../Model/UrlSegmentationUpdateRequest.md)|  | |

### Return type

[**\LLMPulse\Model\UrlSegmentationMutationResponse**](../Model/UrlSegmentationMutationResponse.md)

### Authorization

[BearerAuth](../../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
