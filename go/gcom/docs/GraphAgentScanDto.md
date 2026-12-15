# GraphAgentScanDto

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AgentId** | Pointer to **string** |  | [optional] 
**Status** | Pointer to **string** |  | [optional] 
**ChatId** | Pointer to **string** |  | [optional] 
**Summary** | Pointer to **string** |  | [optional] 
**StartedAt** | Pointer to **string** |  | [optional] 
**FinishedAt** | Pointer to **string** |  | [optional] 
**CompletedRuns** | Pointer to **int32** |  | [optional] 
**ClaimToken** | Pointer to **string** |  | [optional] 
**DiscoveryAutomationId** | Pointer to **string** |  | [optional] 
**ScheduleClaimToken** | Pointer to **string** |  | [optional] 
**ScheduleClaimedAt** | Pointer to **string** |  | [optional] 
**AnalysisId** | Pointer to **string** |  | [optional] 

## Methods

### NewGraphAgentScanDto

`func NewGraphAgentScanDto() *GraphAgentScanDto`

NewGraphAgentScanDto instantiates a new GraphAgentScanDto object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewGraphAgentScanDtoWithDefaults

`func NewGraphAgentScanDtoWithDefaults() *GraphAgentScanDto`

NewGraphAgentScanDtoWithDefaults instantiates a new GraphAgentScanDto object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetAgentId

`func (o *GraphAgentScanDto) GetAgentId() string`

GetAgentId returns the AgentId field if non-nil, zero value otherwise.

### GetAgentIdOk

`func (o *GraphAgentScanDto) GetAgentIdOk() (*string, bool)`

GetAgentIdOk returns a tuple with the AgentId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAgentId

`func (o *GraphAgentScanDto) SetAgentId(v string)`

SetAgentId sets AgentId field to given value.

### HasAgentId

`func (o *GraphAgentScanDto) HasAgentId() bool`

HasAgentId returns a boolean if a field has been set.

### GetStatus

