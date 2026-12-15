# ImpactDto

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**BaselineEpisodes** | Pointer to **int32** |  | [optional] 
**ProposedEpisodes** | Pointer to **int32** |  | [optional] 
**WindowDays** | Pointer to **int32** |  | [optional] 
**EvidenceIndex** | Pointer to **int32** |  | [optional] 
**Method** | Pointer to **string** |  | [optional] 
**Source** | Pointer to **string** |  | [optional] 
**Status** | Pointer to **string** |  | [optional] 
**MeasuredAt** | Pointer to **string** |  | [optional] 
**WindowStart** | Pointer to **string** |  | [optional] 
**WindowEnd** | Pointer to **string** |  | [optional] 
**Coverage** | Pointer to **float64** |  | [optional] 
**SeriesCount** | Pointer to **int32** |  | [optional] 
**ExcludedSeriesCount** | Pointer to **int32** |  | [optional] 
**Queries** | Pointer to **[]string** |  | [optional] 

## Methods

### NewImpactDto

`func NewImpactDto() *ImpactDto`

NewImpactDto instantiates a new ImpactDto object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewImpactDtoWithDefaults

`func NewImpactDtoWithDefaults() *ImpactDto`

NewImpactDtoWithDefaults instantiates a new ImpactDto object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetBaselineEpisodes

`func (o *ImpactDto) GetBaselineEpisodes() int32`

GetBaselineEpisodes returns the BaselineEpisodes field if non-nil, zero value otherwise.

### GetBaselineEpisodesOk

`func (o *ImpactDto) GetBaselineEpisodesOk() (*int32, bool)`

GetBaselineEpisodesOk returns a tuple with the BaselineEpisodes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBaselineEpisodes

`func (o *ImpactDto) SetBaselineEpisodes(v int32)`

SetBaselineEpisodes sets BaselineEpisodes field to given value.

### HasBaselineEpisodes

`func (o *ImpactDto) HasBaselineEpisodes() bool`

HasBaselineEpisodes returns a boolean if a field has been set.

### GetProposedEpisodes

`func (o *ImpactDto) GetProposedEpisodes() int32`

GetProposedEpisodes returns the ProposedEpisodes field if non-nil, zero value otherwise.

### GetProposedEpisodesOk

`func (o *ImpactDto) GetProposedEpisodesOk() (*int32, bool)`

GetProposedEpisodesOk returns a tuple with the ProposedEpisodes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProposedEpisodes

`func (o *ImpactDto) SetProposedEpisodes(v int32)`

SetProposedEpisodes sets ProposedEpisodes field to given value.

### HasProposedEpisodes

`func (o *ImpactDto) HasProposedEpisodes() bool`

HasProposedEpisodes returns a boolean if a field has been set.

### GetWindowDays

`func (o *ImpactDto) GetWindowDays() int32`

GetWindowDays returns the WindowDays field if non-nil, zero value otherwise.

### GetWindowDaysOk

`func (o *ImpactDto) GetWindowDaysOk() (*int32, bool)`

GetWindowDaysOk returns a tuple with the WindowDays field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWindowDays

`func (o *ImpactDto) SetWindowDays(v int32)`

SetWindowDays sets WindowDays field to given value.

### HasWindowDays

`func (o *ImpactDto) HasWindowDays() bool`

HasWindowDays returns a boolean if a field has been set.

### GetEvidenceIndex

`func (o *ImpactDto) GetEvidenceIndex() int32`

GetEvidenceIndex returns the EvidenceIndex field if non-nil, zero value otherwise.

### GetEvidenceIndexOk

`func (o *ImpactDto) GetEvidenceIndexOk() (*int32, bool)`

GetEvidenceIndexOk returns a tuple with the EvidenceIndex field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEvidenceIndex

`func (o *ImpactDto) SetEvidenceIndex(v int32)`

SetEvidenceIndex sets EvidenceIndex field to given value.

### HasEvidenceIndex

`func (o *ImpactDto) HasEvidenceIndex() bool`

HasEvidenceIndex returns a boolean if a field has been set.

### GetMethod

`func (o *ImpactDto) GetMethod() string`

GetMethod returns the Method field if non-nil, zero value otherwise.

### GetMethodOk

`func (o *ImpactDto) GetMethodOk() (*string, bool)`

GetMethodOk returns a tuple with the Method field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMethod

`func (o *ImpactDto) SetMethod(v string)`

SetMethod sets Method field to given value.

### HasMethod

`func (o *ImpactDto) HasMethod() bool`

HasMethod returns a boolean if a field has been set.

### GetSource

`func (o *ImpactDto) GetSource() string`

GetSource returns the Source field if non-nil, zero value otherwise.

### GetSourceOk

`func (o *ImpactDto) GetSourceOk() (*string, bool)`

GetSourceOk returns a tuple with the Source field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSource

`func (o *ImpactDto) SetSource(v string)`

