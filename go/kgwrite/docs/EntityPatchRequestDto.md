# EntityPatchRequestDto

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Domain** | **string** |  | 
**Type** | **string** |  | 
**Name** | **string** |  | 
**Scope** | Pointer to **map[string]string** | Scope keys and values that, with the type, name and domain, identify the entity to patch. They must match the stored entity exactly. | [optional] 
**Properties** | [**map[string]KgPropertyValue**](KgPropertyValue.md) | Properties to merge into the entity. A key that already exists is overwritten and every other stored property is kept. Values must be scalars (string, boolean, or number) or arrays of scalars; nested objects, nested arrays, and null values are rejected. A patch cannot remove a property. | 
**TtlSeconds** | Pointer to **int64** | Optional time-to-live in seconds. When omitted, the entity keeps its current expiry. Positive values expire the entity after that many seconds, 0 expires it immediately, and negative values mean no expiry. Accepted only for entities with _origin&#x3D;api; other origins return 422. | [optional] 

## Methods

### NewEntityPatchRequestDto

`func NewEntityPatchRequestDto(domain string, type_ string, name string, properties map[string]KgPropertyValue, ) *EntityPatchRequestDto`

NewEntityPatchRequestDto instantiates a new EntityPatchRequestDto object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewEntityPatchRequestDtoWithDefaults

`func NewEntityPatchRequestDtoWithDefaults() *EntityPatchRequestDto`

NewEntityPatchRequestDtoWithDefaults instantiates a new EntityPatchRequestDto object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetDomain

`func (o *EntityPatchRequestDto) GetDomain() string`

GetDomain returns the Domain field if non-nil, zero value otherwise.

### GetDomainOk

`func (o *EntityPatchRequestDto) GetDomainOk() (*string, bool)`

GetDomainOk returns a tuple with the Domain field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDomain

`func (o *EntityPatchRequestDto) SetDomain(v string)`

SetDomain sets Domain field to given value.


### GetType

`func (o *EntityPatchRequestDto) GetType() string`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *EntityPatchRequestDto) GetTypeOk() (*string, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *EntityPatchRequestDto) SetType(v string)`

SetType sets Type field to given value.


### GetName

`func (o *EntityPatchRequestDto) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *EntityPatchRequestDto) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *EntityPatchRequestDto) SetName(v string)`

SetName sets Name field to given value.


### GetScope

`func (o *EntityPatchRequestDto) GetScope() map[string]string`

GetScope returns the Scope field if non-nil, zero value otherwise.

### GetScopeOk

`func (o *EntityPatchRequestDto) GetScopeOk() (*map[string]string, bool)`

GetScopeOk returns a tuple with the Scope field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetScope

`func (o *EntityPatchRequestDto) SetScope(v map[string]string)`

SetScope sets Scope field to given value.

### HasScope

`func (o *EntityPatchRequestDto) HasScope() bool`

HasScope returns a boolean if a field has been set.

### GetProperties

`func (o *EntityPatchRequestDto) GetProperties() map[string]KgPropertyValue`

GetProperties returns the Properties field if non-nil, zero value otherwise.

### GetPropertiesOk

`func (o *EntityPatchRequestDto) GetPropertiesOk() (*map[string]KgPropertyValue, bool)`

GetPropertiesOk returns a tuple with the Properties field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProperties

`func (o *EntityPatchRequestDto) SetProperties(v map[string]KgPropertyValue)`

SetProperties sets Properties field to given value.


### GetTtlSeconds

`func (o *EntityPatchRequestDto) GetTtlSeconds() int64`

GetTtlSeconds returns the TtlSeconds field if non-nil, zero value otherwise.

### GetTtlSecondsOk

`func (o *EntityPatchRequestDto) GetTtlSecondsOk() (*int64, bool)`

GetTtlSecondsOk returns a tuple with the TtlSeconds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTtlSeconds

`func (o *EntityPatchRequestDto) SetTtlSeconds(v int64)`

SetTtlSeconds sets TtlSeconds field to given value.

### HasTtlSeconds

`func (o *EntityPatchRequestDto) HasTtlSeconds() bool`

HasTtlSeconds returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


