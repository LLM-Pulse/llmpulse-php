# ProjectDetailsAllOfBingWebmaster

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**status** | **string** |  | [optional]
**site** | **string** | The connected site (e.g. https://example.com/), null when not connected | [optional]
**last_synced_at** | **\DateTime** | When that site last synced, null before its first sync | [optional]
**sites** | [**\LLMPulse\Model\ProjectDetailsAllOfBingWebmasterSites[]**](ProjectDetailsAllOfBingWebmasterSites.md) | Every connected site, primary first; the values the site parameter of /bing_webmaster and /search_console/bing_comparison takes. Empty when none is connected. | [optional]
**connect_url** | **string** | The in-app page where the site is connected or reconnected (Preferences &gt; Project Settings &gt; Connections) | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