SetSource sets Source field to given value.

### HasSource

`func (o *ImpactDto) HasSource() bool`

HasSource returns a boolean if a field has been set.

### GetStatus

`func (o *ImpactDto) GetStatus() string`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *ImpactDto) GetStatusOk() (*string, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *ImpactDto) SetStatus(v string)`

SetStatus sets Status field to given value.

### HasStatus

`func (o *ImpactDto) HasStatus() bool`

HasStatus returns a boolean if a field has been set.

### GetMeasuredAt

`func (o *ImpactDto) GetMeasuredAt() string`

GetMeasuredAt returns the MeasuredAt field if non-nil, zero value otherwise.

### GetMeasuredAtOk

`func (o *ImpactDto) GetMeasuredAtOk() (*string, bool)`

GetMeasuredAtOk returns a tuple with the MeasuredAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMeasuredAt

`func (o *ImpactDto) SetMeasuredAt(v string)`

SetMeasuredAt sets MeasuredAt field to given value.

### HasMeasuredAt

`func (o *ImpactDto) HasMeasuredAt() bool`

HasMeasuredAt returns a boolean if a field has been set.

### GetWindowStart

`func (o *ImpactDto) GetWindowStart() string`

GetWindowStart returns the WindowStart field if non-nil, zero value otherwise.

### GetWindowStartOk

`func (o *ImpactDto) GetWindowStartOk() (*string, bool)`

GetWindowStartOk returns a tuple with the WindowStart field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWindowStart

`func (o *ImpactDto) SetWindowStart(v string)`

SetWindowStart sets WindowStart field to given value.

### HasWindowStart

`func (o *ImpactDto) HasWindowStart() bool`

HasWindowStart returns a boolean if a field has been set.

### GetWindowEnd

`func (o *ImpactDto) GetWindowEnd() string`

GetWindowEnd returns the WindowEnd field if non-nil, zero value otherwise.

### GetWindowEndOk

`func (o *ImpactDto) GetWindowEndOk() (*string, bool)`

GetWindowEndOk returns a tuple with the WindowEnd field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWindowEnd

`func (o *ImpactDto) SetWindowEnd(v string)`

SetWindowEnd sets WindowEnd field to given value.

### HasWindowEnd

`func (o *ImpactDto) HasWindowEnd() bool`

HasWindowEnd returns a boolean if a field has been set.

### GetCoverage

`func (o *ImpactDto) GetCoverage() float64`

GetCoverage returns the Coverage field if non-nil, zero value otherwise.

### GetCoverageOk

`func (o *ImpactDto) GetCoverageOk() (*float64, bool)`

GetCoverageOk returns a tuple with the Coverage field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCoverage

`func (o *ImpactDto) SetCoverage(v float64)`

SetCoverage sets Coverage field to given value.

### HasCoverage

`func (o *ImpactDto) HasCoverage() bool`

HasCoverage returns a boolean if a field has been set.

### GetSeriesCount

`func (o *ImpactDto) GetSeriesCount() int32`

GetSeriesCount returns the SeriesCount field if non-nil, zero value otherwise.

### GetSeriesCountOk

`func (o *ImpactDto) GetSeriesCountOk() (*int32, bool)`

GetSeriesCountOk returns a tuple with the SeriesCount field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSeriesCount

`func (o *ImpactDto) SetSeriesCount(v int32)`

SetSeriesCount sets SeriesCount field to given value.

### HasSeriesCount

`func (o *ImpactDto) HasSeriesCount() bool`

HasSeriesCount returns a boolean if a field has been set.

### GetExcludedSeriesCount

`func (o *ImpactDto) GetExcludedSeriesCount() int32`

GetExcludedSeriesCount returns the ExcludedSeriesCount field if non-nil, zero value otherwise.

### GetExcludedSeriesCountOk

`func (o *ImpactDto) GetExcludedSeriesCountOk() (*int32, bool)`

GetExcludedSeriesCountOk returns a tuple with the ExcludedSeriesCount field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetExcludedSeriesCount

`func (o *ImpactDto) SetExcludedSeriesCount(v int32)`

SetExcludedSeriesCount sets ExcludedSeriesCount field to given value.

### HasExcludedSeriesCount

`func (o *ImpactDto) HasExcludedSeriesCount() bool`

HasExcludedSeriesCount returns a boolean if a field has been set.

### GetQueries

`func (o *ImpactDto) GetQueries() []string`

GetQueries returns the Queries field if non-nil, zero value otherwise.

### GetQueriesOk

`func (o *ImpactDto) GetQueriesOk() (*[]string, bool)`

GetQueriesOk returns a tuple with the Queries field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetQueries

`func (o *ImpactDto) SetQueries(v []string)`

SetQueries sets Queries field to given value.

### HasQueries

`func (o *ImpactDto) HasQueries() bool`

HasQueries returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


