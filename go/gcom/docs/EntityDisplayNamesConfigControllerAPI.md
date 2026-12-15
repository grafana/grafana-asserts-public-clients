# \EntityDisplayNamesConfigControllerAPI

All URIs are relative to *http://localhost:8030*

Method | HTTP request | Description
------------- | ------------- | -------------
[**DeleteEntityDisplayName**](EntityDisplayNamesConfigControllerAPI.md#DeleteEntityDisplayName) | **Delete** /asserts/api-server/v1/config/display/entity-names/{name} | 
[**GetEntityDisplayNames**](EntityDisplayNamesConfigControllerAPI.md#GetEntityDisplayNames) | **Get** /asserts/api-server/v1/config/display/entity-names | 
[**UpsertEntityDisplayNames**](EntityDisplayNamesConfigControllerAPI.md#UpsertEntityDisplayNames) | **Post** /asserts/api-server/v1/config/display/entity-names | 



## DeleteEntityDisplayName

> DeleteEntityDisplayName(ctx, name).XScopeOrgID(xScopeOrgID).Execute()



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
	name := "name_example" // string | 
	xScopeOrgID := "2944" // string | Grafana Tenant/Stack ID (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	r, err := apiClient.EntityDisplayNamesConfigControllerAPI.DeleteEntityDisplayName(context.Background(), name).XScopeOrgID(xScopeOrgID).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `EntityDisplayNamesConfigControllerAPI.DeleteEntityDisplayName``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**name** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiDeleteEntityDisplayNameRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **xScopeOrgID** | **string** | Grafana Tenant/Stack ID | 

### Return type

 (empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: Not defined

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetEntityDisplayNames

> EntityDisplayNamesConfigDto GetEntityDisplayNames(ctx).XScopeOrgID(xScopeOrgID).Execute()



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
	resp, r, err := apiClient.EntityDisplayNamesConfigControllerAPI.GetEntityDisplayNames(context.Background()).XScopeOrgID(xScopeOrgID).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `EntityDisplayNamesConfigControllerAPI.GetEntityDisplayNames``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetEntityDisplayNames`: EntityDisplayNamesConfigDto
	fmt.Fprintf(os.Stdout, "Response from `EntityDisplayNamesConfigControllerAPI.GetEntityDisplayNames`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiGetEntityDisplayNamesRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **xScopeOrgID** | **string** | Grafana Tenant/Stack ID | 

### Return type

[**EntityDisplayNamesConfigDto**](EntityDisplayNamesConfigDto.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## UpsertEntityDisplayNames

> UpsertEntityDisplayNames(ctx).XScopeOrgID(xScopeOrgID).EntityDisplayNamesConfigDto(entityDisplayNamesConfigDto).Execute()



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
	entityDisplayNamesConfigDto := *openapiclient.NewEntityDisplayNamesConfigDto() // EntityDisplayNamesConfigDto |  (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	r, err := apiClient.EntityDisplayNamesConfigControllerAPI.UpsertEntityDisplayNames(context.Background()).XScopeOrgID(xScopeOrgID).EntityDisplayNamesConfigDto(entityDisplayNamesConfigDto).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `EntityDisplayNamesConfigControllerAPI.UpsertEntityDisplayNames``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiUpsertEntityDisplayNamesRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **xScopeOrgID** | **string** | Grafana Tenant/Stack ID | 
 **entityDisplayNamesConfigDto** | [**EntityDisplayNamesConfigDto**](EntityDisplayNamesConfigDto.md) |  | 

### Return type

 (empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: Not defined

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

