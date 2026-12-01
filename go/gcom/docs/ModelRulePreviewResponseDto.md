# ModelRulePreviewResponseDto

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**EvaluatedAt** | Pointer to **int64** |  | [optional] 
**Status** | Pointer to **string** |  | [optional] 
**QueriesExecuted** | Pointer to **int32** |  | [optional] 
**Entities** | Pointer to [**[]EntityPreviewDto**](EntityPreviewDto.md) |  | [optional] 
**Warnings** | Pointer to **[]string** |  | [optional] 

## Methods

### NewModelRulePreviewResponseDto

`func NewModelRulePreviewResponseDto() *ModelRulePreviewResponseDto`

NewModelRulePreviewResponseDto instantiates a new ModelRulePreviewResponseDto object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewModelRulePreviewResponseDtoWithDefaults

`func NewModelRulePreviewResponseDtoWithDefaults() *ModelRulePreviewResponseDto`

NewModelRulePreviewResponseDtoWithDefaults instantiates a new ModelRulePreviewResponseDto object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetEvaluatedAt

`func (o *ModelRulePreviewResponseDto) GetEvaluatedAt() int64`

GetEvaluatedAt returns the EvaluatedAt field if non-nil, zero value otherwise.

### GetEvaluatedAtOk

`func (o *ModelRulePreviewResponseDto) GetEvaluatedAtOk() (*int64, bool)`

GetEvaluatedAtOk returns a tuple with the EvaluatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEvaluatedAt

`func (o *ModelRulePreviewResponseDto) SetEvaluatedAt(v int64)`

SetEvaluatedAt sets EvaluatedAt field to given value.

### HasEvaluatedAt

`func (o *ModelRulePreviewResponseDto) HasEvaluatedAt() bool`

HasEvaluatedAt returns a boolean if a field has been set.

### GetStatus

`func (o *ModelRulePreviewResponseDto) GetStatus() string`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *ModelRulePreviewResponseDto) GetStatusOk() (*string, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *ModelRulePreviewResponseDto) SetStatus(v string)`

SetStatus sets Status field to given value.

### HasStatus

`func (o *ModelRulePreviewResponseDto) HasStatus() bool`

HasStatus returns a boolean if a field has been set.

### GetQueriesExecuted

`func (o *ModelRulePreviewResponseDto) GetQueriesExecuted() int32`

GetQueriesExecuted returns the QueriesExecuted field if non-nil, zero value otherwise.

### GetQueriesExecutedOk

`func (o *ModelRulePreviewResponseDto) GetQueriesExecutedOk() (*int32, bool)`

GetQueriesExecutedOk returns a tuple with the QueriesExecuted field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetQueriesExecuted

`func (o *ModelRulePreviewResponseDto) SetQueriesExecuted(v int32)`

SetQueriesExecuted sets QueriesExecuted field to given value.

### HasQueriesExecuted

`func (o *ModelRulePreviewResponseDto) HasQueriesExecuted() bool`

HasQueriesExecuted returns a boolean if a field has been set.

### GetEntities

`func (o *ModelRulePreviewResponseDto) GetEntities() []EntityPreviewDto`

GetEntities returns the Entities field if non-nil, zero value otherwise.

### GetEntitiesOk

`func (o *ModelRulePreviewResponseDto) GetEntitiesOk() (*[]EntityPreviewDto, bool)`

GetEntitiesOk returns a tuple with the Entities field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEntities

`func (o *ModelRulePreviewResponseDto) SetEntities(v []EntityPreviewDto)`

SetEntities sets Entities field to given value.

### HasEntities

`func (o *ModelRulePreviewResponseDto) HasEntities() bool`

HasEntities returns a boolean if a field has been set.

### GetWarnings

`func (o *ModelRulePreviewResponseDto) GetWarnings() []string`

GetWarnings returns the Warnings field if non-nil, zero value otherwise.

### GetWarningsOk

`func (o *ModelRulePreviewResponseDto) GetWarningsOk() (*[]string, bool)`

GetWarningsOk returns a tuple with the Warnings field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWarnings

`func (o *ModelRulePreviewResponseDto) SetWarnings(v []string)`

SetWarnings sets Warnings field to given value.

### HasWarnings

`func (o *ModelRulePreviewResponseDto) HasWarnings() bool`

HasWarnings returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


