# ModelRulePreviewRequestDto

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Rules** | Pointer to [**ModelRulesDto**](ModelRulesDto.md) |  | [optional] 
**SampleSize** | Pointer to **int32** |  | [optional] 

## Methods

### NewModelRulePreviewRequestDto

`func NewModelRulePreviewRequestDto() *ModelRulePreviewRequestDto`

NewModelRulePreviewRequestDto instantiates a new ModelRulePreviewRequestDto object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewModelRulePreviewRequestDtoWithDefaults

`func NewModelRulePreviewRequestDtoWithDefaults() *ModelRulePreviewRequestDto`

NewModelRulePreviewRequestDtoWithDefaults instantiates a new ModelRulePreviewRequestDto object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetRules

`func (o *ModelRulePreviewRequestDto) GetRules() ModelRulesDto`

GetRules returns the Rules field if non-nil, zero value otherwise.

### GetRulesOk

`func (o *ModelRulePreviewRequestDto) GetRulesOk() (*ModelRulesDto, bool)`

GetRulesOk returns a tuple with the Rules field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRules

`func (o *ModelRulePreviewRequestDto) SetRules(v ModelRulesDto)`

SetRules sets Rules field to given value.

### HasRules

`func (o *ModelRulePreviewRequestDto) HasRules() bool`

HasRules returns a boolean if a field has been set.

### GetSampleSize

`func (o *ModelRulePreviewRequestDto) GetSampleSize() int32`

GetSampleSize returns the SampleSize field if non-nil, zero value otherwise.

### GetSampleSizeOk

`func (o *ModelRulePreviewRequestDto) GetSampleSizeOk() (*int32, bool)`

GetSampleSizeOk returns a tuple with the SampleSize field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSampleSize

`func (o *ModelRulePreviewRequestDto) SetSampleSize(v int32)`

SetSampleSize sets SampleSize field to given value.

### HasSampleSize

`func (o *ModelRulePreviewRequestDto) HasSampleSize() bool`

HasSampleSize returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


