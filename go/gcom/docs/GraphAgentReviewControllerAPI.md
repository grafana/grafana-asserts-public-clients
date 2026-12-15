# \GraphAgentReviewControllerAPI

All URIs are relative to *http://localhost:8030*

Method | HTTP request | Description
------------- | ------------- | -------------
[**ClaimSchedule**](GraphAgentReviewControllerAPI.md#ClaimSchedule) | **Post** /asserts/api-server/v1/config/graph-agent-reviews/scans/{agentId}/schedule-claim | 
[**Complete**](GraphAgentReviewControllerAPI.md#Complete) | **Post** /asserts/api-server/v1/config/graph-agent-reviews/{id}/completion | 
[**Decide**](GraphAgentReviewControllerAPI.md#Decide) | **Post** /asserts/api-server/v1/config/graph-agent-reviews/{id}/decision | 
[**Impact**](GraphAgentReviewControllerAPI.md#Impact) | **Post** /asserts/api-server/v1/config/graph-agent-reviews/{id}/impact | 
[**List1**](GraphAgentReviewControllerAPI.md#List1) | **Get** /asserts/api-server/v1/config/graph-agent-reviews | 
[**Progress**](GraphAgentReviewControllerAPI.md#Progress) | **Post** /asserts/api-server/v1/config/graph-agent-reviews/scans/{agentId}/progress | 
[**Publish**](GraphAgentReviewControllerAPI.md#Publish) | **Post** /asserts/api-server/v1/config/graph-agent-reviews | 
[**Revert**](GraphAgentReviewControllerAPI.md#Revert) | **Post** /asserts/api-server/v1/config/graph-agent-reviews/{id}/revert | 
[**Scans**](GraphAgentReviewControllerAPI.md#Scans) | **Get** /asserts/api-server/v1/config/graph-agent-reviews/scans | 
[**Schedule**](GraphAgentReviewControllerAPI.md#Schedule) | **Post** /asserts/api-server/v1/config/graph-agent-reviews/scans/{agentId}/schedule | 
[**Start**](GraphAgentReviewControllerAPI.md#Start) | **Post** /asserts/api-server/v1/config/graph-agent-reviews/scans/{agentId} | 



## ClaimSchedule

> GraphAgentScanDto ClaimSchedule(ctx, agentId).XScopeOrgID(xScopeOrgID).Execute()



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/grafana/grafana-asserts-public-clients/go/gcom"
)

func main() {
	agentId := "agentId_example" // string | 
	xScopeOrgID := "2944" // string | Grafana Tenant/Stack ID (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.GraphAgentReviewControllerAPI.ClaimSchedule(context.Background(), agentId).XScopeOrgID(xScopeOrgID).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `GraphAgentReviewControllerAPI.ClaimSchedule``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ClaimSchedule`: GraphAgentScanDto
	fmt.Fprintf(os.Stdout, "Response from `GraphAgentReviewControllerAPI.ClaimSchedule`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**agentId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiClaimScheduleRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **xScopeOrgID** | **string** | Grafana Tenant/Stack ID | 

### Return type

[**GraphAgentScanDto**](GraphAgentScanDto.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## Complete

> GraphAgentReviewDto Complete(ctx, id).CompletionDto(completionDto).XScopeOrgID(xScopeOrgID).Execute()



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/grafana/grafana-asserts-public-clients/go/gcom"
)

func main() {
	id := "id_example" // string | 
	completionDto := *openapiclient.NewCompletionDto() // CompletionDto | 
	xScopeOrgID := "2944" // string | Grafana Tenant/Stack ID (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.GraphAgentReviewControllerAPI.Complete(context.Background(), id).CompletionDto(completionDto).XScopeOrgID(xScopeOrgID).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `GraphAgentReviewControllerAPI.Complete``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `Complete`: GraphAgentReviewDto
	fmt.Fprintf(os.Stdout, "Response from `GraphAgentReviewControllerAPI.Complete`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiCompleteRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **completionDto** | [**CompletionDto**](CompletionDto.md) |  | 
 **xScopeOrgID** | **string** | Grafana Tenant/Stack ID | 

### Return type

[**GraphAgentReviewDto**](GraphAgentReviewDto.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## Decide

> ClaimDto Decide(ctx, id).DecisionDto(decisionDto).XScopeOrgID(xScopeOrgID).Execute()



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/grafana/grafana-asserts-public-clients/go/gcom"
)

func main() {
	id := "id_example" // string | 
	decisionDto := *openapiclient.NewDecisionDto() // DecisionDto | 
	xScopeOrgID := "2944" // string | Grafana Tenant/Stack ID (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.GraphAgentReviewControllerAPI.Decide(context.Background(), id).DecisionDto(decisionDto).XScopeOrgID(xScopeOrgID).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `GraphAgentReviewControllerAPI.Decide``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `Decide`: ClaimDto
	fmt.Fprintf(os.Stdout, "Response from `GraphAgentReviewControllerAPI.Decide`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiDecideRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **decisionDto** | [**DecisionDto**](DecisionDto.md) |  | 
 **xScopeOrgID** | **string** | Grafana Tenant/Stack ID | 

### Return type

[**ClaimDto**](ClaimDto.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## Impact

> GraphAgentReviewDto Impact(ctx, id).XScopeOrgID(xScopeOrgID).Execute()



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/grafana/grafana-asserts-public-clients/go/gcom"
)

func main() {
	id := "id_example" // string | 
	xScopeOrgID := "2944" // string | Grafana Tenant/Stack ID (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.GraphAgentReviewControllerAPI.Impact(context.Background(), id).XScopeOrgID(xScopeOrgID).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `GraphAgentReviewControllerAPI.Impact``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `Impact`: GraphAgentReviewDto
	fmt.Fprintf(os.Stdout, "Response from `GraphAgentReviewControllerAPI.Impact`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiImpactRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **xScopeOrgID** | **string** | Grafana Tenant/Stack ID | 

### Return type

[**GraphAgentReviewDto**](GraphAgentReviewDto.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## List1

> []GraphAgentReviewDto List1(ctx).XScopeOrgID(xScopeOrgID).Execute()



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/grafana/grafana-asserts-public-clients/go/gcom"
)

func main() {
	xScopeOrgID := "2944" // string | Grafana Tenant/Stack ID (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.GraphAgentReviewControllerAPI.List1(context.Background()).XScopeOrgID(xScopeOrgID).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `GraphAgentReviewControllerAPI.List1``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `List1`: []GraphAgentReviewDto
	fmt.Fprintf(os.Stdout, "Response from `GraphAgentReviewControllerAPI.List1`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiList1Request struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **xScopeOrgID** | **string** | Grafana Tenant/Stack ID | 

### Return type

[**[]GraphAgentReviewDto**](GraphAgentReviewDto.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## Progress

> GraphAgentScanDto Progress(ctx, agentId).ScanProgressDto(scanProgressDto).XScopeOrgID(xScopeOrgID).Execute()



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/grafana/grafana-asserts-public-clients/go/gcom"
)

func main() {
	agentId := "agentId_example" // string | 
	scanProgressDto := *openapiclient.NewScanProgressDto() // ScanProgressDto | 
	xScopeOrgID := "2944" // string | Grafana Tenant/Stack ID (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.GraphAgentReviewControllerAPI.Progress(context.Background(), agentId).ScanProgressDto(scanProgressDto).XScopeOrgID(xScopeOrgID).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `GraphAgentReviewControllerAPI.Progress``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `Progress`: GraphAgentScanDto
	fmt.Fprintf(os.Stdout, "Response from `GraphAgentReviewControllerAPI.Progress`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**agentId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiProgressRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **scanProgressDto** | [**ScanProgressDto**](ScanProgressDto.md) |  | 
 **xScopeOrgID** | **string** | Grafana Tenant/Stack ID | 

### Return type

[**GraphAgentScanDto**](GraphAgentScanDto.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## Publish

> []GraphAgentReviewDto Publish(ctx).DiscoveryReport(discoveryReport).XGraphAgentScan(xGraphAgentScan).XScopeOrgID(xScopeOrgID).Execute()



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
    "time"
	openapiclient "github.com/grafana/grafana-asserts-public-clients/go/gcom"
)

func main() {
	discoveryReport := *openapiclient.NewDiscoveryReport(openapiclient.GraphAgentDiscoveryVersion(1), openapiclient.GraphAgentDiscoveryAgentId("insights-tuning"), "Summary_example", []openapiclient.Proposal{*openapiclient.NewProposal("Title_example", "Namespace_example", map[string]string{"key": "Inner_example"}, "Reason_example", "CurrentBehavior_example", "ProposedBehavior_example", "Tradeoff_example", []openapiclient.ProposalEvidenceInner{*openapiclient.NewProposalEvidenceInner("DatasourceUid_example", "Query_example", time.Now(), "Result_example")}, *openapiclient.NewProposalAction("Kind_example"))}) // DiscoveryReport | 
	xGraphAgentScan := "xGraphAgentScan_example" // string |  (optional)
	xScopeOrgID := "2944" // string | Grafana Tenant/Stack ID (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.GraphAgentReviewControllerAPI.Publish(context.Background()).DiscoveryReport(discoveryReport).XGraphAgentScan(xGraphAgentScan).XScopeOrgID(xScopeOrgID).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `GraphAgentReviewControllerAPI.Publish``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `Publish`: []GraphAgentReviewDto
	fmt.Fprintf(os.Stdout, "Response from `GraphAgentReviewControllerAPI.Publish`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiPublishRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **discoveryReport** | [**DiscoveryReport**](DiscoveryReport.md) |  | 
 **xGraphAgentScan** | **string** |  | 
 **xScopeOrgID** | **string** | Grafana Tenant/Stack ID | 

### Return type

[**[]GraphAgentReviewDto**](GraphAgentReviewDto.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## Revert

> GraphAgentReviewDto Revert(ctx, id).XScopeOrgID(xScopeOrgID).Execute()



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/grafana/grafana-asserts-public-clients/go/gcom"
)

func main() {
	id := "id_example" // string | 
	xScopeOrgID := "2944" // string | Grafana Tenant/Stack ID (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.GraphAgentReviewControllerAPI.Revert(context.Background(), id).XScopeOrgID(xScopeOrgID).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `GraphAgentReviewControllerAPI.Revert``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `Revert`: GraphAgentReviewDto
	fmt.Fprintf(os.Stdout, "Response from `GraphAgentReviewControllerAPI.Revert`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiRevertRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **xScopeOrgID** | **string** | Grafana Tenant/Stack ID | 

### Return type

[**GraphAgentReviewDto**](GraphAgentReviewDto.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## Scans

> []GraphAgentScanDto Scans(ctx).XScopeOrgID(xScopeOrgID).Execute()



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/grafana/grafana-asserts-public-clients/go/gcom"
)

func main() {
	xScopeOrgID := "2944" // string | Grafana Tenant/Stack ID (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.GraphAgentReviewControllerAPI.Scans(context.Background()).XScopeOrgID(xScopeOrgID).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `GraphAgentReviewControllerAPI.Scans``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `Scans`: []GraphAgentScanDto
	fmt.Fprintf(os.Stdout, "Response from `GraphAgentReviewControllerAPI.Scans`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiScansRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **xScopeOrgID** | **string** | Grafana Tenant/Stack ID | 

### Return type

[**[]GraphAgentScanDto**](GraphAgentScanDto.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## Schedule

> GraphAgentScanDto Schedule(ctx, agentId).ScheduleReceiptDto(scheduleReceiptDto).XScopeOrgID(xScopeOrgID).Execute()



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/grafana/grafana-asserts-public-clients/go/gcom"
)

func main() {
	agentId := "agentId_example" // string | 
	scheduleReceiptDto := *openapiclient.NewScheduleReceiptDto() // ScheduleReceiptDto | 
	xScopeOrgID := "2944" // string | Grafana Tenant/Stack ID (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.GraphAgentReviewControllerAPI.Schedule(context.Background(), agentId).ScheduleReceiptDto(scheduleReceiptDto).XScopeOrgID(xScopeOrgID).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `GraphAgentReviewControllerAPI.Schedule``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `Schedule`: GraphAgentScanDto
	fmt.Fprintf(os.Stdout, "Response from `GraphAgentReviewControllerAPI.Schedule`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**agentId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiScheduleRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **scheduleReceiptDto** | [**ScheduleReceiptDto**](ScheduleReceiptDto.md) |  | 
 **xScopeOrgID** | **string** | Grafana Tenant/Stack ID | 

### Return type

[**GraphAgentScanDto**](GraphAgentScanDto.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## Start

> GraphAgentScanDto Start(ctx, agentId).XScopeOrgID(xScopeOrgID).Execute()



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/grafana/grafana-asserts-public-clients/go/gcom"
)

func main() {
	agentId := "agentId_example" // string | 
	xScopeOrgID := "2944" // string | Grafana Tenant/Stack ID (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.GraphAgentReviewControllerAPI.Start(context.Background(), agentId).XScopeOrgID(xScopeOrgID).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `GraphAgentReviewControllerAPI.Start``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `Start`: GraphAgentScanDto
	fmt.Fprintf(os.Stdout, "Response from `GraphAgentReviewControllerAPI.Start`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**agentId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiStartRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **xScopeOrgID** | **string** | Grafana Tenant/Stack ID | 

### Return type

[**GraphAgentScanDto**](GraphAgentScanDto.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

