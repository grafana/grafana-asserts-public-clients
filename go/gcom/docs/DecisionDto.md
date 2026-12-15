# DecisionDto

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Decision** | Pointer to **string** |  | [optional] 
**Mode** | Pointer to **string** |  | [optional] 
**Revision** | Pointer to [**RevisionDto**](RevisionDto.md) |  | [optional] 

## Methods

### NewDecisionDto

`func NewDecisionDto() *DecisionDto`

NewDecisionDto instantiates a new DecisionDto object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewDecisionDtoWithDefaults

`func NewDecisionDtoWithDefaults() *DecisionDto`

NewDecisionDtoWithDefaults instantiates a new DecisionDto object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetDecision

`func (o *DecisionDto) GetDecision() string`

GetDecision returns the Decision field if non-nil, zero value otherwise.

### GetDecisionOk

`func (o *DecisionDto) GetDecisionOk() (*string, bool)`

GetDecisionOk returns a tuple with the Decision field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDecision

`func (o *DecisionDto) SetDecision(v string)`

SetDecision sets Decision field to given value.

### HasDecision

`func (o *DecisionDto) HasDecision() bool`

HasDecision returns a boolean if a field has been set.

### GetMode

`func (o *DecisionDto) GetMode() string`

GetMode returns the Mode field if non-nil, zero value otherwise.

### GetModeOk

`func (o *DecisionDto) GetModeOk() (*string, bool)`

GetModeOk returns a tuple with the Mode field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMode

`func (o *DecisionDto) SetMode(v string)`

SetMode sets Mode field to given value.

### HasMode

`func (o *DecisionDto) HasMode() bool`

HasMode returns a boolean if a field has been set.

### GetRevision

`func (o *DecisionDto) GetRevision() RevisionDto`

GetRevision returns the Revision field if non-nil, zero value otherwise.

### GetRevisionOk

`func (o *DecisionDto) GetRevisionOk() (*RevisionDto, bool)`

GetRevisionOk returns a tuple with the Revision field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRevision

`func (o *DecisionDto) SetRevision(v RevisionDto)`

SetRevision sets Revision field to given value.

### HasRevision

`func (o *DecisionDto) HasRevision() bool`

HasRevision returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


