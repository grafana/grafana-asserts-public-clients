# GraphAgentReviewDto

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | Pointer to **string** |  | [optional] 
**AgentId** | Pointer to **string** |  | [optional] 
**Proposal** | Pointer to **interface{}** |  | [optional] 
**SourceChatId** | Pointer to **string** |  | [optional] 
**SourceAutomationId** | Pointer to **string** |  | [optional] 
**Status** | Pointer to **string** |  | [optional] 
**Mode** | Pointer to **string** |  | [optional] 
**CreatedAt** | Pointer to **string** |  | [optional] 
**DecidedAt** | Pointer to **string** |  | [optional] 
**DecidedBy** | Pointer to **string** |  | [optional] 
**AutomationId** | Pointer to **string** |  | [optional] 
**Message** | Pointer to **string** |  | [optional] 
**ClaimToken** | Pointer to **string** |  | [optional] 
**Rollback** | Pointer to [**RollbackDto**](RollbackDto.md) |  | [optional] 
**SourceAnalysisId** | Pointer to **string** |  | [optional] 

## Methods

### NewGraphAgentReviewDto

`func NewGraphAgentReviewDto() *GraphAgentReviewDto`

NewGraphAgentReviewDto instantiates a new GraphAgentReviewDto object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewGraphAgentReviewDtoWithDefaults

`func NewGraphAgentReviewDtoWithDefaults() *GraphAgentReviewDto`

NewGraphAgentReviewDtoWithDefaults instantiates a new GraphAgentReviewDto object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *GraphAgentReviewDto) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *GraphAgentReviewDto) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *GraphAgentReviewDto) SetId(v string)`

SetId sets Id field to given value.

### HasId

`func (o *GraphAgentReviewDto) HasId() bool`

HasId returns a boolean if a field has been set.

### GetAgentId

`func (o *GraphAgentReviewDto) GetAgentId() string`

GetAgentId returns the AgentId field if non-nil, zero value otherwise.

### GetAgentIdOk

`func (o *GraphAgentReviewDto) GetAgentIdOk() (*string, bool)`

GetAgentIdOk returns a tuple with the AgentId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAgentId

`func (o *GraphAgentReviewDto) SetAgentId(v string)`

SetAgentId sets AgentId field to given value.

### HasAgentId

`func (o *GraphAgentReviewDto) HasAgentId() bool`

HasAgentId returns a boolean if a field has been set.

### GetProposal

`func (o *GraphAgentReviewDto) GetProposal() interface{}`

GetProposal returns the Proposal field if non-nil, zero value otherwise.

### GetProposalOk

`func (o *GraphAgentReviewDto) GetProposalOk() (*interface{}, bool)`

GetProposalOk returns a tuple with the Proposal field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProposal

`func (o *GraphAgentReviewDto) SetProposal(v interface{})`

SetProposal sets Proposal field to given value.

### HasProposal

`func (o *GraphAgentReviewDto) HasProposal() bool`

HasProposal returns a boolean if a field has been set.

### SetProposalNil

`func (o *GraphAgentReviewDto) SetProposalNil(b bool)`

 SetProposalNil sets the value for Proposal to be an explicit nil

### UnsetProposal
`func (o *GraphAgentReviewDto) UnsetProposal()`

UnsetProposal ensures that no value is present for Proposal, not even an explicit nil
### GetSourceChatId

`func (o *GraphAgentReviewDto) GetSourceChatId() string`

GetSourceChatId returns the SourceChatId field if non-nil, zero value otherwise.

### GetSourceChatIdOk

`func (o *GraphAgentReviewDto) GetSourceChatIdOk() (*string, bool)`

GetSourceChatIdOk returns a tuple with the SourceChatId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSourceChatId

`func (o *GraphAgentReviewDto) SetSourceChatId(v string)`

SetSourceChatId sets SourceChatId field to given value.

### HasSourceChatId

`func (o *GraphAgentReviewDto) HasSourceChatId() bool`

HasSourceChatId returns a boolean if a field has been set.

### GetSourceAutomationId

`func (o *GraphAgentReviewDto) GetSourceAutomationId() string`

GetSourceAutomationId returns the SourceAutomationId field if non-nil, zero value otherwise.

### GetSourceAutomationIdOk

`func (o *GraphAgentReviewDto) GetSourceAutomationIdOk() (*string, bool)`

GetSourceAutomationIdOk returns a tuple with the SourceAutomationId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSourceAutomationId

`func (o *GraphAgentReviewDto) SetSourceAutomationId(v string)`

SetSourceAutomationId sets SourceAutomationId field to given value.

### HasSourceAutomationId

`func (o *GraphAgentReviewDto) HasSourceAutomationId() bool`

HasSourceAutomationId returns a boolean if a field has been set.

### GetStatus

`func (o *GraphAgentReviewDto) GetStatus() string`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *GraphAgentReviewDto) GetStatusOk() (*string, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *GraphAgentReviewDto) SetStatus(v string)`

SetStatus sets Status field to given value.

### HasStatus

`func (o *GraphAgentReviewDto) HasStatus() bool`

HasStatus returns a boolean if a field has been set.

### GetMode

`func (o *GraphAgentReviewDto) GetMode() string`

GetMode returns the Mode field if non-nil, zero value otherwise.

### GetModeOk

`func (o *GraphAgentReviewDto) GetModeOk() (*string, bool)`

GetModeOk returns a tuple with the Mode field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMode

