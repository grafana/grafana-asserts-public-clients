# RelationRule

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Domain** | Pointer to **string** |  | [optional] 
**Type** | Pointer to **string** |  | [optional] 
**StartEntityType** | Pointer to **string** |  | [optional] 
**EndEntityType** | Pointer to **string** |  | [optional] 
**DefinedBy** | Pointer to [**RelationRuleDefinedBy**](RelationRuleDefinedBy.md) |  | [optional] 

## Methods

### NewRelationRule

`func NewRelationRule() *RelationRule`

NewRelationRule instantiates a new RelationRule object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewRelationRuleWithDefaults

`func NewRelationRuleWithDefaults() *RelationRule`

NewRelationRuleWithDefaults instantiates a new RelationRule object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetDomain

`func (o *RelationRule) GetDomain() string`

GetDomain returns the Domain field if non-nil, zero value otherwise.

### GetDomainOk

`func (o *RelationRule) GetDomainOk() (*string, bool)`

GetDomainOk returns a tuple with the Domain field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDomain

`func (o *RelationRule) SetDomain(v string)`

SetDomain sets Domain field to given value.

### HasDomain

`func (o *RelationRule) HasDomain() bool`

HasDomain returns a boolean if a field has been set.

### GetType

`func (o *RelationRule) GetType() string`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *RelationRule) GetTypeOk() (*string, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *RelationRule) SetType(v string)`

SetType sets Type field to given value.

### HasType

`func (o *RelationRule) HasType() bool`

HasType returns a boolean if a field has been set.

### GetStartEntityType

`func (o *RelationRule) GetStartEntityType() string`

GetStartEntityType returns the StartEntityType field if non-nil, zero value otherwise.

### GetStartEntityTypeOk

`func (o *RelationRule) GetStartEntityTypeOk() (*string, bool)`

GetStartEntityTypeOk returns a tuple with the StartEntityType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStartEntityType

`func (o *RelationRule) SetStartEntityType(v string)`

SetStartEntityType sets StartEntityType field to given value.

### HasStartEntityType

`func (o *RelationRule) HasStartEntityType() bool`

HasStartEntityType returns a boolean if a field has been set.

### GetEndEntityType

`func (o *RelationRule) GetEndEntityType() string`

GetEndEntityType returns the EndEntityType field if non-nil, zero value otherwise.

### GetEndEntityTypeOk

`func (o *RelationRule) GetEndEntityTypeOk() (*string, bool)`

GetEndEntityTypeOk returns a tuple with the EndEntityType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEndEntityType

`func (o *RelationRule) SetEndEntityType(v string)`

SetEndEntityType sets EndEntityType field to given value.

### HasEndEntityType

`func (o *RelationRule) HasEndEntityType() bool`

HasEndEntityType returns a boolean if a field has been set.

### GetDefinedBy

`func (o *RelationRule) GetDefinedBy() RelationRuleDefinedBy`

GetDefinedBy returns the DefinedBy field if non-nil, zero value otherwise.

### GetDefinedByOk

`func (o *RelationRule) GetDefinedByOk() (*RelationRuleDefinedBy, bool)`

GetDefinedByOk returns a tuple with the DefinedBy field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDefinedBy

`func (o *RelationRule) SetDefinedBy(v RelationRuleDefinedBy)`

SetDefinedBy sets DefinedBy field to given value.

### HasDefinedBy

`func (o *RelationRule) HasDefinedBy() bool`

HasDefinedBy returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


