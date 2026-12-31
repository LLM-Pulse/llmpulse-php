# CreateOnDemandBatchRequestBrand

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **string** |  | [optional]
**domains** | **string[]** | Domains whose citations count as the brand&#39;s. Each covers its whole registrable domain, subdomains included (&#x60;blog.acme.com&#x60; counts citations of &#x60;acme.com&#x60; and &#x60;shop.acme.com&#x60; too), as a tracked project does by default. Only the first 10 are used; any others are dropped without an error. | [optional]
**aliases** | **string[]** | Other names of the brand. Only the first 10 are used; any others are dropped without an error. | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