`func (o *GraphAgentScanDto) GetStatus() string`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *GraphAgentScanDto) GetStatusOk() (*string, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *GraphAgentScanDto) SetStatus(v string)`

SetStatus sets Status field to given value.

### HasStatus

`func (o *GraphAgentScanDto) HasStatus() bool`

HasStatus returns a boolean if a field has been set.

### GetChatId

`func (o *GraphAgentScanDto) GetChatId() string`

GetChatId returns the ChatId field if non-nil, zero value otherwise.

### GetChatIdOk

`func (o *GraphAgentScanDto) GetChatIdOk() (*string, bool)`

GetChatIdOk returns a tuple with the ChatId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetChatId

`func (o *GraphAgentScanDto) SetChatId(v string)`

SetChatId sets ChatId field to given value.

### HasChatId

`func (o *GraphAgentScanDto) HasChatId() bool`

HasChatId returns a boolean if a field has been set.

### GetSummary

`func (o *GraphAgentScanDto) GetSummary() string`

GetSummary returns the Summary field if non-nil, zero value otherwise.

### GetSummaryOk

`func (o *GraphAgentScanDto) GetSummaryOk() (*string, bool)`

GetSummaryOk returns a tuple with the Summary field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSummary

`func (o *GraphAgentScanDto) SetSummary(v string)`

SetSummary sets Summary field to given value.

### HasSummary

`func (o *GraphAgentScanDto) HasSummary() bool`

HasSummary returns a boolean if a field has been set.

### GetStartedAt

`func (o *GraphAgentScanDto) GetStartedAt() string`

GetStartedAt returns the StartedAt field if non-nil, zero value otherwise.

### GetStartedAtOk

`func (o *GraphAgentScanDto) GetStartedAtOk() (*string, bool)`

GetStartedAtOk returns a tuple with the StartedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStartedAt

`func (o *GraphAgentScanDto) SetStartedAt(v string)`

SetStartedAt sets StartedAt field to given value.

### HasStartedAt

`func (o *GraphAgentScanDto) HasStartedAt() bool`

HasStartedAt returns a boolean if a field has been set.

### GetFinishedAt

`func (o *GraphAgentScanDto) GetFinishedAt() string`

GetFinishedAt returns the FinishedAt field if non-nil, zero value otherwise.

### GetFinishedAtOk

`func (o *GraphAgentScanDto) GetFinishedAtOk() (*string, bool)`

GetFinishedAtOk returns a tuple with the FinishedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFinishedAt

`func (o *GraphAgentScanDto) SetFinishedAt(v string)`

SetFinishedAt sets FinishedAt field to given value.

### HasFinishedAt

`func (o *GraphAgentScanDto) HasFinishedAt() bool`

HasFinishedAt returns a boolean if a field has been set.

### GetCompletedRuns

`func (o *GraphAgentScanDto) GetCompletedRuns() int32`

GetCompletedRuns returns the CompletedRuns field if non-nil, zero value otherwise.

### GetCompletedRunsOk

`func (o *GraphAgentScanDto) GetCompletedRunsOk() (*int32, bool)`

GetCompletedRunsOk returns a tuple with the CompletedRuns field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCompletedRuns

`func (o *GraphAgentScanDto) SetCompletedRuns(v int32)`

SetCompletedRuns sets CompletedRuns field to given value.

### HasCompletedRuns

`func (o *GraphAgentScanDto) HasCompletedRuns() bool`

HasCompletedRuns returns a boolean if a field has been set.

### GetClaimToken

`func (o *GraphAgentScanDto) GetClaimToken() string`

GetClaimToken returns the ClaimToken field if non-nil, zero value otherwise.

### GetClaimTokenOk

`func (o *GraphAgentScanDto) GetClaimTokenOk() (*string, bool)`

GetClaimTokenOk returns a tuple with the ClaimToken field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClaimToken

`func (o *GraphAgentScanDto) SetClaimToken(v string)`

SetClaimToken sets ClaimToken field to given value.

### HasClaimToken

`func (o *GraphAgentScanDto) HasClaimToken() bool`

HasClaimToken returns a boolean if a field has been set.

### GetDiscoveryAutomationId

`func (o *GraphAgentScanDto) GetDiscoveryAutomationId() string`

GetDiscoveryAutomationId returns the DiscoveryAutomationId field if non-nil, zero value otherwise.

### GetDiscoveryAutomationIdOk

`func (o *GraphAgentScanDto) GetDiscoveryAutomationIdOk() (*string, bool)`

GetDiscoveryAutomationIdOk returns a tuple with the DiscoveryAutomationId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDiscoveryAutomationId

`func (o *GraphAgentScanDto) SetDiscoveryAutomationId(v string)`

SetDiscoveryAutomationId sets DiscoveryAutomationId field to given value.

### HasDiscoveryAutomationId

`func (o *GraphAgentScanDto) HasDiscoveryAutomationId() bool`

HasDiscoveryAutomationId returns a boolean if a field has been set.

### GetScheduleClaimToken

`func (o *GraphAgentScanDto) GetScheduleClaimToken() string`

GetScheduleClaimToken returns the ScheduleClaimToken field if non-nil, zero value otherwise.

### GetScheduleClaimTokenOk

`func (o *GraphAgentScanDto) GetScheduleClaimTokenOk() (*string, bool)`

GetScheduleClaimTokenOk returns a tuple with the ScheduleClaimToken field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetScheduleClaimToken

`func (o *GraphAgentScanDto) SetScheduleClaimToken(v string)`

SetScheduleClaimToken sets ScheduleClaimToken field to given value.

### HasScheduleClaimToken

`func (o *GraphAgentScanDto) HasScheduleClaimToken() bool`

HasScheduleClaimToken returns a boolean if a field has been set.

### GetScheduleClaimedAt

`func (o *GraphAgentScanDto) GetScheduleClaimedAt() string`

GetScheduleClaimedAt returns the ScheduleClaimedAt field if non-nil, zero value otherwise.

### GetScheduleClaimedAtOk

`func (o *GraphAgentScanDto) GetScheduleClaimedAtOk() (*string, bool)`

GetScheduleClaimedAtOk returns a tuple with the ScheduleClaimedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetScheduleClaimedAt

`func (o *GraphAgentScanDto) SetScheduleClaimedAt(v string)`

SetScheduleClaimedAt sets ScheduleClaimedAt field to given value.

### HasScheduleClaimedAt

`func (o *GraphAgentScanDto) HasScheduleClaimedAt() bool`

HasScheduleClaimedAt returns a boolean if a field has been set.

### GetAnalysisId

`func (o *GraphAgentScanDto) GetAnalysisId() string`

GetAnalysisId returns the AnalysisId field if non-nil, zero value otherwise.

### GetAnalysisIdOk

`func (o *GraphAgentScanDto) GetAnalysisIdOk() (*string, bool)`

GetAnalysisIdOk returns a tuple with the AnalysisId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAnalysisId

`func (o *GraphAgentScanDto) SetAnalysisId(v string)`

SetAnalysisId sets AnalysisId field to given value.

### HasAnalysisId

`func (o *GraphAgentScanDto) HasAnalysisId() bool`

HasAnalysisId returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


