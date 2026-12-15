# ProposalImpact

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**BaselineEpisodes** | Pointer to **int32** |  | [optional] 
**ProposedEpisodes** | Pointer to **int32** |  | [optional] 
**WindowDays** | **int32** |  | 
**EvidenceIndex** | Pointer to **int32** |  | [optional] 
**Method** | **string** |  | 
**Source** | Pointer to **string** | Server estimates use historical-replay-v1 | [optional] 
**Status** | Pointer to **string** |  | [optional] 
**MeasuredAt** | Pointer to **time.Time** |  | [optional] 
**WindowStart** | Pointer to **time.Time** |  | [optional] 
**WindowEnd** | Pointer to **time.Time** |  | [optional] 
**Coverage** | Pointer to **float32** |  | [optional] 
**SeriesCount** | Pointer to **int32** |  | [optional] 
**ExcludedSeriesCount** | Pointer to **int32** |  | [optional] 
**Queries** | Pointer to **[]string** |  | [optional] 

## Methods

### NewProposalImpact

`func NewProposalImpact(windowDays int32, method string, ) *ProposalImpact`

NewProposalImpact instantiates a new ProposalImpact object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewProposalImpactWithDefaults

`func NewProposalImpactWithDefaults() *ProposalImpact`

NewProposalImpactWithDefaults instantiates a new ProposalImpact object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetBaselineEpisodes

`func (o *ProposalImpact) GetBaselineEpisodes() int32`

GetBaselineEpisodes returns the BaselineEpisodes field if non-nil, zero value otherwise.

### GetBaselineEpisodesOk

`func (o *ProposalImpact) GetBaselineEpisodesOk() (*int32, bool)`

GetBaselineEpisodesOk returns a tuple with the BaselineEpisodes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBaselineEpisodes

`func (o *ProposalImpact) SetBaselineEpisodes(v int32)`

SetBaselineEpisodes sets BaselineEpisodes field to given value.

### HasBaselineEpisodes

`func (o *ProposalImpact) HasBaselineEpisodes() bool`

HasBaselineEpisodes returns a boolean if a field has been set.

### GetProposedEpisodes

`func (o *ProposalImpact) GetProposedEpisodes() int32`

GetProposedEpisodes returns the ProposedEpisodes field if non-nil, zero value otherwise.

### GetProposedEpisodesOk

`func (o *ProposalImpact) GetProposedEpisodesOk() (*int32, bool)`

GetProposedEpisodesOk returns a tuple with the ProposedEpisodes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProposedEpisodes

`func (o *ProposalImpact) SetProposedEpisodes(v int32)`

SetProposedEpisodes sets ProposedEpisodes field to given value.

### HasProposedEpisodes

`func (o *ProposalImpact) HasProposedEpisodes() bool`

HasProposedEpisodes returns a boolean if a field has been set.

### GetWindowDays

`func (o *ProposalImpact) GetWindowDays() int32`

GetWindowDays returns the WindowDays field if non-nil, zero value otherwise.

### GetWindowDaysOk

`func (o *ProposalImpact) GetWindowDaysOk() (*int32, bool)`

GetWindowDaysOk returns a tuple with the WindowDays field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWindowDays

`func (o *ProposalImpact) SetWindowDays(v int32)`

SetWindowDays sets WindowDays field to given value.


### GetEvidenceIndex

`func (o *ProposalImpact) GetEvidenceIndex() int32`

GetEvidenceIndex returns the EvidenceIndex field if non-nil, zero value otherwise.

### GetEvidenceIndexOk

`func (o *ProposalImpact) GetEvidenceIndexOk() (*int32, bool)`

GetEvidenceIndexOk returns a tuple with the EvidenceIndex field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEvidenceIndex

`func (o *ProposalImpact) SetEvidenceIndex(v int32)`

SetEvidenceIndex sets EvidenceIndex field to given value.

### HasEvidenceIndex

`func (o *ProposalImpact) HasEvidenceIndex() bool`

HasEvidenceIndex returns a boolean if a field has been set.

### GetMethod

`func (o *ProposalImpact) GetMethod() string`

GetMethod returns the Method field if non-nil, zero value otherwise.

### GetMethodOk

`func (o *ProposalImpact) GetMethodOk() (*string, bool)`

GetMethodOk returns a tuple with the Method field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMethod

`func (o *ProposalImpact) SetMethod(v string)`

SetMethod sets Method field to given value.


### GetSource

`func (o *ProposalImpact) GetSource() string`

GetSource returns the Source field if non-nil, zero value otherwise.

### GetSourceOk

`func (o *ProposalImpact) GetSourceOk() (*string, bool)`

GetSourceOk returns a tuple with the Source field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSource

`func (o *ProposalImpact) SetSource(v string)`

SetSource sets Source field to given value.

### HasSource

`func (o *ProposalImpact) HasSource() bool`

