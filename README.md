# LLMPulse

REST API client for LLM Pulse AI visibility analytics.

For more information, please visit [https://llmpulse.ai](https://llmpulse.ai).

## Installation & Usage

### Requirements

PHP 8.1 and later.

### Composer

To install the bindings via [Composer](https://getcomposer.org/), add the following to `composer.json`:

```json
{
  "repositories": [
    {
      "type": "vcs",
      "url": "https://github.com/LLM-Pulse/llmpulse-php.git"
    }
  ],
  "require": {
    "LLM-Pulse/llmpulse-php": "*@dev"
  }
}
```

Then run `composer install`

### Manual Installation

Download the files and include `autoload.php`:

```php
<?php
require_once('/path/to/LLMPulse/vendor/autoload.php');
```

## Getting Started

Please follow the [installation procedure](#installation--usage) and then run the following:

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

## API Endpoints

All URIs are relative to *https://api.llmpulse.ai/api/v1*

Class | Method | HTTP request | Description
------------ | ------------- | ------------- | -------------
*AIAgentTrafficApi* | [**createAgentTrafficExport**](docs/Api/AIAgentTrafficApi.md#createagenttrafficexport) | **POST** /agent_traffic/exports | Create an Agent Analytics bulk export (Scale plan or above)
*AIAgentTrafficApi* | [**createUrlSegmentation**](docs/Api/AIAgentTrafficApi.md#createurlsegmentation) | **POST** /url_segmentations | Create a Shared URL Segmentation (Scale plan or above)
*AIAgentTrafficApi* | [**deleteUrlSegmentation**](docs/Api/AIAgentTrafficApi.md#deleteurlsegmentation) | **DELETE** /url_segmentations/{id} | Delete a Shared URL Segmentation (Scale plan or above)
*AIAgentTrafficApi* | [**getAgentTraffic**](docs/Api/AIAgentTrafficApi.md#getagenttraffic) | **GET** /metrics/agent_traffic | AI bot crawler traffic (Scale plan or above)
*AIAgentTrafficApi* | [**getAgentTrafficDiagnostics**](docs/Api/AIAgentTrafficApi.md#getagenttrafficdiagnostics) | **GET** /agent_traffic/diagnostics | Agent crawl diagnostics &amp; waste audit (Scale plan or above)
*AIAgentTrafficApi* | [**getAgentTrafficExport**](docs/Api/AIAgentTrafficApi.md#getagenttrafficexport) | **GET** /agent_traffic/exports/{export_id} | Get an Agent Analytics export status &amp; download URL (Scale plan or above)
*AIAgentTrafficApi* | [**getAgentTrafficReferrals**](docs/Api/AIAgentTrafficApi.md#getagenttrafficreferrals) | **GET** /agent_traffic/referrals | Crawl-to-Human-Referral Ratio by AI operator (Scale plan or above)
*AIAgentTrafficApi* | [**getAgentTrafficSegments**](docs/Api/AIAgentTrafficApi.md#getagenttrafficsegments) | **GET** /agent_traffic/segments | Segmented AI bot &amp; crawler traffic (Scale plan or above)
*AIAgentTrafficApi* | [**getAiTraffic**](docs/Api/AIAgentTrafficApi.md#getaitraffic) | **GET** /metrics/ai_traffic | AI referral traffic (Scale plan or above)
*AIAgentTrafficApi* | [**getWebAnalyticsSchema**](docs/Api/AIAgentTrafficApi.md#getwebanalyticsschema) | **GET** /web_analytics/schema | Web analytics query format (Growth+)
*AIAgentTrafficApi* | [**listAgentBots**](docs/Api/AIAgentTrafficApi.md#listagentbots) | **GET** /dimensions/agent_bots | AI bot catalog (Scale plan or above)
*AIAgentTrafficApi* | [**listAgentTrafficUrls**](docs/Api/AIAgentTrafficApi.md#listagenttrafficurls) | **GET** /agent_traffic/urls | Per-URL AI bot &amp; crawler traffic (Scale plan or above)
*AIAgentTrafficApi* | [**listUrlSegmentations**](docs/Api/AIAgentTrafficApi.md#listurlsegmentations) | **GET** /url_segmentations | List Shared URL Segmentations (Scale plan or above)
*AIAgentTrafficApi* | [**previewUrlSegmentation**](docs/Api/AIAgentTrafficApi.md#previewurlsegmentation) | **POST** /url_segmentations/preview | Preview Shared URL Segmentation rules (Scale plan or above)
*AIAgentTrafficApi* | [**queryWebAnalytics**](docs/Api/AIAgentTrafficApi.md#querywebanalytics) | **POST** /web_analytics/query | Live web analytics query (Growth+)
*AIAgentTrafficApi* | [**updateUrlSegmentation**](docs/Api/AIAgentTrafficApi.md#updateurlsegmentation) | **PATCH** /url_segmentations/{id} | Update a Shared URL Segmentation (Scale plan or above)
*AIModelInsightsApi* | [**getAiModelInsightsSummary**](docs/Api/AIModelInsightsApi.md#getaimodelinsightssummary) | **GET** /reports/ai_model_insights/summary | AI Model Insights summary
*AIModelInsightsApi* | [**getAiModelPositionDistribution**](docs/Api/AIModelInsightsApi.md#getaimodelpositiondistribution) | **GET** /reports/ai_model_insights/position_distribution | Position distribution comparison
*AIModelInsightsApi* | [**getAiOverviewResults**](docs/Api/AIModelInsightsApi.md#getaioverviewresults) | **GET** /reports/ai_model_insights/ai_overview_results | Google AI Overview result availability
*AIModelInsightsApi* | [**getCitationsPerAnswer**](docs/Api/AIModelInsightsApi.md#getcitationsperanswer) | **GET** /reports/ai_model_insights/citations_per_answer | Citations per answer
*AIModelInsightsApi* | [**getDeclinedAnswers**](docs/Api/AIModelInsightsApi.md#getdeclinedanswers) | **GET** /reports/ai_model_insights/declined_answers | Declined answers (decline rate)
*APIKeysApi* | [**createApiKey**](docs/Api/APIKeysApi.md#createapikey) | **POST** /api_keys | Create an API key limited to projects
*APIKeysApi* | [**listApiKeys**](docs/Api/APIKeysApi.md#listapikeys) | **GET** /api_keys | List API keys
*APIKeysApi* | [**revokeApiKey**](docs/Api/APIKeysApi.md#revokeapikey) | **DELETE** /api_keys/{id} | Revoke an API key
*AccountApi* | [**getAccount**](docs/Api/AccountApi.md#getaccount) | **GET** /account | Account plan, quota usage and rate limits
*AnnotationsApi* | [**createAnnotation**](docs/Api/AnnotationsApi.md#createannotation) | **POST** /annotations | Create a timeline annotation
*AnnotationsApi* | [**deleteAnnotation**](docs/Api/AnnotationsApi.md#deleteannotation) | **DELETE** /annotations/{id} | Delete a timeline annotation
*AnnotationsApi* | [**listAnnotations**](docs/Api/AnnotationsApi.md#listannotations) | **GET** /annotations | List timeline annotations
*AnnotationsApi* | [**updateAnnotation**](docs/Api/AnnotationsApi.md#updateannotation) | **PATCH** /annotations/{id} | Update a timeline annotation
*AnswersApi* | [**getAnswer**](docs/Api/AnswersApi.md#getanswer) | **GET** /answers/{id} | Get one AI response
*AnswersApi* | [**listAnswers**](docs/Api/AnswersApi.md#listanswers) | **GET** /answers | List AI responses
*BingWebmasterToolsApi* | [**getBingWebmasterPages**](docs/Api/BingWebmasterToolsApi.md#getbingwebmasterpages) | **GET** /bing_webmaster/pages | Top Bing Webmaster Tools pages (Growth+)
*BingWebmasterToolsApi* | [**getBingWebmasterQueries**](docs/Api/BingWebmasterToolsApi.md#getbingwebmasterqueries) | **GET** /bing_webmaster/queries | Top Bing Webmaster Tools queries (Growth+)
*BingWebmasterToolsApi* | [**getBingWebmasterSummary**](docs/Api/BingWebmasterToolsApi.md#getbingwebmastersummary) | **GET** /bing_webmaster/summary | Bing Webmaster Tools summary (Growth+)
*BingWebmasterToolsApi* | [**getBingWebmasterTimeseries**](docs/Api/BingWebmasterToolsApi.md#getbingwebmastertimeseries) | **GET** /bing_webmaster/timeseries | Bing Webmaster Tools time series (Growth+)
*CollectionsTagsApi* | [**assignPromptTags**](docs/Api/CollectionsTagsApi.md#assignprompttags) | **POST** /prompts/assign_tags | Bulk-attach tags to prompts
*CollectionsTagsApi* | [**createCollection**](docs/Api/CollectionsTagsApi.md#createcollection) | **POST** /collections | Create a tag
*CollectionsTagsApi* | [**deleteCollection**](docs/Api/CollectionsTagsApi.md#deletecollection) | **DELETE** /collections/{id} | Delete a tag
*CollectionsTagsApi* | [**listCollections**](docs/Api/CollectionsTagsApi.md#listcollections) | **GET** /dimensions/collections | List tags/collections
*CollectionsTagsApi* | [**listTags**](docs/Api/CollectionsTagsApi.md#listtags) | **GET** /dimensions/tags | List tags (alias for /collections)
*CollectionsTagsApi* | [**removePromptTags**](docs/Api/CollectionsTagsApi.md#removeprompttags) | **POST** /prompts/remove_tags | Bulk-detach tags from prompts
*CollectionsTagsApi* | [**updateCollection**](docs/Api/CollectionsTagsApi.md#updatecollection) | **PATCH** /collections/{id} | Update a tag
*CompetitorsApi* | [**createCompetitor**](docs/Api/CompetitorsApi.md#createcompetitor) | **POST** /competitors | Add a competitor
*CompetitorsApi* | [**deleteCompetitor**](docs/Api/CompetitorsApi.md#deletecompetitor) | **DELETE** /competitors/{id} | Delete a competitor
*CompetitorsApi* | [**getCompetitorDetails**](docs/Api/CompetitorsApi.md#getcompetitordetails) | **GET** /dimensions/competitors/{id} | Competitor details
*CompetitorsApi* | [**listCompetitorContent**](docs/Api/CompetitorsApi.md#listcompetitorcontent) | **GET** /competitors/content | List newly published competitor pages
*CompetitorsApi* | [**listCompetitorSuggestions**](docs/Api/CompetitorsApi.md#listcompetitorsuggestions) | **GET** /competitors/suggestions | List competitor suggestions
*CompetitorsApi* | [**listCompetitors**](docs/Api/CompetitorsApi.md#listcompetitors) | **GET** /dimensions/competitors | List competitors
*CompetitorsApi* | [**updateCompetitor**](docs/Api/CompetitorsApi.md#updatecompetitor) | **PATCH** /competitors/{id} | Update a competitor
*CustomReportsApi* | [**getCustomReport**](docs/Api/CustomReportsApi.md#getcustomreport) | **GET** /custom_reports/{id} | Get a custom report with its widget data
*CustomReportsApi* | [**listCustomReports**](docs/Api/CustomReportsApi.md#listcustomreports) | **GET** /custom_reports | List custom reports
*CustomReportsApi* | [**sendCustomReport**](docs/Api/CustomReportsApi.md#sendcustomreport) | **POST** /custom_reports/{id}/send | Send a custom report now
*FactCheckApi* | [**getFactCheckFinding**](docs/Api/FactCheckApi.md#getfactcheckfinding) | **GET** /fact_check/findings/{id} | Get a Fact Check finding (Scale plan or above)
*FactCheckApi* | [**getFactCheckSummary**](docs/Api/FactCheckApi.md#getfactchecksummary) | **GET** /fact_check/summary | Fact Check summary (Scale plan or above)
*FactCheckApi* | [**launchFactCheck**](docs/Api/FactCheckApi.md#launchfactcheck) | **POST** /fact_check/runs | Launch a Fact Check run (Scale plan or above)
*FactCheckApi* | [**listFactCheckFacts**](docs/Api/FactCheckApi.md#listfactcheckfacts) | **GET** /fact_check/facts | List Fact Check facts (Scale plan or above)
*FactCheckApi* | [**listFactCheckFindings**](docs/Api/FactCheckApi.md#listfactcheckfindings) | **GET** /fact_check/findings | List Fact Check findings (Scale plan or above)
*FactCheckApi* | [**listFactCheckRuns**](docs/Api/FactCheckApi.md#listfactcheckruns) | **GET** /fact_check/runs | List Fact Check runs (Scale plan or above)
*FactCheckApi* | [**listFactCheckSheets**](docs/Api/FactCheckApi.md#listfactchecksheets) | **GET** /fact_check/sheets | List Fact Check fact sheets (Scale plan or above)
*GEOAuditsApi* | [**checkUrlReadiness**](docs/Api/GEOAuditsApi.md#checkurlreadiness) | **POST** /agent_readiness/check_url | Check a URL for Agent Readiness
*GEOAuditsApi* | [**compareGeoAuditRuns**](docs/Api/GEOAuditsApi.md#comparegeoauditruns) | **GET** /geo_audits/{id}/comparison | Compare two GEO audit runs
*GEOAuditsApi* | [**createGeoAudits**](docs/Api/GEOAuditsApi.md#creategeoaudits) | **POST** /geo_audits | Create GEO audits
*GEOAuditsApi* | [**deleteGeoAudit**](docs/Api/GEOAuditsApi.md#deletegeoaudit) | **DELETE** /geo_audits/{id} | Delete (archive) a GEO audit
*GEOAuditsApi* | [**getAgentReadiness**](docs/Api/GEOAuditsApi.md#getagentreadiness) | **GET** /agent_readiness | Get Agent Readiness snapshot
*GEOAuditsApi* | [**getAgentSimulation**](docs/Api/GEOAuditsApi.md#getagentsimulation) | **GET** /agent_simulations/{id} | Get an Agent Simulation run and trace
*GEOAuditsApi* | [**getGeoAudit**](docs/Api/GEOAuditsApi.md#getgeoaudit) | **GET** /geo_audits/{id} | Get a GEO audit
*GEOAuditsApi* | [**getGeoAuditRun**](docs/Api/GEOAuditsApi.md#getgeoauditrun) | **GET** /geo_audits/{geo_audit_id}/runs/{sequence} | Get a GEO audit run
*GEOAuditsApi* | [**listAgentReadinessPages**](docs/Api/GEOAuditsApi.md#listagentreadinesspages) | **GET** /agent_readiness/pages | List Agent Readiness page checks
*GEOAuditsApi* | [**listAgentSimulations**](docs/Api/GEOAuditsApi.md#listagentsimulations) | **GET** /agent_simulations | List Agent Simulation runs
*GEOAuditsApi* | [**listGeoAlerts**](docs/Api/GEOAuditsApi.md#listgeoalerts) | **GET** /geo_alerts | List GEO audit alerts
*GEOAuditsApi* | [**listGeoAuditFindings**](docs/Api/GEOAuditsApi.md#listgeoauditfindings) | **GET** /geo_audits/{geo_audit_id}/runs/{sequence}/findings | List the findings of a GEO audit run
*GEOAuditsApi* | [**listGeoAuditIssues**](docs/Api/GEOAuditsApi.md#listgeoauditissues) | **GET** /geo_audits/{geo_audit_id}/issues | List the issues of a GEO audit
*GEOAuditsApi* | [**listGeoAuditRuns**](docs/Api/GEOAuditsApi.md#listgeoauditruns) | **GET** /geo_audits/{geo_audit_id}/runs | List the runs of a GEO audit
*GEOAuditsApi* | [**listGeoAudits**](docs/Api/GEOAuditsApi.md#listgeoaudits) | **GET** /geo_audits | List GEO audits
*GEOAuditsApi* | [**runAgentReadiness**](docs/Api/GEOAuditsApi.md#runagentreadiness) | **POST** /agent_readiness/scan | Run Agent Readiness scan
*GEOAuditsApi* | [**runAgentSimulation**](docs/Api/GEOAuditsApi.md#runagentsimulation) | **POST** /agent_simulations | Launch an Agent Simulation run
*GEOAuditsApi* | [**runGeoAudit**](docs/Api/GEOAuditsApi.md#rungeoaudit) | **POST** /geo_audits/{geo_audit_id}/runs | Run a GEO audit now
*GEOAuditsApi* | [**updateGeoAudit**](docs/Api/GEOAuditsApi.md#updategeoaudit) | **PATCH** /geo_audits/{id} | Update a GEO audit
*GEOAuditsApi* | [**updateGeoAuditIssue**](docs/Api/GEOAuditsApi.md#updategeoauditissue) | **PATCH** /geo_audits/{geo_audit_id}/issues/{id} | Accept or reopen a GEO audit issue
*GEOWriterApi* | [**createIntelligenceTask**](docs/Api/GEOWriterApi.md#createintelligencetask) | **POST** /intelligence_tasks | Create a GEO Writer task
*GEOWriterApi* | [**deleteIntelligenceTask**](docs/Api/GEOWriterApi.md#deleteintelligencetask) | **DELETE** /intelligence_tasks/{id} | Delete a GEO Writer task
*GEOWriterApi* | [**getCmsContent**](docs/Api/GEOWriterApi.md#getcmscontent) | **GET** /cms/content/{id} | Get one post or page of the connected WordPress site
*GEOWriterApi* | [**getIntelligenceTask**](docs/Api/GEOWriterApi.md#getintelligencetask) | **GET** /intelligence_tasks/{id} | Get a GEO Writer task
*GEOWriterApi* | [**getIntelligenceTaskDocument**](docs/Api/GEOWriterApi.md#getintelligencetaskdocument) | **GET** /intelligence_tasks/{id}/document | Get the document of a GEO Writer task to edit it
*GEOWriterApi* | [**listCmsContent**](docs/Api/GEOWriterApi.md#listcmscontent) | **GET** /cms/content | List the posts or pages of the connected WordPress site
*GEOWriterApi* | [**listIntelligenceTasks**](docs/Api/GEOWriterApi.md#listintelligencetasks) | **GET** /intelligence_tasks | List GEO Writer tasks
*GEOWriterApi* | [**regenerateIntelligenceTask**](docs/Api/GEOWriterApi.md#regenerateintelligencetask) | **POST** /intelligence_tasks/{id}/regenerate | Regenerate a GEO Writer task
*GEOWriterApi* | [**revertIntelligenceTaskContent**](docs/Api/GEOWriterApi.md#revertintelligencetaskcontent) | **POST** /intelligence_tasks/{id}/revert | Revert GEO Writer task content
*GEOWriterApi* | [**sendIntelligenceTaskToCms**](docs/Api/GEOWriterApi.md#sendintelligencetasktocms) | **POST** /intelligence_tasks/{id}/send_to_cms | Send a GEO Writer task to WordPress as a draft
*GEOWriterApi* | [**updateIntelligenceTaskContent**](docs/Api/GEOWriterApi.md#updateintelligencetaskcontent) | **PATCH** /intelligence_tasks/{id} | Edit, rename, publish or archive a GEO Writer task
*GEOWriterApi* | [**updateIntelligenceTaskDocument**](docs/Api/GEOWriterApi.md#updateintelligencetaskdocument) | **PATCH** /intelligence_tasks/{id}/document | Edit the document of a GEO Writer task
*HealthApi* | [**ping**](docs/Api/HealthApi.md#ping) | **GET** /ping | Health check
*LocationsApi* | [**createLocation**](docs/Api/LocationsApi.md#createlocation) | **POST** /locations | Create a location
*LocationsApi* | [**deleteLocation**](docs/Api/LocationsApi.md#deletelocation) | **DELETE** /locations/{id} | Delete a location
*LocationsApi* | [**findLocation**](docs/Api/LocationsApi.md#findlocation) | **GET** /locations/lookup | Look up candidate locations
*LocationsApi* | [**listLocations**](docs/Api/LocationsApi.md#listlocations) | **GET** /dimensions/locations | List locations
*LocationsApi* | [**updateLocation**](docs/Api/LocationsApi.md#updatelocation) | **PATCH** /locations/{id} | Rename a location
*MentionsCitationsApi* | [**listAllCitations**](docs/Api/MentionsCitationsApi.md#listallcitations) | **GET** /dimensions/all_citations | List all citations (brand + competitor)
*MentionsCitationsApi* | [**listAllMentions**](docs/Api/MentionsCitationsApi.md#listallmentions) | **GET** /dimensions/all_mentions | List all mentions (brand + competitor)
*MentionsCitationsApi* | [**listCitations**](docs/Api/MentionsCitationsApi.md#listcitations) | **GET** /dimensions/citations | List brand citations
*MentionsCitationsApi* | [**listCompetitorCitations**](docs/Api/MentionsCitationsApi.md#listcompetitorcitations) | **GET** /dimensions/competitor_citations | List competitor citations
*MentionsCitationsApi* | [**listCompetitorMentions**](docs/Api/MentionsCitationsApi.md#listcompetitormentions) | **GET** /dimensions/competitor_mentions | List competitor mentions
*MentionsCitationsApi* | [**listMentions**](docs/Api/MentionsCitationsApi.md#listmentions) | **GET** /dimensions/mentions | List brand mentions
*MetricsApi* | [**getLocationMetrics**](docs/Api/MetricsApi.md#getlocationmetrics) | **GET** /metrics/locations | Per-location visibility metrics
*MetricsApi* | [**getPromptSummary**](docs/Api/MetricsApi.md#getpromptsummary) | **GET** /metrics/prompt_summary | Per-prompt metrics summary
*MetricsApi* | [**getShareOfVoice**](docs/Api/MetricsApi.md#getshareofvoice) | **GET** /metrics/sov | Share of Voice
*MetricsApi* | [**getSummary**](docs/Api/MetricsApi.md#getsummary) | **GET** /metrics/summary | Aggregated metrics summary
*MetricsApi* | [**getTimeseries**](docs/Api/MetricsApi.md#gettimeseries) | **GET** /metrics/timeseries | Time-series metrics
*MetricsApi* | [**getTopSources**](docs/Api/MetricsApi.md#gettopsources) | **GET** /metrics/top_sources | Top cited sources
*OnDemandAPIApi* | [**createOnDemandBatch**](docs/Api/OnDemandAPIApi.md#createondemandbatch) | **POST** /on_demand/batches | Create an On-Demand batch
*OnDemandAPIApi* | [**getOnDemandBatch**](docs/Api/OnDemandAPIApi.md#getondemandbatch) | **GET** /on_demand/batches/{id} | Get an On-Demand batch
*OnDemandAPIApi* | [**getOnDemandBatchResults**](docs/Api/OnDemandAPIApi.md#getondemandbatchresults) | **GET** /on_demand/batches/{id}/results | Get On-Demand batch results
*OnDemandAPIApi* | [**getOnDemandCredits**](docs/Api/OnDemandAPIApi.md#getondemandcredits) | **GET** /on_demand/credits | Get On-Demand credit balance and model catalog
*OnDemandAPIApi* | [**listOnDemandBatches**](docs/Api/OnDemandAPIApi.md#listondemandbatches) | **GET** /on_demand/batches | List On-Demand batches
*OwnedMediaCommunitiesApi* | [**getOwnedMediaProfiles**](docs/Api/OwnedMediaCommunitiesApi.md#getownedmediaprofiles) | **GET** /projects/{id}/owned_media | Get a project&#39;s owned-media profiles
*OwnedMediaCommunitiesApi* | [**getOwnedMediaSummary**](docs/Api/OwnedMediaCommunitiesApi.md#getownedmediasummary) | **GET** /dimensions/owned_media/summary | Get an owned-media summary
*OwnedMediaCommunitiesApi* | [**listOwnedMedia**](docs/Api/OwnedMediaCommunitiesApi.md#listownedmedia) | **GET** /dimensions/owned_media | List owned-media citations
*OwnedMediaCommunitiesApi* | [**listOwnedMediaCitingPrompts**](docs/Api/OwnedMediaCommunitiesApi.md#listownedmediacitingprompts) | **GET** /dimensions/owned_media/citing_prompts | List the answers citing an owned-media item
*OwnedMediaCommunitiesApi* | [**listRedditCitations**](docs/Api/OwnedMediaCommunitiesApi.md#listredditcitations) | **GET** /dimensions/reddit | List cited Reddit content
*OwnedMediaCommunitiesApi* | [**updateOwnedMediaProfiles**](docs/Api/OwnedMediaCommunitiesApi.md#updateownedmediaprofiles) | **PATCH** /projects/{id}/owned_media | Update a project&#39;s owned-media profiles
*ProjectsApi* | [**createProject**](docs/Api/ProjectsApi.md#createproject) | **POST** /projects | Create a project (fast mode)
*ProjectsApi* | [**createProjectDraft**](docs/Api/ProjectsApi.md#createprojectdraft) | **POST** /project_drafts | Start a project draft (wizard step 1)
*ProjectsApi* | [**deleteProject**](docs/Api/ProjectsApi.md#deleteproject) | **DELETE** /projects/{id} | Delete a project
*ProjectsApi* | [**finalizeProjectDraft**](docs/Api/ProjectsApi.md#finalizeprojectdraft) | **POST** /project_drafts/{id}/finalize | Finalize a draft into a real project
*ProjectsApi* | [**getProjectDetails**](docs/Api/ProjectsApi.md#getprojectdetails) | **GET** /dimensions/projects/{id} | Project details
*ProjectsApi* | [**getProjectDraft**](docs/Api/ProjectsApi.md#getprojectdraft) | **GET** /project_drafts/{id} | Read a project draft
*ProjectsApi* | [**listLocales**](docs/Api/ProjectsApi.md#listlocales) | **GET** /dimensions/locales | List locales with data
*ProjectsApi* | [**listModels**](docs/Api/ProjectsApi.md#listmodels) | **GET** /dimensions/models | List models with data
*ProjectsApi* | [**listProjects**](docs/Api/ProjectsApi.md#listprojects) | **GET** /dimensions/projects | List projects
*ProjectsApi* | [**updateProject**](docs/Api/ProjectsApi.md#updateproject) | **PATCH** /projects/{id} | Update a project profile (Brand Book)
*ProjectsApi* | [**updateProjectDraft**](docs/Api/ProjectsApi.md#updateprojectdraft) | **PATCH** /project_drafts/{id} | Submit a wizard step
*PromptsApi* | [**acceptSuggestedPrompts**](docs/Api/PromptsApi.md#acceptsuggestedprompts) | **POST** /suggested_prompts/accept | Accept suggested prompts
*PromptsApi* | [**createPromptGeneration**](docs/Api/PromptsApi.md#createpromptgeneration) | **POST** /prompt_generations | Generate prompt suggestions
*PromptsApi* | [**createPrompts**](docs/Api/PromptsApi.md#createprompts) | **POST** /prompts | Bulk-create prompts
*PromptsApi* | [**deletePrompt**](docs/Api/PromptsApi.md#deleteprompt) | **DELETE** /prompts/{id} | Delete a prompt
*PromptsApi* | [**getPromptGeneration**](docs/Api/PromptsApi.md#getpromptgeneration) | **GET** /prompt_generations/{id} | Get a prompt generation run
*PromptsApi* | [**importPrompts**](docs/Api/PromptsApi.md#importprompts) | **POST** /prompts/import | Import prompts
*PromptsApi* | [**listPromptExecutions**](docs/Api/PromptsApi.md#listpromptexecutions) | **GET** /dimensions/prompt_executions | List prompt executions
*PromptsApi* | [**listPrompts**](docs/Api/PromptsApi.md#listprompts) | **GET** /dimensions/prompts | List prompts
*PromptsApi* | [**listQueryFanOuts**](docs/Api/PromptsApi.md#listqueryfanouts) | **GET** /dimensions/query_fan_outs | List query fan-out
*PromptsApi* | [**listSuggestedPrompts**](docs/Api/PromptsApi.md#listsuggestedprompts) | **GET** /suggested_prompts | List suggested prompts
*PromptsApi* | [**rejectSuggestedPrompts**](docs/Api/PromptsApi.md#rejectsuggestedprompts) | **POST** /suggested_prompts/reject | Reject suggested prompts
*PromptsApi* | [**updatePrompt**](docs/Api/PromptsApi.md#updateprompt) | **PATCH** /prompts/{id} | Edit a prompt&#39;s categorization
*RecommendationsApi* | [**getRecommendation**](docs/Api/RecommendationsApi.md#getrecommendation) | **GET** /recommendations/{id} | Get recommendation run with items
*RecommendationsApi* | [**launchRecommendations**](docs/Api/RecommendationsApi.md#launchrecommendations) | **POST** /recommendations | Launch a recommendations generation
*RecommendationsApi* | [**listRecommendations**](docs/Api/RecommendationsApi.md#listrecommendations) | **GET** /recommendations | List recommendation runs
*RecommendationsApi* | [**updateRecommendationItem**](docs/Api/RecommendationsApi.md#updaterecommendationitem) | **PATCH** /recommendations/{id}/items/{item_id} | Complete, archive or restore a recommendation item
*ReputationStudiesApi* | [**createReputationReport**](docs/Api/ReputationStudiesApi.md#createreputationreport) | **POST** /reputation/reports | Start a reputation report
*ReputationStudiesApi* | [**getReputationReport**](docs/Api/ReputationStudiesApi.md#getreputationreport) | **GET** /reputation/reports/{id} | Get reputation report scores
*ReputationStudiesApi* | [**getStudy**](docs/Api/ReputationStudiesApi.md#getstudy) | **GET** /studies/{id} | Get a custom AI study
*ReputationStudiesApi* | [**getStudyReport**](docs/Api/ReputationStudiesApi.md#getstudyreport) | **GET** /studies/{id}/reports/{report_id} | Get custom study report scores
*ReputationStudiesApi* | [**listReputationReports**](docs/Api/ReputationStudiesApi.md#listreputationreports) | **GET** /reputation/reports | List reputation reports
*ReputationStudiesApi* | [**listStudies**](docs/Api/ReputationStudiesApi.md#liststudies) | **GET** /studies | List custom AI studies
*SearchConsoleApi* | [**getSearchConsoleAiComparison**](docs/Api/SearchConsoleApi.md#getsearchconsoleaicomparison) | **GET** /search_console/ai_comparison | Search Console Generative AI vs Classic comparison (Growth+)
*SearchConsoleApi* | [**getSearchConsoleAiVisibilityGaps**](docs/Api/SearchConsoleApi.md#getsearchconsoleaivisibilitygaps) | **GET** /search_console/ai_visibility_gaps | Search Console queries vs AI tracking (Growth+)
*SearchConsoleApi* | [**getSearchConsoleBingComparison**](docs/Api/SearchConsoleApi.md#getsearchconsolebingcomparison) | **GET** /search_console/bing_comparison | Google vs Bing comparison (Growth+)
*SearchConsoleApi* | [**getSearchConsoleBrandSplit**](docs/Api/SearchConsoleApi.md#getsearchconsolebrandsplit) | **GET** /search_console/brand_split | Search Console branded vs non-branded split (Growth+)
*SearchConsoleApi* | [**getSearchConsoleCannibalization**](docs/Api/SearchConsoleApi.md#getsearchconsolecannibalization) | **GET** /search_console/cannibalization | Search Console keyword cannibalization (Growth+)
*SearchConsoleApi* | [**getSearchConsoleDecay**](docs/Api/SearchConsoleApi.md#getsearchconsoledecay) | **GET** /search_console/decay | Search Console content decay (Growth+)
*SearchConsoleApi* | [**getSearchConsoleOpportunities**](docs/Api/SearchConsoleApi.md#getsearchconsoleopportunities) | **GET** /search_console/opportunities | Search Console ranking opportunities (Growth+)
*SearchConsoleApi* | [**getSearchConsolePages**](docs/Api/SearchConsoleApi.md#getsearchconsolepages) | **GET** /search_console/pages | Top Search Console pages (Growth+)
*SearchConsoleApi* | [**getSearchConsoleQueries**](docs/Api/SearchConsoleApi.md#getsearchconsolequeries) | **GET** /search_console/queries | Top Search Console queries (Growth+)
*SearchConsoleApi* | [**getSearchConsoleRows**](docs/Api/SearchConsoleApi.md#getsearchconsolerows) | **GET** /search_console/rows | Search Console rows by several dimensions (Growth+)
*SearchConsoleApi* | [**getSearchConsoleSchema**](docs/Api/SearchConsoleApi.md#getsearchconsoleschema) | **GET** /search_console/schema | Search Console live query format (Growth+)
*SearchConsoleApi* | [**getSearchConsoleSummary**](docs/Api/SearchConsoleApi.md#getsearchconsolesummary) | **GET** /search_console/summary | Search Console summary (Growth+)
*SearchConsoleApi* | [**getSearchConsoleTimeseries**](docs/Api/SearchConsoleApi.md#getsearchconsoletimeseries) | **GET** /search_console/timeseries | Search Console time series (Growth+)
*SearchConsoleApi* | [**listSearchConsoleProperties**](docs/Api/SearchConsoleApi.md#listsearchconsoleproperties) | **GET** /search_console/properties | List Search Console properties (Growth+)
*SearchConsoleApi* | [**querySearchConsole**](docs/Api/SearchConsoleApi.md#querysearchconsole) | **POST** /search_console/query | Live native Search Console query (Growth+)
*SentimentsApi* | [**getSentimentTags**](docs/Api/SentimentsApi.md#getsentimenttags) | **GET** /reports/sentiment/tags | Sentiment by tag (Growth plan or above)
*SentimentsApi* | [**getSentimentTopics**](docs/Api/SentimentsApi.md#getsentimenttopics) | **GET** /reports/sentiment/topics | Sentiment by topic (Growth plan or above)
*SentimentsApi* | [**listSentimentCategories**](docs/Api/SentimentsApi.md#listsentimentcategories) | **GET** /dimensions/sentiments | List sentiment categories (Growth plan or above)
*SentimentsApi* | [**listSentimentRecords**](docs/Api/SentimentsApi.md#listsentimentrecords) | **GET** /sentiments | List sentiment records (Growth plan or above)
*ShoppingAdsApi* | [**listAds**](docs/Api/ShoppingAdsApi.md#listads) | **GET** /dimensions/ads | List AI ad placements
*ShoppingAdsApi* | [**listLocalBusinesses**](docs/Api/ShoppingAdsApi.md#listlocalbusinesses) | **GET** /dimensions/local_businesses | List local businesses
*ShoppingAdsApi* | [**listShopping**](docs/Api/ShoppingAdsApi.md#listshopping) | **GET** /dimensions/shopping | List shopping results
*SiteCrawlerApi* | [**compareSiteCrawls**](docs/Api/SiteCrawlerApi.md#comparesitecrawls) | **GET** /site_crawls/{id}/compare | Compare two Site Crawler runs
*SiteCrawlerApi* | [**controlSiteCrawl**](docs/Api/SiteCrawlerApi.md#controlsitecrawl) | **POST** /site_crawls/{id}/control | Control an active Site Crawler run
*SiteCrawlerApi* | [**createSiteCrawlExport**](docs/Api/SiteCrawlerApi.md#createsitecrawlexport) | **POST** /site_crawls/{id}/exports | Create a Site Crawler bulk export
*SiteCrawlerApi* | [**createSiteCrawlExtraction**](docs/Api/SiteCrawlerApi.md#createsitecrawlextraction) | **POST** /site_crawl_extractions | Create a custom Site Crawler extraction
*SiteCrawlerApi* | [**deleteSiteCrawlExtraction**](docs/Api/SiteCrawlerApi.md#deletesitecrawlextraction) | **DELETE** /site_crawl_extractions/{id} | Delete a custom Site Crawler extraction
*SiteCrawlerApi* | [**getSiteCrawl**](docs/Api/SiteCrawlerApi.md#getsitecrawl) | **GET** /site_crawls/{id} | Get a Site Crawler run summary
*SiteCrawlerApi* | [**getSiteCrawlExport**](docs/Api/SiteCrawlerApi.md#getsitecrawlexport) | **GET** /site_crawls/{id}/exports/{export_id} | Get Site Crawler export status &amp; download URL
*SiteCrawlerApi* | [**getSiteCrawlInlinks**](docs/Api/SiteCrawlerApi.md#getsitecrawlinlinks) | **GET** /site_crawls/{id}/inlinks | List internal body inlinks for a URL
*SiteCrawlerApi* | [**getSiteCrawlIssues**](docs/Api/SiteCrawlerApi.md#getsitecrawlissues) | **GET** /site_crawls/{id}/issues | List Site Crawler issues (5-state diff)
*SiteCrawlerApi* | [**getSiteCrawlLiveTelemetry**](docs/Api/SiteCrawlerApi.md#getsitecrawllivetelemetry) | **GET** /site_crawls/{id}/live | Get live Site Crawler telemetry
*SiteCrawlerApi* | [**getSiteCrawlLogsJoin**](docs/Api/SiteCrawlerApi.md#getsitecrawllogsjoin) | **GET** /site_crawls/{id}/logs_join | Get Crawl x Logs cross-join report
*SiteCrawlerApi* | [**getSiteCrawlPageContent**](docs/Api/SiteCrawlerApi.md#getsitecrawlpagecontent) | **GET** /site_crawls/{id}/page_content | Fetch archived page Markdown or HTML (+ optional diff)
*SiteCrawlerApi* | [**getSiteCrawlSegments**](docs/Api/SiteCrawlerApi.md#getsitecrawlsegments) | **GET** /site_crawls/{id}/segments | Get Site Crawler metrics by URL Segment
*SiteCrawlerApi* | [**getSiteCrawlStructure**](docs/Api/SiteCrawlerApi.md#getsitecrawlstructure) | **GET** /site_crawls/{id}/structure | Get Site Crawler structure report
*SiteCrawlerApi* | [**inspectSiteCrawlUrl**](docs/Api/SiteCrawlerApi.md#inspectsitecrawlurl) | **GET** /site_crawls/{id}/url | Inspect a single crawled URL (360-degree dossier)
*SiteCrawlerApi* | [**listSiteCrawlExtractions**](docs/Api/SiteCrawlerApi.md#listsitecrawlextractions) | **GET** /site_crawl_extractions | List custom Site Crawler extractions
*SiteCrawlerApi* | [**listSiteCrawls**](docs/Api/SiteCrawlerApi.md#listsitecrawls) | **GET** /site_crawls | List Site Crawler runs
*SiteCrawlerApi* | [**querySiteCrawlUrls**](docs/Api/SiteCrawlerApi.md#querysitecrawlurls) | **POST** /site_crawls/{id}/urls/query | Query crawled URLs
*SiteCrawlerApi* | [**runSiteCrawlExtractions**](docs/Api/SiteCrawlerApi.md#runsitecrawlextractions) | **POST** /site_crawls/{id}/extractions/run | Re-run custom extractions on 30-day HTML archive
*SiteCrawlerApi* | [**startSiteCrawl**](docs/Api/SiteCrawlerApi.md#startsitecrawl) | **POST** /site_crawls | Start a Site Crawler run
*SourcesCitationIntelligenceApi* | [**addUrlListEntries**](docs/Api/SourcesCitationIntelligenceApi.md#addurllistentries) | **POST** /url_lists/{id}/entries | Add entries to a URL list
*SourcesCitationIntelligenceApi* | [**createUrlList**](docs/Api/SourcesCitationIntelligenceApi.md#createurllist) | **POST** /url_lists | Create a URL list
*SourcesCitationIntelligenceApi* | [**deleteUrlList**](docs/Api/SourcesCitationIntelligenceApi.md#deleteurllist) | **DELETE** /url_lists/{id} | Delete a URL list
*SourcesCitationIntelligenceApi* | [**getCitedUrlContent**](docs/Api/SourcesCitationIntelligenceApi.md#getcitedurlcontent) | **GET** /citation_intelligence/urls/{url_sha256}/content | Cited URL cached content
*SourcesCitationIntelligenceApi* | [**getCitedUrlDetail**](docs/Api/SourcesCitationIntelligenceApi.md#getcitedurldetail) | **GET** /citation_intelligence/urls/{url_sha256} | Cited URL detail
*SourcesCitationIntelligenceApi* | [**getMentionsByCitingDomain**](docs/Api/SourcesCitationIntelligenceApi.md#getmentionsbycitingdomain) | **GET** /citation_intelligence/mentions_by_domain | Mention share by citing domain
*SourcesCitationIntelligenceApi* | [**getUrlList**](docs/Api/SourcesCitationIntelligenceApi.md#geturllist) | **GET** /url_lists/{id} | Get a URL list report
*SourcesCitationIntelligenceApi* | [**listCitationGroups**](docs/Api/SourcesCitationIntelligenceApi.md#listcitationgroups) | **GET** /citation_intelligence/groups | Grouped citation intelligence
*SourcesCitationIntelligenceApi* | [**listCitedUrlOccurrences**](docs/Api/SourcesCitationIntelligenceApi.md#listcitedurloccurrences) | **GET** /citation_intelligence/urls/{url_sha256}/occurrences | Cited URL occurrences
*SourcesCitationIntelligenceApi* | [**listSources**](docs/Api/SourcesCitationIntelligenceApi.md#listsources) | **GET** /dimensions/sources | List source URLs
*SourcesCitationIntelligenceApi* | [**listUrlLists**](docs/Api/SourcesCitationIntelligenceApi.md#listurllists) | **GET** /url_lists | List URL lists
*SourcesCitationIntelligenceApi* | [**removeUrlListEntries**](docs/Api/SourcesCitationIntelligenceApi.md#removeurllistentries) | **POST** /url_lists/{id}/entries/remove | Remove entries from a URL list
*SourcesCitationIntelligenceApi* | [**updateUrlList**](docs/Api/SourcesCitationIntelligenceApi.md#updateurllist) | **PATCH** /url_lists/{id} | Update a URL list
*StoreIntegrationsApi* | [**acceptCatalogPromptSuggestions**](docs/Api/StoreIntegrationsApi.md#acceptcatalogpromptsuggestions) | **POST** /catalog_prompt_suggestions/accept | Accept catalog prompt suggestions
*StoreIntegrationsApi* | [**createCatalogPromptSuggestions**](docs/Api/StoreIntegrationsApi.md#createcatalogpromptsuggestions) | **POST** /catalog_prompt_suggestions | Suggest buyer prompts from catalog products
*StoreIntegrationsApi* | [**getStoreConnection**](docs/Api/StoreIntegrationsApi.md#getstoreconnection) | **GET** /store_connection | Match a store to a project
*StoreIntegrationsApi* | [**listAiOrders**](docs/Api/StoreIntegrationsApi.md#listaiorders) | **GET** /ai_orders | Read AI-referred store orders
*StoreIntegrationsApi* | [**listCatalogPromptSuggestions**](docs/Api/StoreIntegrationsApi.md#listcatalogpromptsuggestions) | **GET** /catalog_prompt_suggestions | List catalog prompt suggestions
*StoreIntegrationsApi* | [**rejectCatalogPromptSuggestions**](docs/Api/StoreIntegrationsApi.md#rejectcatalogpromptsuggestions) | **POST** /catalog_prompt_suggestions/reject | Reject catalog prompt suggestions
*StoreIntegrationsApi* | [**replaceAiOrders**](docs/Api/StoreIntegrationsApi.md#replaceaiorders) | **PUT** /ai_orders | Replace AI-referred store orders for a window
*TeamApi* | [**createTeamInvitation**](docs/Api/TeamApi.md#createteaminvitation) | **POST** /team_invitations | Invite a team member
*TeamApi* | [**listTeamInvitations**](docs/Api/TeamApi.md#listteaminvitations) | **GET** /team_invitations | List pending team invitations
*TeamApi* | [**listTeamMembers**](docs/Api/TeamApi.md#listteammembers) | **GET** /team_members | List team members
*TeamApi* | [**removeTeamMember**](docs/Api/TeamApi.md#removeteammember) | **DELETE** /team_members/{id} | Remove a team member
*TeamApi* | [**revokeTeamInvitation**](docs/Api/TeamApi.md#revoketeaminvitation) | **DELETE** /team_invitations/{id} | Revoke a pending team invitation
*TechnicalGEOReportsApi* | [**createTechnicalGeoReports**](docs/Api/TechnicalGEOReportsApi.md#createtechnicalgeoreports) | **POST** /technical_geo_reports | Run technical GEO analysis
*TechnicalGEOReportsApi* | [**getTechnicalGeoReport**](docs/Api/TechnicalGEOReportsApi.md#gettechnicalgeoreport) | **GET** /technical_geo_reports/{id} | Get a technical GEO report
*TechnicalGEOReportsApi* | [**listTechnicalGeoReports**](docs/Api/TechnicalGEOReportsApi.md#listtechnicalgeoreports) | **GET** /technical_geo_reports | List technical GEO reports
*TechnicalGEOReportsApi* | [**revertTechnicalGeoReportContent**](docs/Api/TechnicalGEOReportsApi.md#reverttechnicalgeoreportcontent) | **POST** /technical_geo_reports/{id}/revert_content | Revert llms.txt report content
*TechnicalGEOReportsApi* | [**updateTechnicalGeoReportContent**](docs/Api/TechnicalGEOReportsApi.md#updatetechnicalgeoreportcontent) | **PATCH** /technical_geo_reports/{id}/content | Edit llms.txt report content
*WebhooksApi* | [**createWebhook**](docs/Api/WebhooksApi.md#createwebhook) | **POST** /webhooks | Create a webhook subscription
*WebhooksApi* | [**deleteWebhook**](docs/Api/WebhooksApi.md#deletewebhook) | **DELETE** /webhooks/{id} | Delete a webhook subscription
*WebhooksApi* | [**listWebhooks**](docs/Api/WebhooksApi.md#listwebhooks) | **GET** /webhooks | List webhook subscriptions
*WebhooksApi* | [**sampleWebhookPayloads**](docs/Api/WebhooksApi.md#samplewebhookpayloads) | **GET** /webhooks/sample/{event_type} | Sample event payloads

## Models

- [AccountAgentUsage](docs/Model/AccountAgentUsage.md)
- [AccountCapacity](docs/Model/AccountCapacity.md)
- [AccountExecutionQuota](docs/Model/AccountExecutionQuota.md)
- [AccountPitchQuota](docs/Model/AccountPitchQuota.md)
- [AccountQuota](docs/Model/AccountQuota.md)
- [Actor](docs/Model/Actor.md)
- [AdRow](docs/Model/AdRow.md)
- [AdsResponse](docs/Model/AdsResponse.md)
- [AdsTotals](docs/Model/AdsTotals.md)
- [AgentBot](docs/Model/AgentBot.md)
- [AgentBotsResponse](docs/Model/AgentBotsResponse.md)
- [AgentReadinessCheck](docs/Model/AgentReadinessCheck.md)
- [AgentReadinessCheckUrlRequest](docs/Model/AgentReadinessCheckUrlRequest.md)
- [AgentReadinessCheckUrlResponse](docs/Model/AgentReadinessCheckUrlResponse.md)
- [AgentReadinessLevelSummary](docs/Model/AgentReadinessLevelSummary.md)
- [AgentReadinessPageCheck](docs/Model/AgentReadinessPageCheck.md)
- [AgentReadinessPageCheckList](docs/Model/AgentReadinessPageCheckList.md)
- [AgentReadinessResponse](docs/Model/AgentReadinessResponse.md)
- [AgentReadinessResponseSummary](docs/Model/AgentReadinessResponseSummary.md)
- [AgentReadinessScanLaunchRequest](docs/Model/AgentReadinessScanLaunchRequest.md)
- [AgentReadinessScanLaunchResponse](docs/Model/AgentReadinessScanLaunchResponse.md)
- [AgentSimulationCreateRequest](docs/Model/AgentSimulationCreateRequest.md)
- [AgentSimulationRun](docs/Model/AgentSimulationRun.md)
- [AgentSimulationRunCreated](docs/Model/AgentSimulationRunCreated.md)
- [AgentSimulationRunDetail](docs/Model/AgentSimulationRunDetail.md)
- [AgentSimulationRunList](docs/Model/AgentSimulationRunList.md)
- [AgentSimulationStep](docs/Model/AgentSimulationStep.md)
- [AgentTrafficDiagnosticsResponse](docs/Model/AgentTrafficDiagnosticsResponse.md)
- [AgentTrafficDiagnosticsResponseCacheStatusesInner](docs/Model/AgentTrafficDiagnosticsResponseCacheStatusesInner.md)
- [AgentTrafficDiagnosticsResponseContentTypesInner](docs/Model/AgentTrafficDiagnosticsResponseContentTypesInner.md)
- [AgentTrafficDiagnosticsResponseHttpMethodsInner](docs/Model/AgentTrafficDiagnosticsResponseHttpMethodsInner.md)
- [AgentTrafficDiagnosticsResponseStatusCodesInner](docs/Model/AgentTrafficDiagnosticsResponseStatusCodesInner.md)
- [AgentTrafficDiagnosticsResponseTopSlowUrlsInner](docs/Model/AgentTrafficDiagnosticsResponseTopSlowUrlsInner.md)
- [AgentTrafficDiagnosticsResponseTtfbDistributionInner](docs/Model/AgentTrafficDiagnosticsResponseTtfbDistributionInner.md)
- [AgentTrafficDiagnosticsResponseVerificationMethodsInner](docs/Model/AgentTrafficDiagnosticsResponseVerificationMethodsInner.md)
- [AgentTrafficDiagnosticsResponseWasteScorecard](docs/Model/AgentTrafficDiagnosticsResponseWasteScorecard.md)
- [AgentTrafficExportCreateRequest](docs/Model/AgentTrafficExportCreateRequest.md)
- [AgentTrafficExportResponse](docs/Model/AgentTrafficExportResponse.md)
- [AgentTrafficReferralOperator](docs/Model/AgentTrafficReferralOperator.md)
- [AgentTrafficReferralsResponse](docs/Model/AgentTrafficReferralsResponse.md)
- [AgentTrafficReferralsResponseTotals](docs/Model/AgentTrafficReferralsResponseTotals.md)
- [AgentTrafficResponse](docs/Model/AgentTrafficResponse.md)
- [AgentTrafficSegmentSummary](docs/Model/AgentTrafficSegmentSummary.md)
- [AgentTrafficSegmentsDimension](docs/Model/AgentTrafficSegmentsDimension.md)
- [AgentTrafficSegmentsResponse](docs/Model/AgentTrafficSegmentsResponse.md)
- [AgentTrafficTotals](docs/Model/AgentTrafficTotals.md)
- [AgentTrafficUrlBotCount](docs/Model/AgentTrafficUrlBotCount.md)
- [AgentTrafficUrlRow](docs/Model/AgentTrafficUrlRow.md)
- [AgentTrafficUrlsFacets](docs/Model/AgentTrafficUrlsFacets.md)
- [AgentTrafficUrlsResponse](docs/Model/AgentTrafficUrlsResponse.md)
- [AiModelCitationRates](docs/Model/AiModelCitationRates.md)
- [AiModelCitationTotals](docs/Model/AiModelCitationTotals.md)
- [AiModelCitationTotalsAllOfDistribution](docs/Model/AiModelCitationTotalsAllOfDistribution.md)
- [AiModelCitationsPerAnswerResponse](docs/Model/AiModelCitationsPerAnswerResponse.md)
- [AiModelCitationsPerAnswerResponseByModelInner](docs/Model/AiModelCitationsPerAnswerResponseByModelInner.md)
- [AiModelCitationsPerAnswerResponseChartInner](docs/Model/AiModelCitationsPerAnswerResponseChartInner.md)
- [AiModelCitationsPerAnswerResponseFilters](docs/Model/AiModelCitationsPerAnswerResponseFilters.md)
- [AiModelCitationsRow](docs/Model/AiModelCitationsRow.md)
- [AiModelDeclineCounts](docs/Model/AiModelDeclineCounts.md)
- [AiModelDeclinedAnswersResponse](docs/Model/AiModelDeclinedAnswersResponse.md)
- [AiModelDeclinedAnswersResponseByPrompt](docs/Model/AiModelDeclinedAnswersResponseByPrompt.md)
- [AiModelDeclinedAnswersResponseByPromptDataInner](docs/Model/AiModelDeclinedAnswersResponseByPromptDataInner.md)
- [AiModelDeclinedAnswersResponseChartInner](docs/Model/AiModelDeclinedAnswersResponseChartInner.md)
- [AiModelDeclinedAnswersResponseFilters](docs/Model/AiModelDeclinedAnswersResponseFilters.md)
- [AiModelDeclinedAnswersResponseSummary](docs/Model/AiModelDeclinedAnswersResponseSummary.md)
- [AiModelInsightsFiltersEcho](docs/Model/AiModelInsightsFiltersEcho.md)
- [AiModelInsightsModel](docs/Model/AiModelInsightsModel.md)
- [AiModelInsightsReportFiltersEcho](docs/Model/AiModelInsightsReportFiltersEcho.md)
- [AiModelInsightsSummaryResponse](docs/Model/AiModelInsightsSummaryResponse.md)
- [AiModelInsightsSummaryResponseSummary](docs/Model/AiModelInsightsSummaryResponseSummary.md)
- [AiModelInsightsSummaryResponseSummaryBrandNetSentimentByModel](docs/Model/AiModelInsightsSummaryResponseSummaryBrandNetSentimentByModel.md)
- [AiModelInsightsSummaryResponseSummaryCitationsByModel](docs/Model/AiModelInsightsSummaryResponseSummaryCitationsByModel.md)
- [AiModelInsightsSummaryResponseSummaryMentionsByModel](docs/Model/AiModelInsightsSummaryResponseSummaryMentionsByModel.md)
- [AiModelInsightsSummaryResponseSummarySentimentMarketShare](docs/Model/AiModelInsightsSummaryResponseSummarySentimentMarketShare.md)
- [AiModelInsightsSummaryResponseSummaryWeightedVisibilityByModel](docs/Model/AiModelInsightsSummaryResponseSummaryWeightedVisibilityByModel.md)
- [AiModelInsightsSummaryResponseSummaryWeightedVisibilityMarketShare](docs/Model/AiModelInsightsSummaryResponseSummaryWeightedVisibilityMarketShare.md)
- [AiModelMentionsRow](docs/Model/AiModelMentionsRow.md)
- [AiModelPositionDistributionBrand](docs/Model/AiModelPositionDistributionBrand.md)
- [AiModelPositionDistributionBrandBucketsInner](docs/Model/AiModelPositionDistributionBrandBucketsInner.md)
- [AiModelPositionDistributionBrandBucketsInnerDataInner](docs/Model/AiModelPositionDistributionBrandBucketsInnerDataInner.md)
- [AiModelPositionDistributionResponse](docs/Model/AiModelPositionDistributionResponse.md)
- [AiModelRateCell](docs/Model/AiModelRateCell.md)
- [AiModelRateMatrix](docs/Model/AiModelRateMatrix.md)
- [AiModelRateMatrixActor](docs/Model/AiModelRateMatrixActor.md)
- [AiModelSentimentCell](docs/Model/AiModelSentimentCell.md)
- [AiModelSentimentMatrixActor](docs/Model/AiModelSentimentMatrixActor.md)
- [AiModelSentimentRow](docs/Model/AiModelSentimentRow.md)
- [AiModelWeightedVisibilityCell](docs/Model/AiModelWeightedVisibilityCell.md)
- [AiModelWeightedVisibilityMatrixActor](docs/Model/AiModelWeightedVisibilityMatrixActor.md)
- [AiModelWeightedVisibilityRow](docs/Model/AiModelWeightedVisibilityRow.md)
- [AiOrdersResponse](docs/Model/AiOrdersResponse.md)
- [AiOrdersResponseBySourceInner](docs/Model/AiOrdersResponseBySourceInner.md)
- [AiOrdersResponseSeriesInner](docs/Model/AiOrdersResponseSeriesInner.md)
- [AiOrdersResponseTotals](docs/Model/AiOrdersResponseTotals.md)
- [AiOrdersUpdateRequest](docs/Model/AiOrdersUpdateRequest.md)
- [AiOrdersUpdateRequestDaysInner](docs/Model/AiOrdersUpdateRequestDaysInner.md)
- [AiOrdersUpdateResponse](docs/Model/AiOrdersUpdateResponse.md)
- [AiOverviewResultCounts](docs/Model/AiOverviewResultCounts.md)
- [AiOverviewResultsResponse](docs/Model/AiOverviewResultsResponse.md)
- [AiOverviewResultsResponseByPrompt](docs/Model/AiOverviewResultsResponseByPrompt.md)
- [AiOverviewResultsResponseByPromptDataInner](docs/Model/AiOverviewResultsResponseByPromptDataInner.md)
- [AiOverviewResultsResponseChartInner](docs/Model/AiOverviewResultsResponseChartInner.md)
- [AiTrafficResponse](docs/Model/AiTrafficResponse.md)
- [AiTrafficResponseBySourceInner](docs/Model/AiTrafficResponseBySourceInner.md)
- [AiTrafficResponseTotals](docs/Model/AiTrafficResponseTotals.md)
- [AllCitationRecord](docs/Model/AllCitationRecord.md)
- [AllCitationsResponse](docs/Model/AllCitationsResponse.md)
- [AllMentionRecord](docs/Model/AllMentionRecord.md)
- [AllMentionsResponse](docs/Model/AllMentionsResponse.md)
- [AnalystScoreRow](docs/Model/AnalystScoreRow.md)
- [AnnotationCreateResponse](docs/Model/AnnotationCreateResponse.md)
- [AnnotationCreateResponseAnnotation](docs/Model/AnnotationCreateResponseAnnotation.md)
- [AnnotationDeleteResponse](docs/Model/AnnotationDeleteResponse.md)
- [AnnotationRecord](docs/Model/AnnotationRecord.md)
- [AnnotationRecordAnnotationCategory](docs/Model/AnnotationRecordAnnotationCategory.md)
- [AnnotationUpdateResponse](docs/Model/AnnotationUpdateResponse.md)
- [AnnotationsResponse](docs/Model/AnnotationsResponse.md)
- [AnswerDetails](docs/Model/AnswerDetails.md)
- [AnswerDetailsLocale](docs/Model/AnswerDetailsLocale.md)
- [AnswerRecord](docs/Model/AnswerRecord.md)
- [AnswersResponse](docs/Model/AnswersResponse.md)
- [ApiError](docs/Model/ApiError.md)
- [ApiErrorError](docs/Model/ApiErrorError.md)
- [ApiKeyInfo](docs/Model/ApiKeyInfo.md)
- [AssignPromptTagsRequest](docs/Model/AssignPromptTagsRequest.md)
- [BingWebmasterListResponse](docs/Model/BingWebmasterListResponse.md)
- [BingWebmasterListResponseDataInner](docs/Model/BingWebmasterListResponseDataInner.md)
- [BingWebmasterMetrics](docs/Model/BingWebmasterMetrics.md)
- [BingWebmasterSummaryResponse](docs/Model/BingWebmasterSummaryResponse.md)
- [BingWebmasterTimeseriesResponse](docs/Model/BingWebmasterTimeseriesResponse.md)
- [BingWebmasterTimeseriesResponseDataInner](docs/Model/BingWebmasterTimeseriesResponseDataInner.md)
- [CatalogProduct](docs/Model/CatalogProduct.md)
- [CatalogPromptSuggestion](docs/Model/CatalogPromptSuggestion.md)
- [CatalogPromptSuggestionIdsRequest](docs/Model/CatalogPromptSuggestionIdsRequest.md)
- [CatalogPromptSuggestionProduct](docs/Model/CatalogPromptSuggestionProduct.md)
- [CatalogPromptSuggestionsAcceptResponse](docs/Model/CatalogPromptSuggestionsAcceptResponse.md)
- [CatalogPromptSuggestionsAcceptResponseAcceptedInner](docs/Model/CatalogPromptSuggestionsAcceptResponseAcceptedInner.md)
- [CatalogPromptSuggestionsAcceptResponseSkippedInner](docs/Model/CatalogPromptSuggestionsAcceptResponseSkippedInner.md)
- [CatalogPromptSuggestionsCreateRequest](docs/Model/CatalogPromptSuggestionsCreateRequest.md)
- [CatalogPromptSuggestionsCreateResponse](docs/Model/CatalogPromptSuggestionsCreateResponse.md)
- [CatalogPromptSuggestionsRejectResponse](docs/Model/CatalogPromptSuggestionsRejectResponse.md)
- [CatalogPromptSuggestionsResponse](docs/Model/CatalogPromptSuggestionsResponse.md)
- [CitationGroupRow](docs/Model/CitationGroupRow.md)
- [CitationGroupRowAggregateDetails](docs/Model/CitationGroupRowAggregateDetails.md)
- [CitationGroupsResponse](docs/Model/CitationGroupsResponse.md)
- [CitationIntelligenceFiltersEcho](docs/Model/CitationIntelligenceFiltersEcho.md)
- [CitationMatchMode](docs/Model/CitationMatchMode.md)
- [CitationPageCache](docs/Model/CitationPageCache.md)
- [CitationPageDetails](docs/Model/CitationPageDetails.md)
- [CitationPageDetailsContent](docs/Model/CitationPageDetailsContent.md)
- [CitationPageMentions](docs/Model/CitationPageMentions.md)
- [CitationPageMentionsBrandsInner](docs/Model/CitationPageMentionsBrandsInner.md)
- [CitationPageMentionsMentionsInner](docs/Model/CitationPageMentionsMentionsInner.md)
- [CitationRecord](docs/Model/CitationRecord.md)
- [CitationSeries](docs/Model/CitationSeries.md)
- [CitationsResponse](docs/Model/CitationsResponse.md)
- [CitedUrlContentResponse](docs/Model/CitedUrlContentResponse.md)
- [CitedUrlDetailsResponse](docs/Model/CitedUrlDetailsResponse.md)
- [CitedUrlDetailsResponseStats](docs/Model/CitedUrlDetailsResponseStats.md)
- [CitedUrlDetailsResponseStatsSourceTypes](docs/Model/CitedUrlDetailsResponseStatsSourceTypes.md)
- [CitedUrlOccurrencesResponse](docs/Model/CitedUrlOccurrencesResponse.md)
- [CitedUrlOccurrencesResponseAllOfData](docs/Model/CitedUrlOccurrencesResponseAllOfData.md)
- [CitingDomainMentionShareResponse](docs/Model/CitingDomainMentionShareResponse.md)
- [CitingDomainMentionShareResponseDataInner](docs/Model/CitingDomainMentionShareResponseDataInner.md)
- [CitingDomainMentionShareResponseDataInnerActorsInner](docs/Model/CitingDomainMentionShareResponseDataInnerActorsInner.md)
- [CmsContentItem](docs/Model/CmsContentItem.md)
- [CmsContentItemResponse](docs/Model/CmsContentItemResponse.md)
- [CmsContentListResponse](docs/Model/CmsContentListResponse.md)
- [CmsContentSummary](docs/Model/CmsContentSummary.md)
- [CmsPublication](docs/Model/CmsPublication.md)
- [CmsSendResponse](docs/Model/CmsSendResponse.md)
- [CmsSite](docs/Model/CmsSite.md)
- [CollectionCreateResponse](docs/Model/CollectionCreateResponse.md)
- [CollectionCreateResponseCollection](docs/Model/CollectionCreateResponseCollection.md)
- [CollectionDeleteResponse](docs/Model/CollectionDeleteResponse.md)
- [CollectionUpdateResponse](docs/Model/CollectionUpdateResponse.md)
- [CollectionUpdateResponseCollection](docs/Model/CollectionUpdateResponseCollection.md)
- [CollectionsResponse](docs/Model/CollectionsResponse.md)
- [CompareSiteCrawls200Response](docs/Model/CompareSiteCrawls200Response.md)
- [Competitor](docs/Model/Competitor.md)
- [CompetitorCitationRecord](docs/Model/CompetitorCitationRecord.md)
- [CompetitorCitationsResponse](docs/Model/CompetitorCitationsResponse.md)
- [CompetitorContentKpis](docs/Model/CompetitorContentKpis.md)
- [CompetitorContentPage](docs/Model/CompetitorContentPage.md)
- [CompetitorContentResponse](docs/Model/CompetitorContentResponse.md)
- [CompetitorContentSiteStatus](docs/Model/CompetitorContentSiteStatus.md)
- [CompetitorCreateResponse](docs/Model/CompetitorCreateResponse.md)
- [CompetitorCreateResponseCompetitor](docs/Model/CompetitorCreateResponseCompetitor.md)
- [CompetitorDeleteResponse](docs/Model/CompetitorDeleteResponse.md)
- [CompetitorDetails](docs/Model/CompetitorDetails.md)
- [CompetitorDiscoveryState](docs/Model/CompetitorDiscoveryState.md)
- [CompetitorMentionRecord](docs/Model/CompetitorMentionRecord.md)
- [CompetitorMentionsResponse](docs/Model/CompetitorMentionsResponse.md)
- [CompetitorSuggestion](docs/Model/CompetitorSuggestion.md)
- [CompetitorSuggestionsResponse](docs/Model/CompetitorSuggestionsResponse.md)
- [CompetitorUpdateResponse](docs/Model/CompetitorUpdateResponse.md)
- [CompetitorUpdateResponseCompetitor](docs/Model/CompetitorUpdateResponseCompetitor.md)
- [ControlSiteCrawl200Response](docs/Model/ControlSiteCrawl200Response.md)
- [ControlSiteCrawlRequest](docs/Model/ControlSiteCrawlRequest.md)
- [CreateAnnotationRequest](docs/Model/CreateAnnotationRequest.md)
- [CreateApiKey201Response](docs/Model/CreateApiKey201Response.md)
- [CreateApiKeyRequest](docs/Model/CreateApiKeyRequest.md)
- [CreateCollectionRequest](docs/Model/CreateCollectionRequest.md)
- [CreateCompetitorRequest](docs/Model/CreateCompetitorRequest.md)
- [CreateOnDemandBatchRequest](docs/Model/CreateOnDemandBatchRequest.md)
- [CreateOnDemandBatchRequestBrand](docs/Model/CreateOnDemandBatchRequestBrand.md)
- [CreateOnDemandBatchRequestCompetitorsInner](docs/Model/CreateOnDemandBatchRequestCompetitorsInner.md)
- [CreateOnDemandBatchRequestLocation](docs/Model/CreateOnDemandBatchRequestLocation.md)
- [CreateProjectDraftRequest](docs/Model/CreateProjectDraftRequest.md)
- [CreateReputationReportRequest](docs/Model/CreateReputationReportRequest.md)
- [CreateSiteCrawlExport201Response](docs/Model/CreateSiteCrawlExport201Response.md)
- [CreateSiteCrawlExportRequest](docs/Model/CreateSiteCrawlExportRequest.md)
- [CreateSiteCrawlExtraction201Response](docs/Model/CreateSiteCrawlExtraction201Response.md)
- [CreateSiteCrawlExtractionRequest](docs/Model/CreateSiteCrawlExtractionRequest.md)
- [CreateTeamInvitation201Response](docs/Model/CreateTeamInvitation201Response.md)
- [CreateTeamInvitationRequest](docs/Model/CreateTeamInvitationRequest.md)
- [CreateTechnicalGeoReportsRequest](docs/Model/CreateTechnicalGeoReportsRequest.md)
- [CreateWebhook201Response](docs/Model/CreateWebhook201Response.md)
- [CreateWebhookRequest](docs/Model/CreateWebhookRequest.md)
- [CustomReportBlock](docs/Model/CustomReportBlock.md)
- [CustomReportDateRange](docs/Model/CustomReportDateRange.md)
- [CustomReportDetailResponse](docs/Model/CustomReportDetailResponse.md)
- [CustomReportFilters](docs/Model/CustomReportFilters.md)
- [CustomReportSchedule](docs/Model/CustomReportSchedule.md)
- [CustomReportSendResponse](docs/Model/CustomReportSendResponse.md)
- [CustomReportSummary](docs/Model/CustomReportSummary.md)
- [CustomReportWidget](docs/Model/CustomReportWidget.md)
- [CustomReportWidgetRef](docs/Model/CustomReportWidgetRef.md)
- [CustomReportsResponse](docs/Model/CustomReportsResponse.md)
- [DeleteSiteCrawlExtraction200Response](docs/Model/DeleteSiteCrawlExtraction200Response.md)
- [DeleteWebhook200Response](docs/Model/DeleteWebhook200Response.md)
- [FactCheckDiffSummary](docs/Model/FactCheckDiffSummary.md)
- [FactCheckFact](docs/Model/FactCheckFact.md)
- [FactCheckFactsResponse](docs/Model/FactCheckFactsResponse.md)
- [FactCheckFactsResponseFilters](docs/Model/FactCheckFactsResponseFilters.md)
- [FactCheckFindingFields](docs/Model/FactCheckFindingFields.md)
- [FactCheckFindingResponse](docs/Model/FactCheckFindingResponse.md)
- [FactCheckFindingResponseAllOfExamples](docs/Model/FactCheckFindingResponseAllOfExamples.md)
- [FactCheckFindingResponseAllOfFact](docs/Model/FactCheckFindingResponseAllOfFact.md)
- [FactCheckFindingResponseAllOfModels](docs/Model/FactCheckFindingResponseAllOfModels.md)
- [FactCheckFindingResponseAllOfPages](docs/Model/FactCheckFindingResponseAllOfPages.md)
- [FactCheckFindingsResponse](docs/Model/FactCheckFindingsResponse.md)
- [FactCheckFindingsResponseDataInner](docs/Model/FactCheckFindingsResponseDataInner.md)
- [FactCheckFindingsResponseFilters](docs/Model/FactCheckFindingsResponseFilters.md)
- [FactCheckQuota](docs/Model/FactCheckQuota.md)
- [FactCheckRun](docs/Model/FactCheckRun.md)
- [FactCheckRunLaunchRequest](docs/Model/FactCheckRunLaunchRequest.md)
- [FactCheckRunLaunchResponse](docs/Model/FactCheckRunLaunchResponse.md)
- [FactCheckRunsResponse](docs/Model/FactCheckRunsResponse.md)
- [FactCheckRunsResponseFilters](docs/Model/FactCheckRunsResponseFilters.md)
- [FactCheckSheet](docs/Model/FactCheckSheet.md)
- [FactCheckSheetCollection](docs/Model/FactCheckSheetCollection.md)
- [FactCheckSheetRef](docs/Model/FactCheckSheetRef.md)
- [FactCheckSheetsResponse](docs/Model/FactCheckSheetsResponse.md)
- [FactCheckSummaryResponse](docs/Model/FactCheckSummaryResponse.md)
- [FactCheckSummaryResponseFindings](docs/Model/FactCheckSummaryResponseFindings.md)
- [FinalizeProjectDraftRequest](docs/Model/FinalizeProjectDraftRequest.md)
- [GeoAlert](docs/Model/GeoAlert.md)
- [GeoAlertEventsInner](docs/Model/GeoAlertEventsInner.md)
- [GeoAlertList](docs/Model/GeoAlertList.md)
- [GeoAudit](docs/Model/GeoAudit.md)
- [GeoAuditArchived](docs/Model/GeoAuditArchived.md)
- [GeoAuditComparison](docs/Model/GeoAuditComparison.md)
- [GeoAuditComparisonChangesInner](docs/Model/GeoAuditComparisonChangesInner.md)
- [GeoAuditCreateRequest](docs/Model/GeoAuditCreateRequest.md)
- [GeoAuditCreateResponse](docs/Model/GeoAuditCreateResponse.md)
- [GeoAuditFinding](docs/Model/GeoAuditFinding.md)
- [GeoAuditFindingList](docs/Model/GeoAuditFindingList.md)
- [GeoAuditIssue](docs/Model/GeoAuditIssue.md)
- [GeoAuditIssueList](docs/Model/GeoAuditIssueList.md)
- [GeoAuditIssueResponse](docs/Model/GeoAuditIssueResponse.md)
- [GeoAuditIssueUpdateRequest](docs/Model/GeoAuditIssueUpdateRequest.md)
- [GeoAuditList](docs/Model/GeoAuditList.md)
- [GeoAuditResponse](docs/Model/GeoAuditResponse.md)
- [GeoAuditRun](docs/Model/GeoAuditRun.md)
- [GeoAuditRunDetail](docs/Model/GeoAuditRunDetail.md)
- [GeoAuditRunList](docs/Model/GeoAuditRunList.md)
- [GeoAuditRunResponse](docs/Model/GeoAuditRunResponse.md)
- [GeoAuditSchedule](docs/Model/GeoAuditSchedule.md)
- [GeoAuditUpdateRequest](docs/Model/GeoAuditUpdateRequest.md)
- [GetAccount200Response](docs/Model/GetAccount200Response.md)
- [GetAccount200ResponseLimits](docs/Model/GetAccount200ResponseLimits.md)
- [GetAccount200ResponseRateLimits](docs/Model/GetAccount200ResponseRateLimits.md)
- [GetAccount200ResponseSubscription](docs/Model/GetAccount200ResponseSubscription.md)
- [GetOnDemandBatch200Response](docs/Model/GetOnDemandBatch200Response.md)
- [GetOnDemandBatchResults200Response](docs/Model/GetOnDemandBatchResults200Response.md)
- [GetOnDemandCredits200Response](docs/Model/GetOnDemandCredits200Response.md)
- [GetOnDemandCredits200ResponseModelsInner](docs/Model/GetOnDemandCredits200ResponseModelsInner.md)
- [GetSiteCrawl200Response](docs/Model/GetSiteCrawl200Response.md)
- [GetSiteCrawlInlinks200Response](docs/Model/GetSiteCrawlInlinks200Response.md)
- [GetSiteCrawlIssues200Response](docs/Model/GetSiteCrawlIssues200Response.md)
- [GetSiteCrawlLiveTelemetry200Response](docs/Model/GetSiteCrawlLiveTelemetry200Response.md)
- [GetSiteCrawlLogsJoin200Response](docs/Model/GetSiteCrawlLogsJoin200Response.md)
- [GetSiteCrawlPageContent200Response](docs/Model/GetSiteCrawlPageContent200Response.md)
- [GetSiteCrawlSegments200Response](docs/Model/GetSiteCrawlSegments200Response.md)
- [GetSiteCrawlStructure200Response](docs/Model/GetSiteCrawlStructure200Response.md)
- [InspectSiteCrawlUrl200Response](docs/Model/InspectSiteCrawlUrl200Response.md)
- [IntelligenceDocumentBlock](docs/Model/IntelligenceDocumentBlock.md)
- [IntelligenceDocumentResponse](docs/Model/IntelligenceDocumentResponse.md)
- [IntelligenceDocumentSource](docs/Model/IntelligenceDocumentSource.md)
- [IntelligenceDocumentUpdateRequest](docs/Model/IntelligenceDocumentUpdateRequest.md)
- [IntelligenceDocumentUpdateRequestChangesInner](docs/Model/IntelligenceDocumentUpdateRequestChangesInner.md)
- [IntelligenceDocumentUpdateResponse](docs/Model/IntelligenceDocumentUpdateResponse.md)
- [IntelligenceDocumentVersion](docs/Model/IntelligenceDocumentVersion.md)
- [IntelligencePageCitations](docs/Model/IntelligencePageCitations.md)
- [IntelligencePageCitationsBefore](docs/Model/IntelligencePageCitationsBefore.md)
- [IntelligencePageCitationsByModelInner](docs/Model/IntelligencePageCitationsByModelInner.md)
- [IntelligencePageCitationsOverTimeInner](docs/Model/IntelligencePageCitationsOverTimeInner.md)
- [IntelligenceTask](docs/Model/IntelligenceTask.md)
- [IntelligenceTaskCreateRequest](docs/Model/IntelligenceTaskCreateRequest.md)
- [IntelligenceTaskDeleteResponse](docs/Model/IntelligenceTaskDeleteResponse.md)
- [IntelligenceTaskDocument](docs/Model/IntelligenceTaskDocument.md)
- [IntelligenceTaskProduct](docs/Model/IntelligenceTaskProduct.md)
- [IntelligenceTaskProductImagesInner](docs/Model/IntelligenceTaskProductImagesInner.md)
- [IntelligenceTaskReadResponse](docs/Model/IntelligenceTaskReadResponse.md)
- [IntelligenceTaskRegenerateRequest](docs/Model/IntelligenceTaskRegenerateRequest.md)
- [IntelligenceTaskSummary](docs/Model/IntelligenceTaskSummary.md)
- [IntelligenceTaskUpdateRequest](docs/Model/IntelligenceTaskUpdateRequest.md)
- [IntelligenceTaskUpdateResponse](docs/Model/IntelligenceTaskUpdateResponse.md)
- [IntelligenceTasksResponse](docs/Model/IntelligenceTasksResponse.md)
- [LaunchRecommendationsRequest](docs/Model/LaunchRecommendationsRequest.md)
- [ListApiKeys200Response](docs/Model/ListApiKeys200Response.md)
- [ListCompetitors200Response](docs/Model/ListCompetitors200Response.md)
- [ListOnDemandBatches200Response](docs/Model/ListOnDemandBatches200Response.md)
- [ListProjects200Response](docs/Model/ListProjects200Response.md)
- [ListSiteCrawlExtractions200Response](docs/Model/ListSiteCrawlExtractions200Response.md)
- [ListSiteCrawls200Response](docs/Model/ListSiteCrawls200Response.md)
- [ListTeamInvitations200Response](docs/Model/ListTeamInvitations200Response.md)
- [ListTeamMembers200Response](docs/Model/ListTeamMembers200Response.md)
- [ListWebhooks200Response](docs/Model/ListWebhooks200Response.md)
- [ListWebhooks200ResponseDataInner](docs/Model/ListWebhooks200ResponseDataInner.md)
- [LlmsTxtTechnicalGeoReport](docs/Model/LlmsTxtTechnicalGeoReport.md)
- [LlmsTxtTechnicalGeoReportResultData](docs/Model/LlmsTxtTechnicalGeoReportResultData.md)
- [LocalBusiness](docs/Model/LocalBusiness.md)
- [LocalBusinessesResponse](docs/Model/LocalBusinessesResponse.md)
- [LocalBusinessesTotals](docs/Model/LocalBusinessesTotals.md)
- [LocalesResponse](docs/Model/LocalesResponse.md)
- [LocationCreateRequest](docs/Model/LocationCreateRequest.md)
- [LocationDeleteResponse](docs/Model/LocationDeleteResponse.md)
- [LocationLookupResponse](docs/Model/LocationLookupResponse.md)
- [LocationMetricsByModel](docs/Model/LocationMetricsByModel.md)
- [LocationMetricsItem](docs/Model/LocationMetricsItem.md)
- [LocationMetricsKpiHighlight](docs/Model/LocationMetricsKpiHighlight.md)
- [LocationMetricsKpis](docs/Model/LocationMetricsKpis.md)
- [LocationMetricsLeader](docs/Model/LocationMetricsLeader.md)
- [LocationMetricsLocation](docs/Model/LocationMetricsLocation.md)
- [LocationMetricsResponse](docs/Model/LocationMetricsResponse.md)
- [LocationResponse](docs/Model/LocationResponse.md)
- [LocationUpdateRequest](docs/Model/LocationUpdateRequest.md)
- [LocationsListResponse](docs/Model/LocationsListResponse.md)
- [MentionRecord](docs/Model/MentionRecord.md)
- [MentionsResponse](docs/Model/MentionsResponse.md)
- [MetricsFiltersEcho](docs/Model/MetricsFiltersEcho.md)
- [ModelsResponse](docs/Model/ModelsResponse.md)
- [OnDemandBatch](docs/Model/OnDemandBatch.md)
- [OnDemandBatchCreated](docs/Model/OnDemandBatchCreated.md)
- [OnDemandItem](docs/Model/OnDemandItem.md)
- [OwnedMediaAgeBucketShare](docs/Model/OwnedMediaAgeBucketShare.md)
- [OwnedMediaCitedItem](docs/Model/OwnedMediaCitedItem.md)
- [OwnedMediaCitedItemStats](docs/Model/OwnedMediaCitedItemStats.md)
- [OwnedMediaCitingAnswer](docs/Model/OwnedMediaCitingAnswer.md)
- [OwnedMediaCitingPromptsResponse](docs/Model/OwnedMediaCitingPromptsResponse.md)
- [OwnedMediaContentTypeShare](docs/Model/OwnedMediaContentTypeShare.md)
- [OwnedMediaCountryShare](docs/Model/OwnedMediaCountryShare.md)
- [OwnedMediaKpiChanges](docs/Model/OwnedMediaKpiChanges.md)
- [OwnedMediaKpis](docs/Model/OwnedMediaKpis.md)
- [OwnedMediaListResponse](docs/Model/OwnedMediaListResponse.md)
- [OwnedMediaModelShare](docs/Model/OwnedMediaModelShare.md)
- [OwnedMediaPlatformActivityPeriod](docs/Model/OwnedMediaPlatformActivityPeriod.md)
- [OwnedMediaPlatformProfiles](docs/Model/OwnedMediaPlatformProfiles.md)
- [OwnedMediaPlatformRollup](docs/Model/OwnedMediaPlatformRollup.md)
- [OwnedMediaPlatformRollupWeeklyInner](docs/Model/OwnedMediaPlatformRollupWeeklyInner.md)
- [OwnedMediaProfile](docs/Model/OwnedMediaProfile.md)
- [OwnedMediaProfileSettings](docs/Model/OwnedMediaProfileSettings.md)
- [OwnedMediaProfilesResponse](docs/Model/OwnedMediaProfilesResponse.md)
- [OwnedMediaProfilesUpdateResponse](docs/Model/OwnedMediaProfilesUpdateResponse.md)
- [OwnedMediaRow](docs/Model/OwnedMediaRow.md)
- [OwnedMediaStoreTotals](docs/Model/OwnedMediaStoreTotals.md)
- [OwnedMediaSummaryActivityPeriod](docs/Model/OwnedMediaSummaryActivityPeriod.md)
- [OwnedMediaSummaryResponse](docs/Model/OwnedMediaSummaryResponse.md)
- [OwnedMediaSummaryResponsePrevious](docs/Model/OwnedMediaSummaryResponsePrevious.md)
- [OwnedMediaWeek](docs/Model/OwnedMediaWeek.md)
- [PaginatedEnvelope](docs/Model/PaginatedEnvelope.md)
- [Ping200Response](docs/Model/Ping200Response.md)
- [Project](docs/Model/Project.md)
- [ProjectCreateRequest](docs/Model/ProjectCreateRequest.md)
- [ProjectCreateRequestCollectionsInner](docs/Model/ProjectCreateRequestCollectionsInner.md)
- [ProjectCreateRequestCompetitorsInner](docs/Model/ProjectCreateRequestCompetitorsInner.md)
- [ProjectCreateRequestOwnedMedia](docs/Model/ProjectCreateRequestOwnedMedia.md)
- [ProjectCreateResponse](docs/Model/ProjectCreateResponse.md)
- [ProjectCreateResponseCollectionsInner](docs/Model/ProjectCreateResponseCollectionsInner.md)
- [ProjectCreateResponseCompetitors](docs/Model/ProjectCreateResponseCompetitors.md)
- [ProjectCreateResponseEmailSubscription](docs/Model/ProjectCreateResponseEmailSubscription.md)
- [ProjectCreateResponseLimits](docs/Model/ProjectCreateResponseLimits.md)
- [ProjectCreateResponsePrompts](docs/Model/ProjectCreateResponsePrompts.md)
- [ProjectCreateResponseSameDomainProjectsInner](docs/Model/ProjectCreateResponseSameDomainProjectsInner.md)
- [ProjectDeleteResponse](docs/Model/ProjectDeleteResponse.md)
- [ProjectDetails](docs/Model/ProjectDetails.md)
- [ProjectDetailsAllOfAgentTraffic](docs/Model/ProjectDetailsAllOfAgentTraffic.md)
- [ProjectDetailsAllOfAiTraffic](docs/Model/ProjectDetailsAllOfAiTraffic.md)
- [ProjectDetailsAllOfBingWebmaster](docs/Model/ProjectDetailsAllOfBingWebmaster.md)
- [ProjectDetailsAllOfBingWebmasterSites](docs/Model/ProjectDetailsAllOfBingWebmasterSites.md)
- [ProjectDetailsAllOfDataCoverage](docs/Model/ProjectDetailsAllOfDataCoverage.md)
- [ProjectDetailsAllOfPitchRun](docs/Model/ProjectDetailsAllOfPitchRun.md)
- [ProjectDetailsAllOfSearchConsole](docs/Model/ProjectDetailsAllOfSearchConsole.md)
- [ProjectDetailsAllOfStats](docs/Model/ProjectDetailsAllOfStats.md)
- [ProjectDetailsAllOfStatsPromptsByBrandKind](docs/Model/ProjectDetailsAllOfStatsPromptsByBrandKind.md)
- [ProjectDraftRecord](docs/Model/ProjectDraftRecord.md)
- [ProjectDraftRecordCompetitorsInner](docs/Model/ProjectDraftRecordCompetitorsInner.md)
- [ProjectDraftRecordOwnedMedia](docs/Model/ProjectDraftRecordOwnedMedia.md)
- [ProjectDraftResponse](docs/Model/ProjectDraftResponse.md)
- [ProjectDraftResponseLimits](docs/Model/ProjectDraftResponseLimits.md)
- [ProjectDraftSuggestions](docs/Model/ProjectDraftSuggestions.md)
- [ProjectDraftSuggestionsCompetitorsInner](docs/Model/ProjectDraftSuggestionsCompetitorsInner.md)
- [ProjectDraftSuggestionsDetails](docs/Model/ProjectDraftSuggestionsDetails.md)
- [ProjectProfile](docs/Model/ProjectProfile.md)
- [ProjectUpdateResponse](docs/Model/ProjectUpdateResponse.md)
- [PromptCategorization](docs/Model/PromptCategorization.md)
- [PromptCategorizationResponse](docs/Model/PromptCategorizationResponse.md)
- [PromptDeleteResponse](docs/Model/PromptDeleteResponse.md)
- [PromptExecutionRecord](docs/Model/PromptExecutionRecord.md)
- [PromptExecutionsResponse](docs/Model/PromptExecutionsResponse.md)
- [PromptGenerationRequest](docs/Model/PromptGenerationRequest.md)
- [PromptGenerationResponse](docs/Model/PromptGenerationResponse.md)
- [PromptGenerationResponseError](docs/Model/PromptGenerationResponseError.md)
- [PromptGenerationResponseParams](docs/Model/PromptGenerationResponseParams.md)
- [PromptRecord](docs/Model/PromptRecord.md)
- [PromptSummaryResponse](docs/Model/PromptSummaryResponse.md)
- [PromptSummaryRow](docs/Model/PromptSummaryRow.md)
- [PromptTagsAssignResponse](docs/Model/PromptTagsAssignResponse.md)
- [PromptTagsRemoveResponse](docs/Model/PromptTagsRemoveResponse.md)
- [PromptsCreateRequest](docs/Model/PromptsCreateRequest.md)
- [PromptsCreateResponse](docs/Model/PromptsCreateResponse.md)
- [PromptsCreateResponseDataInner](docs/Model/PromptsCreateResponseDataInner.md)
- [PromptsImportRequest](docs/Model/PromptsImportRequest.md)
- [PromptsImportRequestRowsInner](docs/Model/PromptsImportRequestRowsInner.md)
- [PromptsImportResponse](docs/Model/PromptsImportResponse.md)
- [PromptsImportResponseRowErrorsInner](docs/Model/PromptsImportResponseRowErrorsInner.md)
- [PromptsResponse](docs/Model/PromptsResponse.md)
- [QueryFanOutRow](docs/Model/QueryFanOutRow.md)
- [QueryFanOutsResponse](docs/Model/QueryFanOutsResponse.md)
- [QuerySearchConsoleRequest](docs/Model/QuerySearchConsoleRequest.md)
- [QuerySiteCrawlUrls200Response](docs/Model/QuerySiteCrawlUrls200Response.md)
- [QuerySiteCrawlUrlsRequest](docs/Model/QuerySiteCrawlUrlsRequest.md)
- [QueryWebAnalyticsRequest](docs/Model/QueryWebAnalyticsRequest.md)
- [RecommendationDetailResponse](docs/Model/RecommendationDetailResponse.md)
- [RecommendationDetailResponseItemCounts](docs/Model/RecommendationDetailResponseItemCounts.md)
- [RecommendationDetailResponseSummary](docs/Model/RecommendationDetailResponseSummary.md)
- [RecommendationItem](docs/Model/RecommendationItem.md)
- [RecommendationItemUpdateResponse](docs/Model/RecommendationItemUpdateResponse.md)
- [RecommendationLaunchResponse](docs/Model/RecommendationLaunchResponse.md)
- [RecommendationLaunchResponseRecommendation](docs/Model/RecommendationLaunchResponseRecommendation.md)
- [RecommendationSummary](docs/Model/RecommendationSummary.md)
- [RecommendationsResponse](docs/Model/RecommendationsResponse.md)
- [RedditAuthorBrand](docs/Model/RedditAuthorBrand.md)
- [RedditBrandShare](docs/Model/RedditBrandShare.md)
- [RedditPositionShare](docs/Model/RedditPositionShare.md)
- [RedditResponse](docs/Model/RedditResponse.md)
- [RedditRow](docs/Model/RedditRow.md)
- [RedditSubredditActivityPeriod](docs/Model/RedditSubredditActivityPeriod.md)
- [RemovePromptTagsRequest](docs/Model/RemovePromptTagsRequest.md)
- [RemoveTeamMember200Response](docs/Model/RemoveTeamMember200Response.md)
- [ReputationReportCreateResponse](docs/Model/ReputationReportCreateResponse.md)
- [ReputationReportScoresResponse](docs/Model/ReputationReportScoresResponse.md)
- [ReputationReportSummary](docs/Model/ReputationReportSummary.md)
- [ReputationReportsResponse](docs/Model/ReputationReportsResponse.md)
- [RevokeApiKey200Response](docs/Model/RevokeApiKey200Response.md)
- [RevokeTeamInvitation200Response](docs/Model/RevokeTeamInvitation200Response.md)
- [RunSiteCrawlExtractions200Response](docs/Model/RunSiteCrawlExtractions200Response.md)
- [RunSiteCrawlExtractionsRequest](docs/Model/RunSiteCrawlExtractionsRequest.md)
- [SampleWebhookPayloads200Response](docs/Model/SampleWebhookPayloads200Response.md)
- [SampleWebhookPayloads200ResponseDataInner](docs/Model/SampleWebhookPayloads200ResponseDataInner.md)
- [SearchConsoleAiComparisonPageRow](docs/Model/SearchConsoleAiComparisonPageRow.md)
- [SearchConsoleAiComparisonResponse](docs/Model/SearchConsoleAiComparisonResponse.md)
- [SearchConsoleAiComparisonResponsePageCoverage](docs/Model/SearchConsoleAiComparisonResponsePageCoverage.md)
- [SearchConsoleAiComparisonResponsePrevious](docs/Model/SearchConsoleAiComparisonResponsePrevious.md)
- [SearchConsoleAiComparisonResponsePreviousDeltas](docs/Model/SearchConsoleAiComparisonResponsePreviousDeltas.md)
- [SearchConsoleAiComparisonResponseTotals](docs/Model/SearchConsoleAiComparisonResponseTotals.md)
- [SearchConsoleAiComparisonSection](docs/Model/SearchConsoleAiComparisonSection.md)
- [SearchConsoleAiComparisonSlice](docs/Model/SearchConsoleAiComparisonSlice.md)
- [SearchConsoleAiMetrics](docs/Model/SearchConsoleAiMetrics.md)
- [SearchConsoleAiShare](docs/Model/SearchConsoleAiShare.md)
- [SearchConsoleAiVisibilityGapsResponse](docs/Model/SearchConsoleAiVisibilityGapsResponse.md)
- [SearchConsoleAiVisibilityGapsResponseDataInner](docs/Model/SearchConsoleAiVisibilityGapsResponseDataInner.md)
- [SearchConsoleBingComparisonResponse](docs/Model/SearchConsoleBingComparisonResponse.md)
- [SearchConsoleBingComparisonResponseCounts](docs/Model/SearchConsoleBingComparisonResponseCounts.md)
- [SearchConsoleBingComparisonResponseDataInner](docs/Model/SearchConsoleBingComparisonResponseDataInner.md)
- [SearchConsoleBingComparisonResponseLeads](docs/Model/SearchConsoleBingComparisonResponseLeads.md)
- [SearchConsoleBrandSplitResponse](docs/Model/SearchConsoleBrandSplitResponse.md)
- [SearchConsoleBrandSplitResponseUnclassified](docs/Model/SearchConsoleBrandSplitResponseUnclassified.md)
- [SearchConsoleCannibalizationResponse](docs/Model/SearchConsoleCannibalizationResponse.md)
- [SearchConsoleCannibalizationResponseDataInner](docs/Model/SearchConsoleCannibalizationResponseDataInner.md)
- [SearchConsoleCannibalizationResponseDataInnerPagesInner](docs/Model/SearchConsoleCannibalizationResponseDataInnerPagesInner.md)
- [SearchConsoleDecayResponse](docs/Model/SearchConsoleDecayResponse.md)
- [SearchConsoleDecayResponseDataInner](docs/Model/SearchConsoleDecayResponseDataInner.md)
- [SearchConsoleExcludedProperty](docs/Model/SearchConsoleExcludedProperty.md)
- [SearchConsoleFiltersInner](docs/Model/SearchConsoleFiltersInner.md)
- [SearchConsoleListResponse](docs/Model/SearchConsoleListResponse.md)
- [SearchConsoleListResponseDataInner](docs/Model/SearchConsoleListResponseDataInner.md)
- [SearchConsoleMetrics](docs/Model/SearchConsoleMetrics.md)
- [SearchConsoleOpportunitiesResponse](docs/Model/SearchConsoleOpportunitiesResponse.md)
- [SearchConsoleOpportunitiesResponseDataInner](docs/Model/SearchConsoleOpportunitiesResponseDataInner.md)
- [SearchConsolePropertiesResponse](docs/Model/SearchConsolePropertiesResponse.md)
- [SearchConsolePropertiesResponseDataInner](docs/Model/SearchConsolePropertiesResponseDataInner.md)
- [SearchConsoleProperty](docs/Model/SearchConsoleProperty.md)
- [SearchConsolePropertyError](docs/Model/SearchConsolePropertyError.md)
- [SearchConsoleQueryResponse](docs/Model/SearchConsoleQueryResponse.md)
- [SearchConsoleQueryResponseColumnsInner](docs/Model/SearchConsoleQueryResponseColumnsInner.md)
- [SearchConsoleQueryResponseMetadata](docs/Model/SearchConsoleQueryResponseMetadata.md)
- [SearchConsoleQueryResponseProperty](docs/Model/SearchConsoleQueryResponseProperty.md)
- [SearchConsoleQueryResponseRowsInner](docs/Model/SearchConsoleQueryResponseRowsInner.md)
- [SearchConsoleRowsResponse](docs/Model/SearchConsoleRowsResponse.md)
- [SearchConsoleRowsResponseDataInner](docs/Model/SearchConsoleRowsResponseDataInner.md)
- [SearchConsoleSchemaResponse](docs/Model/SearchConsoleSchemaResponse.md)
- [SearchConsoleSchemaResponseExamplesInner](docs/Model/SearchConsoleSchemaResponseExamplesInner.md)
- [SearchConsoleSchemaResponsePropertiesInner](docs/Model/SearchConsoleSchemaResponsePropertiesInner.md)
- [SearchConsoleSummaryResponse](docs/Model/SearchConsoleSummaryResponse.md)
- [SearchConsoleSummaryResponseBreakdownInner](docs/Model/SearchConsoleSummaryResponseBreakdownInner.md)
- [SearchConsoleTimeseriesResponse](docs/Model/SearchConsoleTimeseriesResponse.md)
- [SearchConsoleTimeseriesResponseDataInner](docs/Model/SearchConsoleTimeseriesResponseDataInner.md)
- [SendCustomReportRequest](docs/Model/SendCustomReportRequest.md)
- [SentimentBreakdownBrand](docs/Model/SentimentBreakdownBrand.md)
- [SentimentBreakdownCounts](docs/Model/SentimentBreakdownCounts.md)
- [SentimentBreakdownEnvelope](docs/Model/SentimentBreakdownEnvelope.md)
- [SentimentCategoriesResponse](docs/Model/SentimentCategoriesResponse.md)
- [SentimentCategory](docs/Model/SentimentCategory.md)
- [SentimentRecord](docs/Model/SentimentRecord.md)
- [SentimentTagRow](docs/Model/SentimentTagRow.md)
- [SentimentTagsResponse](docs/Model/SentimentTagsResponse.md)
- [SentimentTopicRow](docs/Model/SentimentTopicRow.md)
- [SentimentTopicsResponse](docs/Model/SentimentTopicsResponse.md)
- [SentimentsResponse](docs/Model/SentimentsResponse.md)
- [ShoppingResponse](docs/Model/ShoppingResponse.md)
- [ShoppingRow](docs/Model/ShoppingRow.md)
- [ShoppingTotals](docs/Model/ShoppingTotals.md)
- [SourceRecord](docs/Model/SourceRecord.md)
- [SourcesResponse](docs/Model/SourcesResponse.md)
- [SovResponse](docs/Model/SovResponse.md)
- [SovResponseBreakdownInner](docs/Model/SovResponseBreakdownInner.md)
- [SovResponseCurrentInner](docs/Model/SovResponseCurrentInner.md)
- [SovResponseOthersInner](docs/Model/SovResponseOthersInner.md)
- [SovResponseOverTimeInner](docs/Model/SovResponseOverTimeInner.md)
- [SovResponsePeriodsInner](docs/Model/SovResponsePeriodsInner.md)
- [SovResponseSample](docs/Model/SovResponseSample.md)
- [StartSiteCrawl200Response](docs/Model/StartSiteCrawl200Response.md)
- [StartSiteCrawl201Response](docs/Model/StartSiteCrawl201Response.md)
- [StartSiteCrawlRequest](docs/Model/StartSiteCrawlRequest.md)
- [StoreConnectionResponse](docs/Model/StoreConnectionResponse.md)
- [StoreConnectionResponseAccount](docs/Model/StoreConnectionResponseAccount.md)
- [StoreConnectionResponseCandidatesInner](docs/Model/StoreConnectionResponseCandidatesInner.md)
- [StoreConnectionResponseProject](docs/Model/StoreConnectionResponseProject.md)
- [StudiesResponse](docs/Model/StudiesResponse.md)
- [StudyReportScoresResponse](docs/Model/StudyReportScoresResponse.md)
- [StudyResponse](docs/Model/StudyResponse.md)
- [StudySummary](docs/Model/StudySummary.md)
- [SuggestedPrompt](docs/Model/SuggestedPrompt.md)
- [SuggestedPromptIdsRequest](docs/Model/SuggestedPromptIdsRequest.md)
- [SuggestedPromptsAcceptRequest](docs/Model/SuggestedPromptsAcceptRequest.md)
- [SuggestedPromptsAcceptResponse](docs/Model/SuggestedPromptsAcceptResponse.md)
- [SuggestedPromptsAcceptResponseAcceptedInner](docs/Model/SuggestedPromptsAcceptResponseAcceptedInner.md)
- [SuggestedPromptsRejectResponse](docs/Model/SuggestedPromptsRejectResponse.md)
- [SuggestedPromptsResponse](docs/Model/SuggestedPromptsResponse.md)
- [SummaryResponse](docs/Model/SummaryResponse.md)
- [SummaryResponseAllOfPositionDistribution](docs/Model/SummaryResponseAllOfPositionDistribution.md)
- [SummaryResponseAllOfSummaryValueInner](docs/Model/SummaryResponseAllOfSummaryValueInner.md)
- [TagRef](docs/Model/TagRef.md)
- [TeamAccountRole](docs/Model/TeamAccountRole.md)
- [TeamInvitation](docs/Model/TeamInvitation.md)
- [TeamMember](docs/Model/TeamMember.md)
- [TechnicalGeoReportContentRevertRequest](docs/Model/TechnicalGeoReportContentRevertRequest.md)
- [TechnicalGeoReportContentUpdateRequest](docs/Model/TechnicalGeoReportContentUpdateRequest.md)
- [TechnicalGeoReportContentUpdateRequestEdits](docs/Model/TechnicalGeoReportContentUpdateRequestEdits.md)
- [TechnicalGeoReportContentUpdateResponse](docs/Model/TechnicalGeoReportContentUpdateResponse.md)
- [TechnicalGeoReportResponse](docs/Model/TechnicalGeoReportResponse.md)
- [TechnicalGeoReportSummary](docs/Model/TechnicalGeoReportSummary.md)
- [TechnicalGeoReportsCreateResponse](docs/Model/TechnicalGeoReportsCreateResponse.md)
- [TechnicalGeoReportsCreateResponseFailedReportsInner](docs/Model/TechnicalGeoReportsCreateResponseFailedReportsInner.md)
- [TechnicalGeoReportsResponse](docs/Model/TechnicalGeoReportsResponse.md)
- [TimeseriesPoint](docs/Model/TimeseriesPoint.md)
- [TimeseriesResponse](docs/Model/TimeseriesResponse.md)
- [TimeseriesSeries](docs/Model/TimeseriesSeries.md)
- [TopSourcesResponse](docs/Model/TopSourcesResponse.md)
- [TopSourcesResponseDataInner](docs/Model/TopSourcesResponseDataInner.md)
- [TrackingLocation](docs/Model/TrackingLocation.md)
- [TrackingLocationCandidate](docs/Model/TrackingLocationCandidate.md)
- [TrackingLocationListItem](docs/Model/TrackingLocationListItem.md)
- [TrustpilotReplies](docs/Model/TrustpilotReplies.md)
- [UpdateAnnotationRequest](docs/Model/UpdateAnnotationRequest.md)
- [UpdateCollectionRequest](docs/Model/UpdateCollectionRequest.md)
- [UpdateCompetitorRequest](docs/Model/UpdateCompetitorRequest.md)
- [UpdateOwnedMediaProfilesRequest](docs/Model/UpdateOwnedMediaProfilesRequest.md)
- [UpdateProjectDraftRequest](docs/Model/UpdateProjectDraftRequest.md)
- [UpdateProjectDraftRequestOwnedMedia](docs/Model/UpdateProjectDraftRequestOwnedMedia.md)
- [UpdateProjectRequest](docs/Model/UpdateProjectRequest.md)
- [UpdatePromptRequest](docs/Model/UpdatePromptRequest.md)
- [UpdateRecommendationItemRequest](docs/Model/UpdateRecommendationItemRequest.md)
- [UrlList](docs/Model/UrlList.md)
- [UrlListCreateRequest](docs/Model/UrlListCreateRequest.md)
- [UrlListCreateResponse](docs/Model/UrlListCreateResponse.md)
- [UrlListDeleteResponse](docs/Model/UrlListDeleteResponse.md)
- [UrlListDetailResponse](docs/Model/UrlListDetailResponse.md)
- [UrlListEntriesAddRequest](docs/Model/UrlListEntriesAddRequest.md)
- [UrlListEntriesAddResponse](docs/Model/UrlListEntriesAddResponse.md)
- [UrlListEntriesRemoveRequest](docs/Model/UrlListEntriesRemoveRequest.md)
- [UrlListEntriesRemoveResponse](docs/Model/UrlListEntriesRemoveResponse.md)
- [UrlListEntry](docs/Model/UrlListEntry.md)
- [UrlListEntryInput](docs/Model/UrlListEntryInput.md)
- [UrlListFilters](docs/Model/UrlListFilters.md)
- [UrlListInvalidEntry](docs/Model/UrlListInvalidEntry.md)
- [UrlListStatusCounts](docs/Model/UrlListStatusCounts.md)
- [UrlListSummary](docs/Model/UrlListSummary.md)
- [UrlListUpdateRequest](docs/Model/UrlListUpdateRequest.md)
- [UrlListUpdateResponse](docs/Model/UrlListUpdateResponse.md)
- [UrlListWithCounts](docs/Model/UrlListWithCounts.md)
- [UrlListWithStats](docs/Model/UrlListWithStats.md)
- [UrlListsResponse](docs/Model/UrlListsResponse.md)
- [UrlSegmentationCondition](docs/Model/UrlSegmentationCondition.md)
- [UrlSegmentationCreateRequest](docs/Model/UrlSegmentationCreateRequest.md)
- [UrlSegmentationDeleteResponse](docs/Model/UrlSegmentationDeleteResponse.md)
- [UrlSegmentationDimension](docs/Model/UrlSegmentationDimension.md)
- [UrlSegmentationLimits](docs/Model/UrlSegmentationLimits.md)
- [UrlSegmentationMutationResponse](docs/Model/UrlSegmentationMutationResponse.md)
- [UrlSegmentationPreviewRequest](docs/Model/UrlSegmentationPreviewRequest.md)
- [UrlSegmentationPreviewResponse](docs/Model/UrlSegmentationPreviewResponse.md)
- [UrlSegmentationPreviewSegment](docs/Model/UrlSegmentationPreviewSegment.md)
- [UrlSegmentationRule](docs/Model/UrlSegmentationRule.md)
- [UrlSegmentationSampleUrl](docs/Model/UrlSegmentationSampleUrl.md)
- [UrlSegmentationSuggestedAddition](docs/Model/UrlSegmentationSuggestedAddition.md)
- [UrlSegmentationUpdateRequest](docs/Model/UrlSegmentationUpdateRequest.md)
- [UrlSegmentationsListResponse](docs/Model/UrlSegmentationsListResponse.md)
- [WebAnalyticsQueryResponse](docs/Model/WebAnalyticsQueryResponse.md)
- [WebAnalyticsQueryResponseColumnsInner](docs/Model/WebAnalyticsQueryResponseColumnsInner.md)
- [WebAnalyticsSchemaResponse](docs/Model/WebAnalyticsSchemaResponse.md)

## Authorization

Authentication schemes defined for the API:
### BearerAuth

- **Type**: Bearer authentication

## Tests

To run the tests, use:

```bash
composer install
vendor/bin/phpunit
```

## Author

info@llmpulse.ai

## About this package

This PHP package is automatically generated by the [OpenAPI Generator](https://openapi-generator.tech) project:

- API version: `1.134.0`
    - Generator version: `7.24.0`
- Build package: `org.openapitools.codegen.languages.PhpClientCodegen`
