# LLMPulse\OnDemandAPIApi



All URIs are relative to https://api.llmpulse.ai/api/v1, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**createOnDemandBatch()**](OnDemandAPIApi.md#createOnDemandBatch) | **POST** /on_demand/batches | Create an On-Demand batch |
| [**getOnDemandBatch()**](OnDemandAPIApi.md#getOnDemandBatch) | **GET** /on_demand/batches/{id} | Get an On-Demand batch |
| [**getOnDemandBatchResults()**](OnDemandAPIApi.md#getOnDemandBatchResults) | **GET** /on_demand/batches/{id}/results | Get On-Demand batch results |
| [**getOnDemandCredits()**](OnDemandAPIApi.md#getOnDemandCredits) | **GET** /on_demand/credits | Get On-Demand credit balance and model catalog |
| [**listOnDemandBatches()**](OnDemandAPIApi.md#listOnDemandBatches) | **GET** /on_demand/batches | List On-Demand batches |


## `createOnDemandBatch()`

```php
createOnDemandBatch($create_on_demand_batch_request, $idempotency_key): \LLMPulse\Model\OnDemandBatchCreated
```

Create an On-Demand batch

Submits a batch of 1 to 1,000 prompt executions (`prompts × models × runs`) across any supported AI models without creating tracked project prompts. Atomically reserves monthly On-Demand credits, dispatches items asynchronously, refunds failed or unanswered items automatically, and notifies an optional `webhook_url` and any project `on_demand_batch.completed` webhook subscriptions upon completion. The `webhook_url` callback is a POST with the `{event, occurred_at, project_id, batch_id, data}` body and the `X-LLMPulse-Event`, `X-LLMPulse-Delivery` and `X-LLMPulse-Signature` headers; verify the signature with the `webhook_secret` returned by this call. A callback that does not answer 2xx is tried again, up to 5 attempts in total over about 7 minutes. Supply an `Idempotency-Key` header (or `idempotency_key` body field) to safely deduplicate retries; a replay returns `200 OK` with `replayed=true`. Requires a `read_write` account-wide API key, the Scale plan or above with the On-Demand API switched on for the account by our team, and On-Demand credits. Besides a read-only key, a 403 answers an account without the On-Demand API (`ERR_PLAN_REQUIRED`), a project-scoped key (`ERR_KEY_PROJECT_SCOPED`), a team member without the On-Demand API permission (`ERR_INSUFFICIENT_PERMISSION`) and a white-label portal host (`ERR_INTEGRATION_UNAVAILABLE`). Past 60 write requests a minute per key, the call answers 429 (`ERR_RATE_LIMITED`) with `Retry-After`.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: BearerAuth
$config = LLMPulse\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new LLMPulse\Api\OnDemandAPIApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$create_on_demand_batch_request = new \LLMPulse\Model\CreateOnDemandBatchRequest(); // \LLMPulse\Model\CreateOnDemandBatchRequest
$idempotency_key = 'idempotency_key_example'; // string | Optional idempotency key (1-128 chars) to deduplicate retried submissions safely.

try {
    $result = $apiInstance->createOnDemandBatch($create_on_demand_batch_request, $idempotency_key);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling OnDemandAPIApi->createOnDemandBatch: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **create_on_demand_batch_request** | [**\LLMPulse\Model\CreateOnDemandBatchRequest**](../Model/CreateOnDemandBatchRequest.md)|  | |
| **idempotency_key** | **string**| Optional idempotency key (1-128 chars) to deduplicate retried submissions safely. | [optional] |

### Return type

[**\LLMPulse\Model\OnDemandBatchCreated**](../Model/OnDemandBatchCreated.md)

### Authorization

[BearerAuth](../../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getOnDemandBatch()`

```php
getOnDemandBatch($id): \LLMPulse\Model\GetOnDemandBatch200Response
```

Get an On-Demand batch

Returns the current status, item progress counts, credit accounting (reserved, charged, refunded), metadata, and timestamps of one On-Demand batch. Requires the Scale plan or above with the On-Demand API switched on for the account by our team, and an account-wide API key; an account with past batches keeps read access. Not available on white-label portals.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: BearerAuth
$config = LLMPulse\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new LLMPulse\Api\OnDemandAPIApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 56; // int

try {
    $result = $apiInstance->getOnDemandBatch($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling OnDemandAPIApi->getOnDemandBatch: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **id** | **int**|  | |

### Return type

[**\LLMPulse\Model\GetOnDemandBatch200Response**](../Model/GetOnDemandBatch200Response.md)

### Authorization

[BearerAuth](../../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getOnDemandBatchResults()`

```php
getOnDemandBatchResults($id, $model, $status, $page, $per_page, $output): \LLMPulse\Model\GetOnDemandBatchResults200Response
```

Get On-Demand batch results

Returns paginated item-level results for one On-Demand batch, including raw AI answers, cited URLs, query fan-outs, shopping products, local businesses, ads, optional brand/competitor mention analysis, and per-item credit settlement state. Supports `output=flat` and `output=csv`. Requires the Scale plan or above with the On-Demand API switched on for the account by our team, and an account-wide API key; an account with past batches keeps read access. Not available on white-label portals.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: BearerAuth
$config = LLMPulse\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new LLMPulse\Api\OnDemandAPIApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 56; // int
$model = 'model_example'; // string | Filter results to one AI model.
$status = 'status_example'; // string | Filter results by item execution status.
$page = 56; // int
$per_page = 56; // int | Max 100 (default 50).
$output = 'output_example'; // string | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. 'flat' returns the same metadata plus 'columns' and 'rows'; 'csv' returns those rows as text/csv. Errors are always returned as JSON.

try {
    $result = $apiInstance->getOnDemandBatchResults($id, $model, $status, $page, $per_page, $output);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling OnDemandAPIApi->getOnDemandBatchResults: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **id** | **int**|  | |
| **model** | **string**| Filter results to one AI model. | [optional] |
| **status** | **string**| Filter results by item execution status. | [optional] |
| **page** | **int**|  | [optional] |
| **per_page** | **int**| Max 100 (default 50). | [optional] |
| **output** | **string**| Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. &#39;flat&#39; returns the same metadata plus &#39;columns&#39; and &#39;rows&#39;; &#39;csv&#39; returns those rows as text/csv. Errors are always returned as JSON. | [optional] |

### Return type

[**\LLMPulse\Model\GetOnDemandBatchResults200Response**](../Model/GetOnDemandBatchResults200Response.md)

### Authorization

[BearerAuth](../../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getOnDemandCredits()`

```php
getOnDemandCredits(): \LLMPulse\Model\GetOnDemandCredits200Response
```

Get On-Demand credit balance and model catalog

Returns the account's On-Demand API credit balance (enabled status, allowance, used, reserved, remaining, overage and soft-cap flag) together with the full catalog of supported AI models and their credit multipliers (1x core, 2x commerce, 4x premium). Credits come from two sources, and the totals add both. Credit-pack credits belong to the current billing period of the pack subscription (`pack_period_start` to `pack_period_end`, one month at a time for a yearly pack). A pack bought partway through a period gets the share of the period left. Credits agreed with sales (`monthly_allowance`) renew every calendar month (`month`, `resets_at`). New batches use pack credits first. Requires the Scale plan or above with the On-Demand API switched on for the account by our team, and an account-wide API key; an account with past batches keeps read access. Not available on white-label portals.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: BearerAuth
$config = LLMPulse\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new LLMPulse\Api\OnDemandAPIApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->getOnDemandCredits();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling OnDemandAPIApi->getOnDemandCredits: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

[**\LLMPulse\Model\GetOnDemandCredits200Response**](../Model/GetOnDemandCredits200Response.md)

### Authorization

[BearerAuth](../../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listOnDemandBatches()`

```php
listOnDemandBatches($status, $project_id, $page, $per_page, $output): \LLMPulse\Model\ListOnDemandBatches200Response
```

List On-Demand batches

Lists the account's On-Demand API batches newest first, with status, progress counts, reserved/charged/refunded credits, and timestamps. Supports `output=flat` and `output=csv`. Requires the Scale plan or above with the On-Demand API switched on for the account by our team, and an account-wide API key; an account with past batches keeps read access. Not available on white-label portals.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: BearerAuth
$config = LLMPulse\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new LLMPulse\Api\OnDemandAPIApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$status = 'status_example'; // string | Filter by batch status.
$project_id = 56; // int | Filter batches linked to this project ID.
$page = 56; // int
$per_page = 56; // int | Max 100 (default 20).
$output = 'output_example'; // string | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. 'flat' returns the same metadata plus 'columns' and 'rows'; 'csv' returns those rows as text/csv. Errors are always returned as JSON.

try {
    $result = $apiInstance->listOnDemandBatches($status, $project_id, $page, $per_page, $output);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling OnDemandAPIApi->listOnDemandBatches: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **status** | **string**| Filter by batch status. | [optional] |
| **project_id** | **int**| Filter batches linked to this project ID. | [optional] |
| **page** | **int**|  | [optional] |
| **per_page** | **int**| Max 100 (default 20). | [optional] |
| **output** | **string**| Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. &#39;flat&#39; returns the same metadata plus &#39;columns&#39; and &#39;rows&#39;; &#39;csv&#39; returns those rows as text/csv. Errors are always returned as JSON. | [optional] |

### Return type

[**\LLMPulse\Model\ListOnDemandBatches200Response**](../Model/ListOnDemandBatches200Response.md)

### Authorization

[BearerAuth](../../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