HasSource returns a boolean if a field has been set.

### GetStatus

`func (o *ProposalImpact) GetStatus() string`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *ProposalImpact) GetStatusOk() (*string, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *ProposalImpact) SetStatus(v string)`

SetStatus sets Status field to given value.

### HasStatus

`func (o *ProposalImpact) HasStatus() bool`

HasStatus returns a boolean if a field has been set.

### GetMeasuredAt

`func (o *ProposalImpact) GetMeasuredAt() time.Time`

GetMeasuredAt returns the MeasuredAt field if non-nil, zero value otherwise.

### GetMeasuredAtOk

`func (o *ProposalImpact) GetMeasuredAtOk() (*time.Time, bool)`

GetMeasuredAtOk returns a tuple with the MeasuredAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMeasuredAt

`func (o *ProposalImpact) SetMeasuredAt(v time.Time)`

SetMeasuredAt sets MeasuredAt field to given value.

### HasMeasuredAt

`func (o *ProposalImpact) HasMeasuredAt() bool`

HasMeasuredAt returns a boolean if a field has been set.

### GetWindowStart

`func (o *ProposalImpact) GetWindowStart() time.Time`

GetWindowStart returns the WindowStart field if non-nil, zero value otherwise.

### GetWindowStartOk

`func (o *ProposalImpact) GetWindowStartOk() (*time.Time, bool)`

GetWindowStartOk returns a tuple with the WindowStart field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWindowStart

`func (o *ProposalImpact) SetWindowStart(v time.Time)`

SetWindowStart sets WindowStart field to given value.

### HasWindowStart

`func (o *ProposalImpact) HasWindowStart() bool`

HasWindowStart returns a boolean if a field has been set.

### GetWindowEnd

`func (o *ProposalImpact) GetWindowEnd() time.Time`

GetWindowEnd returns the WindowEnd field if non-nil, zero value otherwise.

### GetWindowEndOk

`func (o *ProposalImpact) GetWindowEndOk() (*time.Time, bool)`

GetWindowEndOk returns a tuple with the WindowEnd field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWindowEnd

`func (o *ProposalImpact) SetWindowEnd(v time.Time)`

SetWindowEnd sets WindowEnd field to given value.

### HasWindowEnd

`func (o *ProposalImpact) HasWindowEnd() bool`

HasWindowEnd returns a boolean if a field has been set.

### GetCoverage

`func (o *ProposalImpact) GetCoverage() float32`

GetCoverage returns the Coverage field if non-nil, zero value otherwise.

### GetCoverageOk

`func (o *ProposalImpact) GetCoverageOk() (*float32, bool)`

GetCoverageOk returns a tuple with the Coverage field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCoverage

`func (o *ProposalImpact) SetCoverage(v float32)`

SetCoverage sets Coverage field to given value.

### HasCoverage

`func (o *ProposalImpact) HasCoverage() bool`

HasCoverage returns a boolean if a field has been set.

### GetSeriesCount

`func (o *ProposalImpact) GetSeriesCount() int32`

GetSeriesCount returns the SeriesCount field if non-nil, zero value otherwise.

### GetSeriesCountOk

`func (o *ProposalImpact) GetSeriesCountOk() (*int32, bool)`

GetSeriesCountOk returns a tuple with the SeriesCount field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSeriesCount

`func (o *ProposalImpact) SetSeriesCount(v int32)`

SetSeriesCount sets SeriesCount field to given value.

### HasSeriesCount

`func (o *ProposalImpact) HasSeriesCount() bool`

HasSeriesCount returns a boolean if a field has been set.

### GetExcludedSeriesCount

`func (o *ProposalImpact) GetExcludedSeriesCount() int32`

GetExcludedSeriesCount returns the ExcludedSeriesCount field if non-nil, zero value otherwise.

### GetExcludedSeriesCountOk

`func (o *ProposalImpact) GetExcludedSeriesCountOk() (*int32, bool)`

GetExcludedSeriesCountOk returns a tuple with the ExcludedSeriesCount field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetExcludedSeriesCount

`func (o *ProposalImpact) SetExcludedSeriesCount(v int32)`

SetExcludedSeriesCount sets ExcludedSeriesCount field to given value.

### HasExcludedSeriesCount

`func (o *ProposalImpact) HasExcludedSeriesCount() bool`

HasExcludedSeriesCount returns a boolean if a field has been set.

### GetQueries

`func (o *ProposalImpact) GetQueries() []string`

GetQueries returns the Queries field if non-nil, zero value otherwise.

### GetQueriesOk

`func (o *ProposalImpact) GetQueriesOk() (*[]string, bool)`

GetQueriesOk returns a tuple with the Queries field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetQueries

`func (o *ProposalImpact) SetQueries(v []string)`

SetQueries sets Queries field to given value.

### HasQueries

`func (o *ProposalImpact) HasQueries() bool`

HasQueries returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