`func (o *GraphAgentReviewDto) SetMode(v string)`

SetMode sets Mode field to given value.

### HasMode

`func (o *GraphAgentReviewDto) HasMode() bool`

HasMode returns a boolean if a field has been set.

### GetCreatedAt

`func (o *GraphAgentReviewDto) GetCreatedAt() string`

GetCreatedAt returns the CreatedAt field if non-nil, zero value otherwise.

### GetCreatedAtOk

`func (o *GraphAgentReviewDto) GetCreatedAtOk() (*string, bool)`

GetCreatedAtOk returns a tuple with the CreatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedAt

`func (o *GraphAgentReviewDto) SetCreatedAt(v string)`

SetCreatedAt sets CreatedAt field to given value.

### HasCreatedAt

`func (o *GraphAgentReviewDto) HasCreatedAt() bool`

HasCreatedAt returns a boolean if a field has been set.

### GetDecidedAt

`func (o *GraphAgentReviewDto) GetDecidedAt() string`

GetDecidedAt returns the DecidedAt field if non-nil, zero value otherwise.

### GetDecidedAtOk

`func (o *GraphAgentReviewDto) GetDecidedAtOk() (*string, bool)`

GetDecidedAtOk returns a tuple with the DecidedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDecidedAt

`func (o *GraphAgentReviewDto) SetDecidedAt(v string)`

SetDecidedAt sets DecidedAt field to given value.

### HasDecidedAt

`func (o *GraphAgentReviewDto) HasDecidedAt() bool`

HasDecidedAt returns a boolean if a field has been set.

### GetDecidedBy

`func (o *GraphAgentReviewDto) GetDecidedBy() string`

GetDecidedBy returns the DecidedBy field if non-nil, zero value otherwise.

### GetDecidedByOk

`func (o *GraphAgentReviewDto) GetDecidedByOk() (*string, bool)`

GetDecidedByOk returns a tuple with the DecidedBy field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDecidedBy

`func (o *GraphAgentReviewDto) SetDecidedBy(v string)`

SetDecidedBy sets DecidedBy field to given value.

### HasDecidedBy

`func (o *GraphAgentReviewDto) HasDecidedBy() bool`

HasDecidedBy returns a boolean if a field has been set.

### GetAutomationId

`func (o *GraphAgentReviewDto) GetAutomationId() string`

GetAutomationId returns the AutomationId field if non-nil, zero value otherwise.

### GetAutomationIdOk

`func (o *GraphAgentReviewDto) GetAutomationIdOk() (*string, bool)`

GetAutomationIdOk returns a tuple with the AutomationId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAutomationId

`func (o *GraphAgentReviewDto) SetAutomationId(v string)`

SetAutomationId sets AutomationId field to given value.

### HasAutomationId

`func (o *GraphAgentReviewDto) HasAutomationId() bool`

HasAutomationId returns a boolean if a field has been set.

### GetMessage

`func (o *GraphAgentReviewDto) GetMessage() string`

GetMessage returns the Message field if non-nil, zero value otherwise.

### GetMessageOk

`func (o *GraphAgentReviewDto) GetMessageOk() (*string, bool)`

GetMessageOk returns a tuple with the Message field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMessage

`func (o *GraphAgentReviewDto) SetMessage(v string)`

SetMessage sets Message field to given value.

### HasMessage

`func (o *GraphAgentReviewDto) HasMessage() bool`

HasMessage returns a boolean if a field has been set.

### GetClaimToken

`func (o *GraphAgentReviewDto) GetClaimToken() string`

GetClaimToken returns the ClaimToken field if non-nil, zero value otherwise.

### GetClaimTokenOk

`func (o *GraphAgentReviewDto) GetClaimTokenOk() (*string, bool)`

GetClaimTokenOk returns a tuple with the ClaimToken field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClaimToken

`func (o *GraphAgentReviewDto) SetClaimToken(v string)`

SetClaimToken sets ClaimToken field to given value.

### HasClaimToken

`func (o *GraphAgentReviewDto) HasClaimToken() bool`

HasClaimToken returns a boolean if a field has been set.

### GetRollback

`func (o *GraphAgentReviewDto) GetRollback() RollbackDto`

GetRollback returns the Rollback field if non-nil, zero value otherwise.

### GetRollbackOk

`func (o *GraphAgentReviewDto) GetRollbackOk() (*RollbackDto, bool)`

GetRollbackOk returns a tuple with the Rollback field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRollback

`func (o *GraphAgentReviewDto) SetRollback(v RollbackDto)`

SetRollback sets Rollback field to given value.

### HasRollback

`func (o *GraphAgentReviewDto) HasRollback() bool`

HasRollback returns a boolean if a field has been set.

### GetSourceAnalysisId

`func (o *GraphAgentReviewDto) GetSourceAnalysisId() string`

GetSourceAnalysisId returns the SourceAnalysisId field if non-nil, zero value otherwise.

### GetSourceAnalysisIdOk

`func (o *GraphAgentReviewDto) GetSourceAnalysisIdOk() (*string, bool)`

GetSourceAnalysisIdOk returns a tuple with the SourceAnalysisId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSourceAnalysisId

`func (o *GraphAgentReviewDto) SetSourceAnalysisId(v string)`

SetSourceAnalysisId sets SourceAnalysisId field to given value.

### HasSourceAnalysisId

`func (o *GraphAgentReviewDto) HasSourceAnalysisId() bool`

HasSourceAnalysisId returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


