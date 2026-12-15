# \AdaptiveTracesConfigControllerAPI

All URIs are relative to *http://localhost:8030*

Method | HTTP request | Description
------------- | ------------- | -------------
[**ReconnectAdaptiveTraces**](AdaptiveTracesConfigControllerAPI.md#ReconnectAdaptiveTraces) | **Post** /asserts/api-server/v1/config/adaptive-traces/reconnect | 



## ReconnectAdaptiveTraces

> ReconnectAdaptiveTraces(ctx).Cleanup(cleanup).XScopeOrgID(xScopeOrgID).Execute()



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
	cleanup := true // bool |  (optional) (default to false)
	xScopeOrgID := "2944" // string | Grafana Tenant/Stack ID (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	r, err := apiClient.AdaptiveTracesConfigControllerAPI.ReconnectAdaptiveTraces(context.Background()).Cleanup(cleanup).XScopeOrgID(xScopeOrgID).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `AdaptiveTracesConfigControllerAPI.ReconnectAdaptiveTraces``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiReconnectAdaptiveTracesRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **cleanup** | **bool** |  | [default to false]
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

