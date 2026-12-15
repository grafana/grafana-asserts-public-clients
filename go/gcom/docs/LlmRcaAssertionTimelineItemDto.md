# LlmRcaAssertionTimelineItemDto

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AssertionName** | Pointer to **string** |  | [optional] 
**Category** | Pointer to **string** |  | [optional] 
**AlertName** | Pointer to **string** |  | [optional] 
**Onset** | Pointer to **int64** |  | [optional] 
**Until** | Pointer to **interface{}** |  | [optional] 
**PeakSeverity** | Pointer to **string** |  | [optional] 
**Presence** | Pointer to **float64** |  | [optional] 
**HealthStates** | Pointer to [**[]LlmRcaAssertionStateDto**](LlmRcaAssertionStateDto.md) |  | [optional] 
**Labels** | Pointer to **[]map[string]string** |  | [optional] 
**NestedTimelines** | Pointer to [**[]LlmRcaAssertionTimelineItemDto**](LlmRcaAssertionTimelineItemDto.md) |  | [optional] 

## Methods

### NewLlmRcaAssertionTimelineItemDto

`func NewLlmRcaAssertionTimelineItemDto() *LlmRcaAssertionTimelineItemDto`

NewLlmRcaAssertionTimelineItemDto instantiates a new LlmRcaAssertionTimelineItemDto object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewLlmRcaAssertionTimelineItemDtoWithDefaults

`func NewLlmRcaAssertionTimelineItemDtoWithDefaults() *LlmRcaAssertionTimelineItemDto`

NewLlmRcaAssertionTimelineItemDtoWithDefaults instantiates a new LlmRcaAssertionTimelineItemDto object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetAssertionName

`func (o *LlmRcaAssertionTimelineItemDto) GetAssertionName() string`

GetAssertionName returns the AssertionName field if non-nil, zero value otherwise.

### GetAssertionNameOk

`func (o *LlmRcaAssertionTimelineItemDto) GetAssertionNameOk() (*string, bool)`

GetAssertionNameOk returns a tuple with the AssertionName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAssertionName

`func (o *LlmRcaAssertionTimelineItemDto) SetAssertionName(v string)`

SetAssertionName sets AssertionName field to given value.

### HasAssertionName

`func (o *LlmRcaAssertionTimelineItemDto) HasAssertionName() bool`

HasAssertionName returns a boolean if a field has been set.

### GetCategory

`func (o *LlmRcaAssertionTimelineItemDto) GetCategory() string`

GetCategory returns the Category field if non-nil, zero value otherwise.

### GetCategoryOk

`func (o *LlmRcaAssertionTimelineItemDto) GetCategoryOk() (*string, bool)`

GetCategoryOk returns a tuple with the Category field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCategory

`func (o *LlmRcaAssertionTimelineItemDto) SetCategory(v string)`

SetCategory sets Category field to given value.

### HasCategory

`func (o *LlmRcaAssertionTimelineItemDto) HasCategory() bool`

HasCategory returns a boolean if a field has been set.

### GetAlertName

`func (o *LlmRcaAssertionTimelineItemDto) GetAlertName() string`

GetAlertName returns the AlertName field if non-nil, zero value otherwise.

### GetAlertNameOk

`func (o *LlmRcaAssertionTimelineItemDto) GetAlertNameOk() (*string, bool)`

GetAlertNameOk returns a tuple with the AlertName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAlertName

`func (o *LlmRcaAssertionTimelineItemDto) SetAlertName(v string)`

SetAlertName sets AlertName field to given value.

### HasAlertName

`func (o *LlmRcaAssertionTimelineItemDto) HasAlertName() bool`

HasAlertName returns a boolean if a field has been set.

### GetOnset

`func (o *LlmRcaAssertionTimelineItemDto) GetOnset() int64`

GetOnset returns the Onset field if non-nil, zero value otherwise.

### GetOnsetOk

`func (o *LlmRcaAssertionTimelineItemDto) GetOnsetOk() (*int64, bool)`

GetOnsetOk returns a tuple with the Onset field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOnset

`func (o *LlmRcaAssertionTimelineItemDto) SetOnset(v int64)`

SetOnset sets Onset field to given value.

### HasOnset

`func (o *LlmRcaAssertionTimelineItemDto) HasOnset() bool`

HasOnset returns a boolean if a field has been set.

### GetUntil

`func (o *LlmRcaAssertionTimelineItemDto) GetUntil() interface{}`

GetUntil returns the Until field if non-nil, zero value otherwise.

### GetUntilOk

`func (o *LlmRcaAssertionTimelineItemDto) GetUntilOk() (*interface{}, bool)`

