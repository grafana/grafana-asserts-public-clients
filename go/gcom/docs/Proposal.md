# Proposal

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Title** | **string** |  | 
**Summary** | Pointer to **string** | One concise action sentence with observed current and proposed values | [optional] 
**Impact** | Pointer to [**ProposalImpact**](ProposalImpact.md) |  | [optional] 
**Namespace** | **string** |  | 
**Scope** | **map[string]string** |  | 
**Reason** | **string** |  | 
**CurrentBehavior** | **string** |  | 
**ProposedBehavior** | **string** |  | 
**Tradeoff** | **string** |  | 
**Evidence** | [**[]ProposalEvidenceInner**](ProposalEvidenceInner.md) |  | 
**Action** | [**ProposalAction**](ProposalAction.md) |  | 

## Methods

### NewProposal

`func NewProposal(title string, namespace string, scope map[string]string, reason string, currentBehavior string, proposedBehavior string, tradeoff string, evidence []ProposalEvidenceInner, action ProposalAction, ) *Proposal`

NewProposal instantiates a new Proposal object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewProposalWithDefaults

`func NewProposalWithDefaults() *Proposal`

NewProposalWithDefaults instantiates a new Proposal object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetTitle

`func (o *Proposal) GetTitle() string`

GetTitle returns the Title field if non-nil, zero value otherwise.

### GetTitleOk

`func (o *Proposal) GetTitleOk() (*string, bool)`

GetTitleOk returns a tuple with the Title field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTitle

`func (o *Proposal) SetTitle(v string)`

SetTitle sets Title field to given value.


### GetSummary

`func (o *Proposal) GetSummary() string`

GetSummary returns the Summary field if non-nil, zero value otherwise.

### GetSummaryOk

`func (o *Proposal) GetSummaryOk() (*string, bool)`

GetSummaryOk returns a tuple with the Summary field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSummary

`func (o *Proposal) SetSummary(v string)`

SetSummary sets Summary field to given value.

### HasSummary

`func (o *Proposal) HasSummary() bool`

HasSummary returns a boolean if a field has been set.

### GetImpact

`func (o *Proposal) GetImpact() ProposalImpact`

GetImpact returns the Impact field if non-nil, zero value otherwise.

### GetImpactOk

`func (o *Proposal) GetImpactOk() (*ProposalImpact, bool)`

GetImpactOk returns a tuple with the Impact field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetImpact

`func (o *Proposal) SetImpact(v ProposalImpact)`

SetImpact sets Impact field to given value.

### HasImpact

`func (o *Proposal) HasImpact() bool`

HasImpact returns a boolean if a field has been set.

### GetNamespace

`func (o *Proposal) GetNamespace() string`

GetNamespace returns the Namespace field if non-nil, zero value otherwise.

### GetNamespaceOk

`func (o *Proposal) GetNamespaceOk() (*string, bool)`

GetNamespaceOk returns a tuple with the Namespace field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNamespace

`func (o *Proposal) SetNamespace(v string)`

SetNamespace sets Namespace field to given value.


### GetScope

`func (o *Proposal) GetScope() map[string]string`

GetScope returns the Scope field if non-nil, zero value otherwise.

### GetScopeOk

`func (o *Proposal) GetScopeOk() (*map[string]string, bool)`

GetScopeOk returns a tuple with the Scope field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetScope

`func (o *Proposal) SetScope(v map[string]string)`

SetScope sets Scope field to given value.


### GetReason

`func (o *Proposal) GetReason() string`

GetReason returns the Reason field if non-nil, zero value otherwise.

### GetReasonOk

`func (o *Proposal) GetReasonOk() (*string, bool)`

GetReasonOk returns a tuple with the Reason field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReason

`func (o *Proposal) SetReason(v string)`

SetReason sets Reason field to given value.


### GetCurrentBehavior

`func (o *Proposal) GetCurrentBehavior() string`

GetCurrentBehavior returns the CurrentBehavior field if non-nil, zero value otherwise.

### GetCurrentBehaviorOk

`func (o *Proposal) GetCurrentBehaviorOk() (*string, bool)`

GetCurrentBehaviorOk returns a tuple with the CurrentBehavior field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCurrentBehavior

`func (o *Proposal) SetCurrentBehavior(v string)`

SetCurrentBehavior sets CurrentBehavior field to given value.


### GetProposedBehavior

`func (o *Proposal) GetProposedBehavior() string`

GetProposedBehavior returns the ProposedBehavior field if non-nil, zero value otherwise.

### GetProposedBehaviorOk

`func (o *Proposal) GetProposedBehaviorOk() (*string, bool)`

GetProposedBehaviorOk returns a tuple with the ProposedBehavior field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProposedBehavior

`func (o *Proposal) SetProposedBehavior(v string)`

SetProposedBehavior sets ProposedBehavior field to given value.


### GetTradeoff

`func (o *Proposal) GetTradeoff() string`

GetTradeoff returns the Tradeoff field if non-nil, zero value otherwise.

### GetTradeoffOk

`func (o *Proposal) GetTradeoffOk() (*string, bool)`

GetTradeoffOk returns a tuple with the Tradeoff field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTradeoff

`func (o *Proposal) SetTradeoff(v string)`

SetTradeoff sets Tradeoff field to given value.


### GetEvidence

`func (o *Proposal) GetEvidence() []ProposalEvidenceInner`

GetEvidence returns the Evidence field if non-nil, zero value otherwise.

### GetEvidenceOk

`func (o *Proposal) GetEvidenceOk() (*[]ProposalEvidenceInner, bool)`

GetEvidenceOk returns a tuple with the Evidence field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEvidence

`func (o *Proposal) SetEvidence(v []ProposalEvidenceInner)`

SetEvidence sets Evidence field to given value.


### GetAction

`func (o *Proposal) GetAction() ProposalAction`

GetAction returns the Action field if non-nil, zero value otherwise.

### GetActionOk

`func (o *Proposal) GetActionOk() (*ProposalAction, bool)`

GetActionOk returns a tuple with the Action field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAction

`func (o *Proposal) SetAction(v ProposalAction)`

SetAction sets Action field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


