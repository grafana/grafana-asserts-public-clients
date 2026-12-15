# ProposalAction

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Kind** | **string** |  | 
**Category** | Pointer to **string** |  | [optional] 
**Rule** | Pointer to **map[string]interface{}** |  | [optional] 
**ExpectedCurrent** | Pointer to **string** |  | [optional] 
**ExpectedCustom** | Pointer to **bool** |  | [optional] 
**RuleName** | Pointer to **string** |  | [optional] 
**Yaml** | Pointer to **string** |  | [optional] 
**PreviousYaml** | Pointer to **string** |  | [optional] 

## Methods

### NewProposalAction

`func NewProposalAction(kind string, ) *ProposalAction`

NewProposalAction instantiates a new ProposalAction object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewProposalActionWithDefaults

`func NewProposalActionWithDefaults() *ProposalAction`

NewProposalActionWithDefaults instantiates a new ProposalAction object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetKind

`func (o *ProposalAction) GetKind() string`

GetKind returns the Kind field if non-nil, zero value otherwise.

### GetKindOk

`func (o *ProposalAction) GetKindOk() (*string, bool)`

GetKindOk returns a tuple with the Kind field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKind

`func (o *ProposalAction) SetKind(v string)`

SetKind sets Kind field to given value.


### GetCategory

`func (o *ProposalAction) GetCategory() string`

GetCategory returns the Category field if non-nil, zero value otherwise.

### GetCategoryOk

`func (o *ProposalAction) GetCategoryOk() (*string, bool)`

GetCategoryOk returns a tuple with the Category field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCategory

`func (o *ProposalAction) SetCategory(v string)`

SetCategory sets Category field to given value.

### HasCategory

`func (o *ProposalAction) HasCategory() bool`

HasCategory returns a boolean if a field has been set.

### GetRule

`func (o *ProposalAction) GetRule() map[string]interface{}`

GetRule returns the Rule field if non-nil, zero value otherwise.

### GetRuleOk

`func (o *ProposalAction) GetRuleOk() (*map[string]interface{}, bool)`

GetRuleOk returns a tuple with the Rule field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRule

`func (o *ProposalAction) SetRule(v map[string]interface{})`

SetRule sets Rule field to given value.

### HasRule

`func (o *ProposalAction) HasRule() bool`

HasRule returns a boolean if a field has been set.

### GetExpectedCurrent

`func (o *ProposalAction) GetExpectedCurrent() string`

GetExpectedCurrent returns the ExpectedCurrent field if non-nil, zero value otherwise.

### GetExpectedCurrentOk

`func (o *ProposalAction) GetExpectedCurrentOk() (*string, bool)`

GetExpectedCurrentOk returns a tuple with the ExpectedCurrent field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetExpectedCurrent

`func (o *ProposalAction) SetExpectedCurrent(v string)`

SetExpectedCurrent sets ExpectedCurrent field to given value.

### HasExpectedCurrent

`func (o *ProposalAction) HasExpectedCurrent() bool`

HasExpectedCurrent returns a boolean if a field has been set.

### GetExpectedCustom

`func (o *ProposalAction) GetExpectedCustom() bool`

GetExpectedCustom returns the ExpectedCustom field if non-nil, zero value otherwise.

### GetExpectedCustomOk

`func (o *ProposalAction) GetExpectedCustomOk() (*bool, bool)`

GetExpectedCustomOk returns a tuple with the ExpectedCustom field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetExpectedCustom

`func (o *ProposalAction) SetExpectedCustom(v bool)`

SetExpectedCustom sets ExpectedCustom field to given value.

### HasExpectedCustom

`func (o *ProposalAction) HasExpectedCustom() bool`

HasExpectedCustom returns a boolean if a field has been set.

### GetRuleName

`func (o *ProposalAction) GetRuleName() string`

GetRuleName returns the RuleName field if non-nil, zero value otherwise.

### GetRuleNameOk

`func (o *ProposalAction) GetRuleNameOk() (*string, bool)`

GetRuleNameOk returns a tuple with the RuleName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRuleName

`func (o *ProposalAction) SetRuleName(v string)`

SetRuleName sets RuleName field to given value.

### HasRuleName

`func (o *ProposalAction) HasRuleName() bool`

HasRuleName returns a boolean if a field has been set.

### GetYaml

`func (o *ProposalAction) GetYaml() string`

GetYaml returns the Yaml field if non-nil, zero value otherwise.

### GetYamlOk

`func (o *ProposalAction) GetYamlOk() (*string, bool)`

GetYamlOk returns a tuple with the Yaml field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetYaml

`func (o *ProposalAction) SetYaml(v string)`

SetYaml sets Yaml field to given value.

### HasYaml

`func (o *ProposalAction) HasYaml() bool`

HasYaml returns a boolean if a field has been set.

### GetPreviousYaml

`func (o *ProposalAction) GetPreviousYaml() string`

GetPreviousYaml returns the PreviousYaml field if non-nil, zero value otherwise.

### GetPreviousYamlOk

`func (o *ProposalAction) GetPreviousYamlOk() (*string, bool)`

GetPreviousYamlOk returns a tuple with the PreviousYaml field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPreviousYaml

`func (o *ProposalAction) SetPreviousYaml(v string)`

SetPreviousYaml sets PreviousYaml field to given value.

### HasPreviousYaml

`func (o *ProposalAction) HasPreviousYaml() bool`

HasPreviousYaml returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


