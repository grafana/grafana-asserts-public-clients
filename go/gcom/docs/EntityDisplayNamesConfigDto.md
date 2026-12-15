# EntityDisplayNamesConfigDto

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Rules** | Pointer to [**map[string]EntityDisplayNameRuleDto**](EntityDisplayNameRuleDto.md) |  | [optional] 
**Defaults** | Pointer to [**map[string]EntityDisplayNameRuleDto**](EntityDisplayNameRuleDto.md) |  | [optional] 

## Methods

### NewEntityDisplayNamesConfigDto

`func NewEntityDisplayNamesConfigDto() *EntityDisplayNamesConfigDto`

NewEntityDisplayNamesConfigDto instantiates a new EntityDisplayNamesConfigDto object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewEntityDisplayNamesConfigDtoWithDefaults

`func NewEntityDisplayNamesConfigDtoWithDefaults() *EntityDisplayNamesConfigDto`

NewEntityDisplayNamesConfigDtoWithDefaults instantiates a new EntityDisplayNamesConfigDto object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetRules

`func (o *EntityDisplayNamesConfigDto) GetRules() map[string]EntityDisplayNameRuleDto`

GetRules returns the Rules field if non-nil, zero value otherwise.

### GetRulesOk

`func (o *EntityDisplayNamesConfigDto) GetRulesOk() (*map[string]EntityDisplayNameRuleDto, bool)`

GetRulesOk returns a tuple with the Rules field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRules

`func (o *EntityDisplayNamesConfigDto) SetRules(v map[string]EntityDisplayNameRuleDto)`

SetRules sets Rules field to given value.

### HasRules

`func (o *EntityDisplayNamesConfigDto) HasRules() bool`

HasRules returns a boolean if a field has been set.

### GetDefaults

`func (o *EntityDisplayNamesConfigDto) GetDefaults() map[string]EntityDisplayNameRuleDto`

GetDefaults returns the Defaults field if non-nil, zero value otherwise.

### GetDefaultsOk

`func (o *EntityDisplayNamesConfigDto) GetDefaultsOk() (*map[string]EntityDisplayNameRuleDto, bool)`

GetDefaultsOk returns a tuple with the Defaults field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDefaults

`func (o *EntityDisplayNamesConfigDto) SetDefaults(v map[string]EntityDisplayNameRuleDto)`

SetDefaults sets Defaults field to given value.

### HasDefaults

`func (o *EntityDisplayNamesConfigDto) HasDefaults() bool`

HasDefaults returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


