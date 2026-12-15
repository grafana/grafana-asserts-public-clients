# DiscoveryReport

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Version** | [**GraphAgentDiscoveryVersion**](GraphAgentDiscoveryVersion.md) |  | 
**AgentId** | [**GraphAgentDiscoveryAgentId**](GraphAgentDiscoveryAgentId.md) |  | 
**Summary** | **string** |  | 
**SourceChatId** | Pointer to **string** |  | [optional] 
**SourceAnalysisId** | Pointer to **string** | Must equal the owned scan analysisId. Used only for SDK results without a public Assistant chat receipt. | [optional] 
**SourceAutomationId** | Pointer to **string** |  | [optional] 
**ClaimToken** | Pointer to **string** | Required for interactive reports. Use the token returned when starting the scan. Omit for automation reports. | [optional] 
**RecheckedReviewIds** | Pointer to **[]string** | Expired pending recommendations explicitly reassessed with fresh evidence. In an owned one-time scan, an expired recommendation listed here but not renewed in suggestions is withdrawn. Omit IDs when evidence is unavailable. Fresh, decided, concurrent, and other-agent recommendations are never withdrawn. | [optional] 
**Suggestions** | [**[]Proposal**](Proposal.md) |  | 

## Methods

### NewDiscoveryReport

`func NewDiscoveryReport(version GraphAgentDiscoveryVersion, agentId GraphAgentDiscoveryAgentId, summary string, suggestions []Proposal, ) *DiscoveryReport`

NewDiscoveryReport instantiates a new DiscoveryReport object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewDiscoveryReportWithDefaults

`func NewDiscoveryReportWithDefaults() *DiscoveryReport`

NewDiscoveryReportWithDefaults instantiates a new DiscoveryReport object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetVersion

`func (o *DiscoveryReport) GetVersion() GraphAgentDiscoveryVersion`

GetVersion returns the Version field if non-nil, zero value otherwise.

### GetVersionOk

`func (o *DiscoveryReport) GetVersionOk() (*GraphAgentDiscoveryVersion, bool)`

GetVersionOk returns a tuple with the Version field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVersion

`func (o *DiscoveryReport) SetVersion(v GraphAgentDiscoveryVersion)`

SetVersion sets Version field to given value.


### GetAgentId

`func (o *DiscoveryReport) GetAgentId() GraphAgentDiscoveryAgentId`

GetAgentId returns the AgentId field if non-nil, zero value otherwise.

### GetAgentIdOk

`func (o *DiscoveryReport) GetAgentIdOk() (*GraphAgentDiscoveryAgentId, bool)`

GetAgentIdOk returns a tuple with the AgentId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAgentId

`func (o *DiscoveryReport) SetAgentId(v GraphAgentDiscoveryAgentId)`

SetAgentId sets AgentId field to given value.


### GetSummary

`func (o *DiscoveryReport) GetSummary() string`

GetSummary returns the Summary field if non-nil, zero value otherwise.

### GetSummaryOk

`func (o *DiscoveryReport) GetSummaryOk() (*string, bool)`

GetSummaryOk returns a tuple with the Summary field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSummary

`func (o *DiscoveryReport) SetSummary(v string)`

SetSummary sets Summary field to given value.


### GetSourceChatId

`func (o *DiscoveryReport) GetSourceChatId() string`

GetSourceChatId returns the SourceChatId field if non-nil, zero value otherwise.

### GetSourceChatIdOk

`func (o *DiscoveryReport) GetSourceChatIdOk() (*string, bool)`

GetSourceChatIdOk returns a tuple with the SourceChatId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSourceChatId

`func (o *DiscoveryReport) SetSourceChatId(v string)`

SetSourceChatId sets SourceChatId field to given value.

### HasSourceChatId

`func (o *DiscoveryReport) HasSourceChatId() bool`

HasSourceChatId returns a boolean if a field has been set.

### GetSourceAnalysisId

`func (o *DiscoveryReport) GetSourceAnalysisId() string`

GetSourceAnalysisId returns the SourceAnalysisId field if non-nil, zero value otherwise.

### GetSourceAnalysisIdOk

`func (o *DiscoveryReport) GetSourceAnalysisIdOk() (*string, bool)`

GetSourceAnalysisIdOk returns a tuple with the SourceAnalysisId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSourceAnalysisId

`func (o *DiscoveryReport) SetSourceAnalysisId(v string)`

SetSourceAnalysisId sets SourceAnalysisId field to given value.

### HasSourceAnalysisId

`func (o *DiscoveryReport) HasSourceAnalysisId() bool`

HasSourceAnalysisId returns a boolean if a field has been set.

### GetSourceAutomationId

`func (o *DiscoveryReport) GetSourceAutomationId() string`

GetSourceAutomationId returns the SourceAutomationId field if non-nil, zero value otherwise.

### GetSourceAutomationIdOk

`func (o *DiscoveryReport) GetSourceAutomationIdOk() (*string, bool)`

GetSourceAutomationIdOk returns a tuple with the SourceAutomationId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSourceAutomationId

`func (o *DiscoveryReport) SetSourceAutomationId(v string)`

SetSourceAutomationId sets SourceAutomationId field to given value.

### HasSourceAutomationId

`func (o *DiscoveryReport) HasSourceAutomationId() bool`

HasSourceAutomationId returns a boolean if a field has been set.

### GetClaimToken

`func (o *DiscoveryReport) GetClaimToken() string`

GetClaimToken returns the ClaimToken field if non-nil, zero value otherwise.

### GetClaimTokenOk

`func (o *DiscoveryReport) GetClaimTokenOk() (*string, bool)`

GetClaimTokenOk returns a tuple with the ClaimToken field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClaimToken

`func (o *DiscoveryReport) SetClaimToken(v string)`

SetClaimToken sets ClaimToken field to given value.

### HasClaimToken

`func (o *DiscoveryReport) HasClaimToken() bool`

HasClaimToken returns a boolean if a field has been set.

### GetRecheckedReviewIds

`func (o *DiscoveryReport) GetRecheckedReviewIds() []string`

GetRecheckedReviewIds returns the RecheckedReviewIds field if non-nil, zero value otherwise.

### GetRecheckedReviewIdsOk

`func (o *DiscoveryReport) GetRecheckedReviewIdsOk() (*[]string, bool)`

GetRecheckedReviewIdsOk returns a tuple with the RecheckedReviewIds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRecheckedReviewIds

`func (o *DiscoveryReport) SetRecheckedReviewIds(v []string)`

SetRecheckedReviewIds sets RecheckedReviewIds field to given value.

### HasRecheckedReviewIds

`func (o *DiscoveryReport) HasRecheckedReviewIds() bool`

HasRecheckedReviewIds returns a boolean if a field has been set.

### GetSuggestions

`func (o *DiscoveryReport) GetSuggestions() []Proposal`

GetSuggestions returns the Suggestions field if non-nil, zero value otherwise.

### GetSuggestionsOk

`func (o *DiscoveryReport) GetSuggestionsOk() (*[]Proposal, bool)`

GetSuggestionsOk returns a tuple with the Suggestions field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSuggestions

`func (o *DiscoveryReport) SetSuggestions(v []Proposal)`

SetSuggestions sets Suggestions field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


