# StaticEnrichment

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Name** | Pointer to **string** |  | [optional] 
**Scope** | Pointer to **map[string]string** |  | [optional] 
**Properties** | Pointer to **map[string]string** |  | [optional] 

## Methods

### NewStaticEnrichment

`func NewStaticEnrichment() *StaticEnrichment`

NewStaticEnrichment instantiates a new StaticEnrichment object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewStaticEnrichmentWithDefaults

`func NewStaticEnrichmentWithDefaults() *StaticEnrichment`

NewStaticEnrichmentWithDefaults instantiates a new StaticEnrichment object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetName

`func (o *StaticEnrichment) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *StaticEnrichment) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *StaticEnrichment) SetName(v string)`

SetName sets Name field to given value.

### HasName

`func (o *StaticEnrichment) HasName() bool`

HasName returns a boolean if a field has been set.

### GetScope

`func (o *StaticEnrichment) GetScope() map[string]string`

GetScope returns the Scope field if non-nil, zero value otherwise.

### GetScopeOk

`func (o *StaticEnrichment) GetScopeOk() (*map[string]string, bool)`

GetScopeOk returns a tuple with the Scope field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetScope

`func (o *StaticEnrichment) SetScope(v map[string]string)`

SetScope sets Scope field to given value.

### HasScope

`func (o *StaticEnrichment) HasScope() bool`

HasScope returns a boolean if a field has been set.

### GetProperties

`func (o *StaticEnrichment) GetProperties() map[string]string`

GetProperties returns the Properties field if non-nil, zero value otherwise.

### GetPropertiesOk

`func (o *StaticEnrichment) GetPropertiesOk() (*map[string]string, bool)`

GetPropertiesOk returns a tuple with the Properties field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProperties

`func (o *StaticEnrichment) SetProperties(v map[string]string)`

SetProperties sets Properties field to given value.

### HasProperties

`func (o *StaticEnrichment) HasProperties() bool`

HasProperties returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


