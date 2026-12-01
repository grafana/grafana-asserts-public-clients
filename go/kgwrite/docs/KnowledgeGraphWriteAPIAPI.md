# \KnowledgeGraphWriteAPIAPI

All URIs are relative to *http://localhost:8030*

Method | HTTP request | Description
------------- | ------------- | -------------
[**DeleteEntity**](KnowledgeGraphWriteAPIAPI.md#DeleteEntity) | **Delete** /apis/kg.grafana.com/v1alpha1/namespaces/{namespace}/entities | Delete a custom entity
[**DeleteRelationship**](KnowledgeGraphWriteAPIAPI.md#DeleteRelationship) | **Delete** /apis/kg.grafana.com/v1alpha1/namespaces/{namespace}/relationships | Delete a custom relationship
[**PatchEntity**](KnowledgeGraphWriteAPIAPI.md#PatchEntity) | **Patch** /apis/kg.grafana.com/v1alpha1/namespaces/{namespace}/entities | Patch a custom entity
[**UpsertEntity**](KnowledgeGraphWriteAPIAPI.md#UpsertEntity) | **Post** /apis/kg.grafana.com/v1alpha1/namespaces/{namespace}/entities | Create or update a custom entity
[**UpsertRelationship**](KnowledgeGraphWriteAPIAPI.md#UpsertRelationship) | **Post** /apis/kg.grafana.com/v1alpha1/namespaces/{namespace}/relationships | Create or update a custom relationship
[**WriteGraph**](KnowledgeGraphWriteAPIAPI.md#WriteGraph) | **Post** /apis/kg.grafana.com/v1alpha1/namespaces/{namespace}/graph | Write a batch of custom entities and relationships



## DeleteEntity

> DeleteEntity(ctx, namespace).Domain(domain).Type_(type_).Name(name).Scope(scope).XScopeOrgID(xScopeOrgID).Execute()

Delete a custom entity



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/grafana/grafana-asserts-public-clients/go/kgwrite"
)

func main() {
	namespace := "namespace_example" // string | Tenant namespace, formatted as stacks-<stackId>
	domain := "domain_example" // string | 
	type_ := "type__example" // string | 
	name := "name_example" // string | 
	scope := map[string]string{"key": map[string]string{"key": "Inner_example"}} // map[string]string | Optional scope key/value pairs identifying the entity (scope[key]=value). (optional)
	xScopeOrgID := "2944" // string | Grafana Tenant/Stack ID (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	r, err := apiClient.KnowledgeGraphWriteAPIAPI.DeleteEntity(context.Background(), namespace).Domain(domain).Type_(type_).Name(name).Scope(scope).XScopeOrgID(xScopeOrgID).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `KnowledgeGraphWriteAPIAPI.DeleteEntity``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**namespace** | **string** | Tenant namespace, formatted as stacks-&lt;stackId&gt; | 

### Other Parameters

Other parameters are passed through a pointer to a apiDeleteEntityRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **domain** | **string** |  | 
 **type_** | **string** |  | 
 **name** | **string** |  | 
 **scope** | **map[string]map[string]string** | Optional scope key/value pairs identifying the entity (scope[key]&#x3D;value). | 
 **xScopeOrgID** | **string** | Grafana Tenant/Stack ID | 

### Return type

 (empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json, application/x-yml, application/x-yaml

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## DeleteRelationship

> DeleteRelationship(ctx, namespace).Type_(type_).FromDomain(fromDomain).FromType(fromType).FromName(fromName).ToDomain(toDomain).ToType(toType).ToName(toName).Domain(domain).FromScope(fromScope).ToScope(toScope).XScopeOrgID(xScopeOrgID).Execute()

Delete a custom relationship



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/grafana/grafana-asserts-public-clients/go/kgwrite"
)

func main() {
	namespace := "namespace_example" // string | Tenant namespace, formatted as stacks-<stackId>
	type_ := "type__example" // string | 
	fromDomain := "fromDomain_example" // string | 
	fromType := "fromType_example" // string | 
	fromName := "fromName_example" // string | 
	toDomain := "toDomain_example" // string | 
	toType := "toType_example" // string | 
	toName := "toName_example" // string | 
	domain := "domain_example" // string | Optional request domain. Ignored until owner-aware relationship matching is enabled. (optional)
	fromScope := map[string]string{"key": map[string]string{"key": "Inner_example"}} // map[string]string | Optional scope key/value pairs identifying the 'from' entity (from.scope[key]=value). (optional)
	toScope := map[string]string{"key": map[string]string{"key": "Inner_example"}} // map[string]string | Optional scope key/value pairs identifying the 'to' entity (to.scope[key]=value). (optional)
	xScopeOrgID := "2944" // string | Grafana Tenant/Stack ID (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	r, err := apiClient.KnowledgeGraphWriteAPIAPI.DeleteRelationship(context.Background(), namespace).Type_(type_).FromDomain(fromDomain).FromType(fromType).FromName(fromName).ToDomain(toDomain).ToType(toType).ToName(toName).Domain(domain).FromScope(fromScope).ToScope(toScope).XScopeOrgID(xScopeOrgID).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `KnowledgeGraphWriteAPIAPI.DeleteRelationship``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**namespace** | **string** | Tenant namespace, formatted as stacks-&lt;stackId&gt; | 

### Other Parameters

Other parameters are passed through a pointer to a apiDeleteRelationshipRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **type_** | **string** |  | 
 **fromDomain** | **string** |  | 
 **fromType** | **string** |  | 
 **fromName** | **string** |  | 
 **toDomain** | **string** |  | 
 **toType** | **string** |  | 
 **toName** | **string** |  | 
 **domain** | **string** | Optional request domain. Ignored until owner-aware relationship matching is enabled. | 
 **fromScope** | **map[string]map[string]string** | Optional scope key/value pairs identifying the &#39;from&#39; entity (from.scope[key]&#x3D;value). | 
 **toScope** | **map[string]map[string]string** | Optional scope key/value pairs identifying the &#39;to&#39; entity (to.scope[key]&#x3D;value). | 
 **xScopeOrgID** | **string** | Grafana Tenant/Stack ID | 

### Return type

 (empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json, application/x-yml, application/x-yaml

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## PatchEntity

> EntityWriteResponseDto PatchEntity(ctx, namespace).EntityPatchRequestDto(entityPatchRequestDto).AllowUndeclared(allowUndeclared).XScopeOrgID(xScopeOrgID).Execute()

Patch a custom entity



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/grafana/grafana-asserts-public-clients/go/kgwrite"
)

func main() {
	namespace := "namespace_example" // string | Tenant namespace, formatted as stacks-<stackId>; must match the request tenant
	entityPatchRequestDto := *openapiclient.NewEntityPatchRequestDto("Domain_example", "Type_example", "Name_example", map[string]KgPropertyValue{"key": openapiclient.KgPropertyValue{ArrayOfKgPropertyScalar: new([]KgPropertyScalar)}}) // EntityPatchRequestDto | 
	allowUndeclared := true // bool | Permit undeclared types, properties and scope keys. Declared constraints still apply. (optional) (default to false)
	xScopeOrgID := "2944" // string | Grafana Tenant/Stack ID (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.KnowledgeGraphWriteAPIAPI.PatchEntity(context.Background(), namespace).EntityPatchRequestDto(entityPatchRequestDto).AllowUndeclared(allowUndeclared).XScopeOrgID(xScopeOrgID).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `KnowledgeGraphWriteAPIAPI.PatchEntity``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `PatchEntity`: EntityWriteResponseDto
	fmt.Fprintf(os.Stdout, "Response from `KnowledgeGraphWriteAPIAPI.PatchEntity`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**namespace** | **string** | Tenant namespace, formatted as stacks-&lt;stackId&gt;; must match the request tenant | 

### Other Parameters

Other parameters are passed through a pointer to a apiPatchEntityRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **entityPatchRequestDto** | [**EntityPatchRequestDto**](EntityPatchRequestDto.md) |  | 
 **allowUndeclared** | **bool** | Permit undeclared types, properties and scope keys. Declared constraints still apply. | [default to false]
 **xScopeOrgID** | **string** | Grafana Tenant/Stack ID | 

### Return type

[**EntityWriteResponseDto**](EntityWriteResponseDto.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: application/json, application/x-yml, application/x-yaml
- **Accept**: application/json, application/x-yml, application/x-yaml

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## UpsertEntity

> EntityWriteResponseDto UpsertEntity(ctx, namespace).EntityWriteRequestDto(entityWriteRequestDto).AllowUndeclared(allowUndeclared).XScopeOrgID(xScopeOrgID).Execute()

Create or update a custom entity



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/grafana/grafana-asserts-public-clients/go/kgwrite"
)

func main() {
	namespace := "namespace_example" // string | Tenant namespace, formatted as stacks-<stackId>; must match the request tenant
	entityWriteRequestDto := *openapiclient.NewEntityWriteRequestDto("Domain_example", "Type_example", "Name_example", int64(-1)) // EntityWriteRequestDto | 
	allowUndeclared := true // bool | Permit undeclared types, properties and scope keys. Declared constraints still apply. (optional) (default to false)
	xScopeOrgID := "2944" // string | Grafana Tenant/Stack ID (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.KnowledgeGraphWriteAPIAPI.UpsertEntity(context.Background(), namespace).EntityWriteRequestDto(entityWriteRequestDto).AllowUndeclared(allowUndeclared).XScopeOrgID(xScopeOrgID).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `KnowledgeGraphWriteAPIAPI.UpsertEntity``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `UpsertEntity`: EntityWriteResponseDto
	fmt.Fprintf(os.Stdout, "Response from `KnowledgeGraphWriteAPIAPI.UpsertEntity`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**namespace** | **string** | Tenant namespace, formatted as stacks-&lt;stackId&gt;; must match the request tenant | 

### Other Parameters

Other parameters are passed through a pointer to a apiUpsertEntityRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **entityWriteRequestDto** | [**EntityWriteRequestDto**](EntityWriteRequestDto.md) |  | 
 **allowUndeclared** | **bool** | Permit undeclared types, properties and scope keys. Declared constraints still apply. | [default to false]
 **xScopeOrgID** | **string** | Grafana Tenant/Stack ID | 

### Return type

[**EntityWriteResponseDto**](EntityWriteResponseDto.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: application/json, application/x-yml, application/x-yaml
- **Accept**: application/json, application/x-yml, application/x-yaml

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## UpsertRelationship

> RelationshipWriteResponseDto UpsertRelationship(ctx, namespace).RelationshipWriteRequestDto(relationshipWriteRequestDto).AllowUndeclared(allowUndeclared).XScopeOrgID(xScopeOrgID).Execute()

Create or update a custom relationship



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/grafana/grafana-asserts-public-clients/go/kgwrite"
)

func main() {
	namespace := "namespace_example" // string | Tenant namespace, formatted as stacks-<stackId>
	relationshipWriteRequestDto := *openapiclient.NewRelationshipWriteRequestDto("Domain_example", "Type_example", *openapiclient.NewEntityRefDto("Domain_example", "Type_example", "Name_example"), *openapiclient.NewEntityRefDto("Domain_example", "Type_example", "Name_example"), int64(-1)) // RelationshipWriteRequestDto | 
	allowUndeclared := true // bool | Permit undeclared types, properties and scope keys. Declared constraints still apply. (optional) (default to false)
	xScopeOrgID := "2944" // string | Grafana Tenant/Stack ID (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.KnowledgeGraphWriteAPIAPI.UpsertRelationship(context.Background(), namespace).RelationshipWriteRequestDto(relationshipWriteRequestDto).AllowUndeclared(allowUndeclared).XScopeOrgID(xScopeOrgID).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `KnowledgeGraphWriteAPIAPI.UpsertRelationship``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `UpsertRelationship`: RelationshipWriteResponseDto
	fmt.Fprintf(os.Stdout, "Response from `KnowledgeGraphWriteAPIAPI.UpsertRelationship`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**namespace** | **string** | Tenant namespace, formatted as stacks-&lt;stackId&gt; | 

### Other Parameters

Other parameters are passed through a pointer to a apiUpsertRelationshipRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **relationshipWriteRequestDto** | [**RelationshipWriteRequestDto**](RelationshipWriteRequestDto.md) |  | 
 **allowUndeclared** | **bool** | Permit undeclared types, properties and scope keys. Declared constraints still apply. | [default to false]
 **xScopeOrgID** | **string** | Grafana Tenant/Stack ID | 

### Return type

[**RelationshipWriteResponseDto**](RelationshipWriteResponseDto.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: application/json, application/x-yml, application/x-yaml
- **Accept**: application/json, application/x-yml, application/x-yaml

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## WriteGraph

> GraphWriteResponseDto WriteGraph(ctx, namespace).GraphWriteRequestDto(graphWriteRequestDto).AllowUndeclared(allowUndeclared).XScopeOrgID(xScopeOrgID).Execute()

Write a batch of custom entities and relationships



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/grafana/grafana-asserts-public-clients/go/kgwrite"
)

func main() {
	namespace := "namespace_example" // string | Tenant namespace, formatted as stacks-<stackId>
	graphWriteRequestDto := *openapiclient.NewGraphWriteRequestDto() // GraphWriteRequestDto | 
	allowUndeclared := true // bool | Permit undeclared types, properties and scope keys for the whole batch. Declared constraints still apply. (optional) (default to false)
	xScopeOrgID := "2944" // string | Grafana Tenant/Stack ID (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.KnowledgeGraphWriteAPIAPI.WriteGraph(context.Background(), namespace).GraphWriteRequestDto(graphWriteRequestDto).AllowUndeclared(allowUndeclared).XScopeOrgID(xScopeOrgID).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `KnowledgeGraphWriteAPIAPI.WriteGraph``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `WriteGraph`: GraphWriteResponseDto
	fmt.Fprintf(os.Stdout, "Response from `KnowledgeGraphWriteAPIAPI.WriteGraph`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**namespace** | **string** | Tenant namespace, formatted as stacks-&lt;stackId&gt; | 

### Other Parameters

Other parameters are passed through a pointer to a apiWriteGraphRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **graphWriteRequestDto** | [**GraphWriteRequestDto**](GraphWriteRequestDto.md) |  | 
 **allowUndeclared** | **bool** | Permit undeclared types, properties and scope keys for the whole batch. Declared constraints still apply. | [default to false]
 **xScopeOrgID** | **string** | Grafana Tenant/Stack ID | 

### Return type

[**GraphWriteResponseDto**](GraphWriteResponseDto.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: application/json, application/x-yml, application/x-yaml
- **Accept**: application/json, application/x-yml, application/x-yaml

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