GetUntilOk returns a tuple with the Until field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUntil

`func (o *LlmRcaAssertionTimelineItemDto) SetUntil(v interface{})`

SetUntil sets Until field to given value.

### HasUntil

`func (o *LlmRcaAssertionTimelineItemDto) HasUntil() bool`

HasUntil returns a boolean if a field has been set.

### SetUntilNil

`func (o *LlmRcaAssertionTimelineItemDto) SetUntilNil(b bool)`

 SetUntilNil sets the value for Until to be an explicit nil

### UnsetUntil
`func (o *LlmRcaAssertionTimelineItemDto) UnsetUntil()`

UnsetUntil ensures that no value is present for Until, not even an explicit nil
### GetPeakSeverity

`func (o *LlmRcaAssertionTimelineItemDto) GetPeakSeverity() string`

GetPeakSeverity returns the PeakSeverity field if non-nil, zero value otherwise.

### GetPeakSeverityOk

`func (o *LlmRcaAssertionTimelineItemDto) GetPeakSeverityOk() (*string, bool)`

GetPeakSeverityOk returns a tuple with the PeakSeverity field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPeakSeverity

`func (o *LlmRcaAssertionTimelineItemDto) SetPeakSeverity(v string)`

SetPeakSeverity sets PeakSeverity field to given value.

### HasPeakSeverity

`func (o *LlmRcaAssertionTimelineItemDto) HasPeakSeverity() bool`

HasPeakSeverity returns a boolean if a field has been set.

### GetPresence

`func (o *LlmRcaAssertionTimelineItemDto) GetPresence() float64`

GetPresence returns the Presence field if non-nil, zero value otherwise.

### GetPresenceOk

`func (o *LlmRcaAssertionTimelineItemDto) GetPresenceOk() (*float64, bool)`

GetPresenceOk returns a tuple with the Presence field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPresence

`func (o *LlmRcaAssertionTimelineItemDto) SetPresence(v float64)`

SetPresence sets Presence field to given value.

### HasPresence

`func (o *LlmRcaAssertionTimelineItemDto) HasPresence() bool`

HasPresence returns a boolean if a field has been set.

### GetHealthStates

`func (o *LlmRcaAssertionTimelineItemDto) GetHealthStates() []LlmRcaAssertionStateDto`

GetHealthStates returns the HealthStates field if non-nil, zero value otherwise.

### GetHealthStatesOk

`func (o *LlmRcaAssertionTimelineItemDto) GetHealthStatesOk() (*[]LlmRcaAssertionStateDto, bool)`

GetHealthStatesOk returns a tuple with the HealthStates field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHealthStates

`func (o *LlmRcaAssertionTimelineItemDto) SetHealthStates(v []LlmRcaAssertionStateDto)`

SetHealthStates sets HealthStates field to given value.

### HasHealthStates

`func (o *LlmRcaAssertionTimelineItemDto) HasHealthStates() bool`

HasHealthStates returns a boolean if a field has been set.

### GetLabels

`func (o *LlmRcaAssertionTimelineItemDto) GetLabels() []map[string]string`

GetLabels returns the Labels field if non-nil, zero value otherwise.

### GetLabelsOk

`func (o *LlmRcaAssertionTimelineItemDto) GetLabelsOk() (*[]map[string]string, bool)`

GetLabelsOk returns a tuple with the Labels field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLabels

`func (o *LlmRcaAssertionTimelineItemDto) SetLabels(v []map[string]string)`

SetLabels sets Labels field to given value.

### HasLabels

`func (o *LlmRcaAssertionTimelineItemDto) HasLabels() bool`

HasLabels returns a boolean if a field has been set.

### GetNestedTimelines

`func (o *LlmRcaAssertionTimelineItemDto) GetNestedTimelines() []LlmRcaAssertionTimelineItemDto`

GetNestedTimelines returns the NestedTimelines field if non-nil, zero value otherwise.

### GetNestedTimelinesOk

`func (o *LlmRcaAssertionTimelineItemDto) GetNestedTimelinesOk() (*[]LlmRcaAssertionTimelineItemDto, bool)`

GetNestedTimelinesOk returns a tuple with the NestedTimelines field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNestedTimelines

`func (o *LlmRcaAssertionTimelineItemDto) SetNestedTimelines(v []LlmRcaAssertionTimelineItemDto)`

SetNestedTimelines sets NestedTimelines field to given value.

### HasNestedTimelines

`func (o *LlmRcaAssertionTimelineItemDto) HasNestedTimelines() bool`

HasNestedTimelines returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


