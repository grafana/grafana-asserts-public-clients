# \KubernetesEventsAPI

All URIs are relative to *http://localhost:8030*

Method | HTTP request | Description
------------- | ------------- | -------------
[**GetAllEvents**](KubernetesEventsAPI.md#GetAllEvents) | **Get** /asserts/api-server/v1/events | Get all Kubernetes events
[**GetEntityEvents**](KubernetesEventsAPI.md#GetEntityEvents) | **Get** /asserts/api-server/v1/entity/events | Get Kubernetes events for an entity



## GetAllEvents

> []InfraEventDto GetAllEvents(ctx).Start(start).End(end).Limit(limit).XScopeOrgID(xScopeOrgID).Execute()

Get all Kubernetes events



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
	start := int64(789) // int64 | Start time (milliseconds since epoch)
	end := int64(789) // int64 | End time (milliseconds since epoch)
	limit := int32(56) // int32 | Maximum number of events to return (optional) (default to 100)
	xScopeOrgID := "2944" // string | Grafana Tenant/Stack ID (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.KubernetesEventsAPI.GetAllEvents(context.Background()).Start(start).End(end).Limit(limit).XScopeOrgID(xScopeOrgID).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `KubernetesEventsAPI.GetAllEvents``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetAllEvents`: []InfraEventDto
	fmt.Fprintf(os.Stdout, "Response from `KubernetesEventsAPI.GetAllEvents`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiGetAllEventsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **start** | **int64** | Start time (milliseconds since epoch) | 
 **end** | **int64** | End time (milliseconds since epoch) | 
 **limit** | **int32** | Maximum number of events to return | [default to 100]
 **xScopeOrgID** | **string** | Grafana Tenant/Stack ID | 

### Return type

[**[]InfraEventDto**](InfraEventDto.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetEntityEvents

> EntityEventsDto GetEntityEvents(ctx).EntityType(entityType).EntityName(entityName).Start(start).End(end).Namespace(namespace).Env(env).Site(site).Limit(limit).XScopeOrgID(xScopeOrgID).Execute()

Get Kubernetes events for an entity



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
	entityType := "entityType_example" // string | Entity type (e.g., Service, Pod)
	entityName := "entityName_example" // string | Entity name
	start := int64(789) // int64 | Start time (milliseconds since epoch)
	end := int64(789) // int64 | End time (milliseconds since epoch)
	namespace := "namespace_example" // string | Namespace (optional)
	env := "env_example" // string | Environment/cluster (optional)
	site := "site_example" // string | Site (optional)
	limit := int32(56) // int32 | Maximum number of events to return (optional) (default to 100)
	xScopeOrgID := "2944" // string | Grafana Tenant/Stack ID (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.KubernetesEventsAPI.GetEntityEvents(context.Background()).EntityType(entityType).EntityName(entityName).Start(start).End(end).Namespace(namespace).Env(env).Site(site).Limit(limit).XScopeOrgID(xScopeOrgID).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `KubernetesEventsAPI.GetEntityEvents``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetEntityEvents`: EntityEventsDto
	fmt.Fprintf(os.Stdout, "Response from `KubernetesEventsAPI.GetEntityEvents`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiGetEntityEventsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **entityType** | **string** | Entity type (e.g., Service, Pod) | 
 **entityName** | **string** | Entity name | 
 **start** | **int64** | Start time (milliseconds since epoch) | 
 **end** | **int64** | End time (milliseconds since epoch) | 
 **namespace** | **string** | Namespace | 
 **env** | **string** | Environment/cluster | 
 **site** | **string** | Site | 
 **limit** | **int32** | Maximum number of events to return | [default to 100]
 **xScopeOrgID** | **string** | Grafana Tenant/Stack ID | 

### Return type

[**EntityEventsDto**](EntityEventsDto.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

