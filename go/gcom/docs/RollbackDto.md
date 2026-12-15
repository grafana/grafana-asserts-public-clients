# RollbackDto

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**PreviousThreshold** | Pointer to [**PrometheusRule**](PrometheusRule.md) |  | [optional] 
**AppliedThreshold** | Pointer to [**PrometheusRule**](PrometheusRule.md) |  | [optional] 
**PreviousModel** | Pointer to [**Rules**](Rules.md) |  | [optional] 
**AppliedModel** | Pointer to [**Rules**](Rules.md) |  | [optional] 
**CapturedAt** | Pointer to **string** |  | [optional] 
**RevertedAt** | Pointer to **string** |  | [optional] 
**RevertedBy** | Pointer to **string** |  | [optional] 
**NativeAppliedAt** | Pointer to **string** |  | [optional] 

## Methods

### NewRollbackDto

`func NewRollbackDto() *RollbackDto`

NewRollbackDto instantiates a new RollbackDto object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewRollbackDtoWithDefaults

`func NewRollbackDtoWithDefaults() *RollbackDto`

NewRollbackDtoWithDefaults instantiates a new RollbackDto object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetPreviousThreshold

`func (o *RollbackDto) GetPreviousThreshold() PrometheusRule`

GetPreviousThreshold returns the PreviousThreshold field if non-nil, zero value otherwise.

### GetPreviousThresholdOk

`func (o *RollbackDto) GetPreviousThresholdOk() (*PrometheusRule, bool)`

GetPreviousThresholdOk returns a tuple with the PreviousThreshold field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPreviousThreshold

`func (o *RollbackDto) SetPreviousThreshold(v PrometheusRule)`

SetPreviousThreshold sets PreviousThreshold field to given value.

### HasPreviousThreshold

`func (o *RollbackDto) HasPreviousThreshold() bool`

HasPreviousThreshold returns a boolean if a field has been set.

### GetAppliedThreshold

`func (o *RollbackDto) GetAppliedThreshold() PrometheusRule`

GetAppliedThreshold returns the AppliedThreshold field if non-nil, zero value otherwise.

### GetAppliedThresholdOk

`func (o *RollbackDto) GetAppliedThresholdOk() (*PrometheusRule, bool)`

GetAppliedThresholdOk returns a tuple with the AppliedThreshold field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAppliedThreshold

`func (o *RollbackDto) SetAppliedThreshold(v PrometheusRule)`

SetAppliedThreshold sets AppliedThreshold field to given value.

### HasAppliedThreshold

`func (o *RollbackDto) HasAppliedThreshold() bool`

HasAppliedThreshold returns a boolean if a field has been set.

### GetPreviousModel

`func (o *RollbackDto) GetPreviousModel() Rules`

GetPreviousModel returns the PreviousModel field if non-nil, zero value otherwise.

### GetPreviousModelOk

`func (o *RollbackDto) GetPreviousModelOk() (*Rules, bool)`

GetPreviousModelOk returns a tuple with the PreviousModel field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPreviousModel

`func (o *RollbackDto) SetPreviousModel(v Rules)`

SetPreviousModel sets PreviousModel field to given value.

### HasPreviousModel

`func (o *RollbackDto) HasPreviousModel() bool`

HasPreviousModel returns a boolean if a field has been set.

### GetAppliedModel

`func (o *RollbackDto) GetAppliedModel() Rules`

GetAppliedModel returns the AppliedModel field if non-nil, zero value otherwise.

### GetAppliedModelOk

`func (o *RollbackDto) GetAppliedModelOk() (*Rules, bool)`

GetAppliedModelOk returns a tuple with the AppliedModel field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAppliedModel

`func (o *RollbackDto) SetAppliedModel(v Rules)`

SetAppliedModel sets AppliedModel field to given value.

### HasAppliedModel

`func (o *RollbackDto) HasAppliedModel() bool`

HasAppliedModel returns a boolean if a field has been set.

### GetCapturedAt

`func (o *RollbackDto) GetCapturedAt() string`

GetCapturedAt returns the CapturedAt field if non-nil, zero value otherwise.

### GetCapturedAtOk

`func (o *RollbackDto) GetCapturedAtOk() (*string, bool)`

GetCapturedAtOk returns a tuple with the CapturedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCapturedAt

`func (o *RollbackDto) SetCapturedAt(v string)`

SetCapturedAt sets CapturedAt field to given value.

### HasCapturedAt

`func (o *RollbackDto) HasCapturedAt() bool`

HasCapturedAt returns a boolean if a field has been set.

### GetRevertedAt

`func (o *RollbackDto) GetRevertedAt() string`

GetRevertedAt returns the RevertedAt field if non-nil, zero value otherwise.

### GetRevertedAtOk

`func (o *RollbackDto) GetRevertedAtOk() (*string, bool)`

GetRevertedAtOk returns a tuple with the RevertedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRevertedAt

`func (o *RollbackDto) SetRevertedAt(v string)`

SetRevertedAt sets RevertedAt field to given value.

### HasRevertedAt

`func (o *RollbackDto) HasRevertedAt() bool`

HasRevertedAt returns a boolean if a field has been set.

### GetRevertedBy

`func (o *RollbackDto) GetRevertedBy() string`

GetRevertedBy returns the RevertedBy field if non-nil, zero value otherwise.

### GetRevertedByOk

`func (o *RollbackDto) GetRevertedByOk() (*string, bool)`

GetRevertedByOk returns a tuple with the RevertedBy field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRevertedBy

`func (o *RollbackDto) SetRevertedBy(v string)`

SetRevertedBy sets RevertedBy field to given value.

### HasRevertedBy

`func (o *RollbackDto) HasRevertedBy() bool`

HasRevertedBy returns a boolean if a field has been set.

### GetNativeAppliedAt

`func (o *RollbackDto) GetNativeAppliedAt() string`

GetNativeAppliedAt returns the NativeAppliedAt field if non-nil, zero value otherwise.

### GetNativeAppliedAtOk

`func (o *RollbackDto) GetNativeAppliedAtOk() (*string, bool)`

GetNativeAppliedAtOk returns a tuple with the NativeAppliedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNativeAppliedAt

`func (o *RollbackDto) SetNativeAppliedAt(v string)`

SetNativeAppliedAt sets NativeAppliedAt field to given value.

### HasNativeAppliedAt

`func (o *RollbackDto) HasNativeAppliedAt() bool`

HasNativeAppliedAt returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


