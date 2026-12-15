# ProposalDto

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Title** | Pointer to **string** |  | [optional] 
**Namespace** | Pointer to **string** |  | [optional] 
**Scope** | Pointer to **map[string]string** |  | [optional] 
**Reason** | Pointer to **string** |  | [optional] 
**CurrentBehavior** | Pointer to **string** |  | [optional] 
**ProposedBehavior** | Pointer to **string** |  | [optional] 
**Tradeoff** | Pointer to **string** |  | [optional] 
**Evidence** | Pointer to [**[]EvidenceDto**](EvidenceDto.md) |  | [optional] 
**Action** | Pointer to **interface{}** |  | [optional] 
**Summary** | Pointer to **string** |  | [optional] 
**Impact** | Pointer to [**ImpactDto**](ImpactDto.md) |  | [optional] 

## Methods

### NewProposalDto

`func NewProposalDto() *ProposalDto`

NewProposalDto instantiates a new ProposalDto object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewProposalDtoWithDefaults

`func NewProposalDtoWithDefaults() *ProposalDto`

NewProposalDtoWithDefaults instantiates a new ProposalDto object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetTitle

`func (o *ProposalDto) GetTitle() string`

GetTitle returns the Title field if non-nil, zero value otherwise.

### GetTitleOk

`func (o *ProposalDto) GetTitleOk() (*string, bool)`

GetTitleOk returns a tuple with the Title field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTitle

`func (o *ProposalDto) SetTitle(v string)`

SetTitle sets Title field to given value.

### HasTitle

`func (o *ProposalDto) HasTitle() bool`

HasTitle returns a boolean if a field has been set.

### GetNamespace

`func (o *ProposalDto) GetNamespace() string`

GetNamespace returns the Namespace field if non-nil, zero value otherwise.

### GetNamespaceOk

`func (o *ProposalDto) GetNamespaceOk() (*string, bool)`

GetNamespaceOk returns a tuple with the Namespace field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNamespace

`func (o *ProposalDto) SetNamespace(v string)`

SetNamespace sets Namespace field to given value.

### HasNamespace

`func (o *ProposalDto) HasNamespace() bool`

HasNamespace returns a boolean if a field has been set.

### GetScope

`func (o *ProposalDto) GetScope() map[string]string`

GetScope returns the Scope field if non-nil, zero value otherwise.

### GetScopeOk

`func (o *ProposalDto) GetScopeOk() (*map[string]string, bool)`

GetScopeOk returns a tuple with the Scope field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetScope

`func (o *ProposalDto) SetScope(v map[string]string)`

SetScope sets Scope field to given value.

### HasScope

`func (o *ProposalDto) HasScope() bool`

HasScope returns a boolean if a field has been set.

### GetReason

`func (o *ProposalDto) GetReason() string`

GetReason returns the Reason field if non-nil, zero value otherwise.

### GetReasonOk

`func (o *ProposalDto) GetReasonOk() (*string, bool)`

GetReasonOk returns a tuple with the Reason field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReason

`func (o *ProposalDto) SetReason(v string)`

SetReason sets Reason field to given value.

### HasReason

`func (o *ProposalDto) HasReason() bool`

HasReason returns a boolean if a field has been set.

### GetCurrentBehavior

`func (o *ProposalDto) GetCurrentBehavior() string`

GetCurrentBehavior returns the CurrentBehavior field if non-nil, zero value otherwise.

### GetCurrentBehaviorOk

`func (o *ProposalDto) GetCurrentBehaviorOk() (*string, bool)`

GetCurrentBehaviorOk returns a tuple with the CurrentBehavior field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCurrentBehavior

`func (o *ProposalDto) SetCurrentBehavior(v string)`

SetCurrentBehavior sets CurrentBehavior field to given value.

### HasCurrentBehavior

`func (o *ProposalDto) HasCurrentBehavior() bool`

HasCurrentBehavior returns a boolean if a field has been set.

### GetProposedBehavior

`func (o *ProposalDto) GetProposedBehavior() string`

GetProposedBehavior returns the ProposedBehavior field if non-nil, zero value otherwise.

### GetProposedBehaviorOk

`func (o *ProposalDto) GetProposedBehaviorOk() (*string, bool)`

GetProposedBehaviorOk returns a tuple with the ProposedBehavior field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProposedBehavior

`func (o *ProposalDto) SetProposedBehavior(v string)`

SetProposedBehavior sets ProposedBehavior field to given value.

### HasProposedBehavior

`func (o *ProposalDto) HasProposedBehavior() bool`

HasProposedBehavior returns a boolean if a field has been set.

### GetTradeoff

`func (o *ProposalDto) GetTradeoff() string`

GetTradeoff returns the Tradeoff field if non-nil, zero value otherwise.

### GetTradeoffOk

`func (o *ProposalDto) GetTradeoffOk() (*string, bool)`

GetTradeoffOk returns a tuple with the Tradeoff field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTradeoff

`func (o *ProposalDto) SetTradeoff(v string)`

SetTradeoff sets Tradeoff field to given value.

### HasTradeoff

`func (o *ProposalDto) HasTradeoff() bool`

HasTradeoff returns a boolean if a field has been set.

### GetEvidence

`func (o *ProposalDto) GetEvidence() []EvidenceDto`

GetEvidence returns the Evidence field if non-nil, zero value otherwise.

### GetEvidenceOk

`func (o *ProposalDto) GetEvidenceOk() (*[]EvidenceDto, bool)`

GetEvidenceOk returns a tuple with the Evidence field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEvidence

`func (o *ProposalDto) SetEvidence(v []EvidenceDto)`

SetEvidence sets Evidence field to given value.

### HasEvidence

`func (o *ProposalDto) HasEvidence() bool`

HasEvidence returns a boolean if a field has been set.

### GetAction

`func (o *ProposalDto) GetAction() interface{}`

GetAction returns the Action field if non-nil, zero value otherwise.

### GetActionOk

`func (o *ProposalDto) GetActionOk() (*interface{}, bool)`

GetActionOk returns a tuple with the Action field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAction

`func (o *ProposalDto) SetAction(v interface{})`

SetAction sets Action field to given value.

### HasAction

`func (o *ProposalDto) HasAction() bool`

HasAction returns a boolean if a field has been set.

### SetActionNil

`func (o *ProposalDto) SetActionNil(b bool)`

 SetActionNil sets the value for Action to be an explicit nil

### UnsetAction
`func (o *ProposalDto) UnsetAction()`

UnsetAction ensures that no value is present for Action, not even an explicit nil
### GetSummary

`func (o *ProposalDto) GetSummary() string`

GetSummary returns the Summary field if non-nil, zero value otherwise.

### GetSummaryOk

`func (o *ProposalDto) GetSummaryOk() (*string, bool)`

GetSummaryOk returns a tuple with the Summary field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSummary

`func (o *ProposalDto) SetSummary(v string)`

SetSummary sets Summary field to given value.

### HasSummary

`func (o *ProposalDto) HasSummary() bool`

HasSummary returns a boolean if a field has been set.

### GetImpact

`func (o *ProposalDto) GetImpact() ImpactDto`

GetImpact returns the Impact field if non-nil, zero value otherwise.

### GetImpactOk

`func (o *ProposalDto) GetImpactOk() (*ImpactDto, bool)`

GetImpactOk returns a tuple with the Impact field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetImpact

`func (o *ProposalDto) SetImpact(v ImpactDto)`

SetImpact sets Impact field to given value.

### HasImpact

`func (o *ProposalDto) HasImpact() bool`

HasImpact returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


