# EntityNamesDto

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**EntityType** | **string** |  | 
**GeneratedAt** | **int64** |  | 
**Scopes** | **[]map[string]string** |  | 
**Domains** | **[]string** |  | 
**Names** | **[]string** |  | 
**ScopeIndex** | **[]int32** |  | 
**DomainIndex** | **[]int32** |  | 

## Methods

### NewEntityNamesDto

`func NewEntityNamesDto(entityType string, generatedAt int64, scopes []map[string]string, domains []string, names []string, scopeIndex []int32, domainIndex []int32, ) *EntityNamesDto`

NewEntityNamesDto instantiates a new EntityNamesDto object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewEntityNamesDtoWithDefaults

`func NewEntityNamesDtoWithDefaults() *EntityNamesDto`

NewEntityNamesDtoWithDefaults instantiates a new EntityNamesDto object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetEntityType

`func (o *EntityNamesDto) GetEntityType() string`

GetEntityType returns the EntityType field if non-nil, zero value otherwise.

### GetEntityTypeOk

`func (o *EntityNamesDto) GetEntityTypeOk() (*string, bool)`

GetEntityTypeOk returns a tuple with the EntityType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEntityType

`func (o *EntityNamesDto) SetEntityType(v string)`

SetEntityType sets EntityType field to given value.


### GetGeneratedAt

`func (o *EntityNamesDto) GetGeneratedAt() int64`

GetGeneratedAt returns the GeneratedAt field if non-nil, zero value otherwise.

### GetGeneratedAtOk

`func (o *EntityNamesDto) GetGeneratedAtOk() (*int64, bool)`

GetGeneratedAtOk returns a tuple with the GeneratedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetGeneratedAt

`func (o *EntityNamesDto) SetGeneratedAt(v int64)`

SetGeneratedAt sets GeneratedAt field to given value.


### GetScopes

`func (o *EntityNamesDto) GetScopes() []map[string]string`

GetScopes returns the Scopes field if non-nil, zero value otherwise.

### GetScopesOk

`func (o *EntityNamesDto) GetScopesOk() (*[]map[string]string, bool)`

GetScopesOk returns a tuple with the Scopes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetScopes

`func (o *EntityNamesDto) SetScopes(v []map[string]string)`

SetScopes sets Scopes field to given value.


### GetDomains

`func (o *EntityNamesDto) GetDomains() []string`

GetDomains returns the Domains field if non-nil, zero value otherwise.

### GetDomainsOk

`func (o *EntityNamesDto) GetDomainsOk() (*[]string, bool)`

GetDomainsOk returns a tuple with the Domains field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDomains

`func (o *EntityNamesDto) SetDomains(v []string)`

SetDomains sets Domains field to given value.


### GetNames

`func (o *EntityNamesDto) GetNames() []string`

GetNames returns the Names field if non-nil, zero value otherwise.

### GetNamesOk

`func (o *EntityNamesDto) GetNamesOk() (*[]string, bool)`

GetNamesOk returns a tuple with the Names field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNames

`func (o *EntityNamesDto) SetNames(v []string)`

SetNames sets Names field to given value.


### GetScopeIndex

`func (o *EntityNamesDto) GetScopeIndex() []int32`

GetScopeIndex returns the ScopeIndex field if non-nil, zero value otherwise.

### GetScopeIndexOk

`func (o *EntityNamesDto) GetScopeIndexOk() (*[]int32, bool)`

GetScopeIndexOk returns a tuple with the ScopeIndex field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetScopeIndex

`func (o *EntityNamesDto) SetScopeIndex(v []int32)`

SetScopeIndex sets ScopeIndex field to given value.


### GetDomainIndex

`func (o *EntityNamesDto) GetDomainIndex() []int32`

GetDomainIndex returns the DomainIndex field if non-nil, zero value otherwise.

### GetDomainIndexOk

`func (o *EntityNamesDto) GetDomainIndexOk() (*[]int32, bool)`

GetDomainIndexOk returns a tuple with the DomainIndex field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDomainIndex

`func (o *EntityNamesDto) SetDomainIndex(v []int32)`

SetDomainIndex sets DomainIndex field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


