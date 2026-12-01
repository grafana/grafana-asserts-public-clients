# \ModelRulePreviewControllerAPI

All URIs are relative to *http://localhost:8030*

Method | HTTP request | Description
------------- | ------------- | -------------
[**PreviewModelRules**](ModelRulePreviewControllerAPI.md#PreviewModelRules) | **Post** /asserts/api-server/v1/config/model-rules/preview | Preview draft entity discovery without writing



## PreviewModelRules

> ModelRulePreviewResponseDto PreviewModelRules(ctx).ModelRulePreviewRequestDto(modelRulePreviewRequestDto).XScopeOrgID(xScopeOrgID).Execute()

Preview draft entity discovery without writing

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
	modelRulePreviewRequestDto := *openapiclient.NewModelRulePreviewRequestDto() // ModelRulePreviewRequestDto | 
	xScopeOrgID := "2944" // string | Grafana Tenant/Stack ID (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ModelRulePreviewControllerAPI.PreviewModelRules(context.Background()).ModelRulePreviewRequestDto(modelRulePreviewRequestDto).XScopeOrgID(xScopeOrgID).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ModelRulePreviewControllerAPI.PreviewModelRules``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `PreviewModelRules`: ModelRulePreviewResponseDto
	fmt.Fprintf(os.Stdout, "Response from `ModelRulePreviewControllerAPI.PreviewModelRules`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiPreviewModelRulesRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **modelRulePreviewRequestDto** | [**ModelRulePreviewRequestDto**](ModelRulePreviewRequestDto.md) |  | 
 **xScopeOrgID** | **string** | Grafana Tenant/Stack ID | 

### Return type

[**ModelRulePreviewResponseDto**](ModelRulePreviewResponseDto.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: application/json, application/x-yaml, application/x-yml
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

