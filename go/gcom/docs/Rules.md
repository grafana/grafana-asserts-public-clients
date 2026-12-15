# Rules

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Version** | Pointer to **string** |  | [optional] 
**When** | Pointer to **[]string** |  | [optional] 
**RequiresOneOf** | Pointer to **[][]string** |  | [optional] 
**Entities** | Pointer to [**[]EntityRule**](EntityRule.md) |  | [optional] 
**Relations** | Pointer to [**[]RelationRule**](RelationRule.md) |  | [optional] 
**ManagedBy** | Pointer to **string** |  | [optional] 

## Methods

### NewRules

`func NewRules() *Rules`

NewRules instantiates a new Rules object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewRulesWithDefaults

`func NewRulesWithDefaults() *Rules`

NewRulesWithDefaults instantiates a new Rules object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetVersion

`func (o *Rules) GetVersion() string`

GetVersion returns the Version field if non-nil, zero value otherwise.

### GetVersionOk

`func (o *Rules) GetVersionOk() (*string, bool)`

GetVersionOk returns a tuple with the Version field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVersion

`func (o *Rules) SetVersion(v string)`

SetVersion sets Version field to given value.

### HasVersion

`func (o *Rules) HasVersion() bool`

HasVersion returns a boolean if a field has been set.

### GetWhen

`func (o *Rules) GetWhen() []string`

GetWhen returns the When field if non-nil, zero value otherwise.

### GetWhenOk

`func (o *Rules) GetWhenOk() (*[]string, bool)`

GetWhenOk returns a tuple with the When field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWhen

`func (o *Rules) SetWhen(v []string)`

SetWhen sets When field to given value.

### HasWhen

`func (o *Rules) HasWhen() bool`

HasWhen returns a boolean if a field has been set.

### GetRequiresOneOf

`func (o *Rules) GetRequiresOneOf() [][]string`

GetRequiresOneOf returns the RequiresOneOf field if non-nil, zero value otherwise.

### GetRequiresOneOfOk

`func (o *Rules) GetRequiresOneOfOk() (*[][]string, bool)`

GetRequiresOneOfOk returns a tuple with the RequiresOneOf field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRequiresOneOf

`func (o *Rules) SetRequiresOneOf(v [][]string)`

SetRequiresOneOf sets RequiresOneOf field to given value.

### HasRequiresOneOf

`func (o *Rules) HasRequiresOneOf() bool`

HasRequiresOneOf returns a boolean if a field has been set.

### GetEntities

`func (o *Rules) GetEntities() []EntityRule`

GetEntities returns the Entities field if non-nil, zero value otherwise.

### GetEntitiesOk

`func (o *Rules) GetEntitiesOk() (*[]EntityRule, bool)`

GetEntitiesOk returns a tuple with the Entities field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEntities

`func (o *Rules) SetEntities(v []EntityRule)`

SetEntities sets Entities field to given value.

### HasEntities

`func (o *Rules) HasEntities() bool`

HasEntities returns a boolean if a field has been set.

### GetRelations

`func (o *Rules) GetRelations() []RelationRule`

GetRelations returns the Relations field if non-nil, zero value otherwise.

### GetRelationsOk

`func (o *Rules) GetRelationsOk() (*[]RelationRule, bool)`

GetRelationsOk returns a tuple with the Relations field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRelations

`func (o *Rules) SetRelations(v []RelationRule)`

SetRelations sets Relations field to given value.

### HasRelations

`func (o *Rules) HasRelations() bool`

HasRelations returns a boolean if a field has been set.

### GetManagedBy

`func (o *Rules) GetManagedBy() string`

GetManagedBy returns the ManagedBy field if non-nil, zero value otherwise.

### GetManagedByOk

`func (o *Rules) GetManagedByOk() (*string, bool)`

GetManagedByOk returns a tuple with the ManagedBy field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetManagedBy

`func (o *Rules) SetManagedBy(v string)`

SetManagedBy sets ManagedBy field to given value.

### HasManagedBy

`func (o *Rules) HasManagedBy() bool`

HasManagedBy returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


