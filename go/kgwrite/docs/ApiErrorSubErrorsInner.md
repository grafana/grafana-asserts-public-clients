# ApiErrorSubErrorsInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Message** | Pointer to **string** |  | [optional] 
**Type** | [**ApiValidationErrorType**](ApiValidationErrorType.md) |  | 
**Line** | Pointer to **int32** |  | [optional] 
**Column** | Pointer to **int32** |  | [optional] 
**Field** | Pointer to **string** |  | [optional] 
**RejectedValue** | Pointer to **interface{}** |  | [optional] 
**Code** | Pointer to **string** |  | [optional] 

## Methods

### NewApiErrorSubErrorsInner

`func NewApiErrorSubErrorsInner(type_ ApiValidationErrorType, ) *ApiErrorSubErrorsInner`

NewApiErrorSubErrorsInner instantiates a new ApiErrorSubErrorsInner object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewApiErrorSubErrorsInnerWithDefaults

`func NewApiErrorSubErrorsInnerWithDefaults() *ApiErrorSubErrorsInner`

NewApiErrorSubErrorsInnerWithDefaults instantiates a new ApiErrorSubErrorsInner object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetMessage

`func (o *ApiErrorSubErrorsInner) GetMessage() string`

GetMessage returns the Message field if non-nil, zero value otherwise.

### GetMessageOk

`func (o *ApiErrorSubErrorsInner) GetMessageOk() (*string, bool)`

GetMessageOk returns a tuple with the Message field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMessage

`func (o *ApiErrorSubErrorsInner) SetMessage(v string)`

SetMessage sets Message field to given value.

### HasMessage

`func (o *ApiErrorSubErrorsInner) HasMessage() bool`

HasMessage returns a boolean if a field has been set.

### GetType

`func (o *ApiErrorSubErrorsInner) GetType() ApiValidationErrorType`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *ApiErrorSubErrorsInner) GetTypeOk() (*ApiValidationErrorType, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *ApiErrorSubErrorsInner) SetType(v ApiValidationErrorType)`

SetType sets Type field to given value.


### GetLine

`func (o *ApiErrorSubErrorsInner) GetLine() int32`

GetLine returns the Line field if non-nil, zero value otherwise.

### GetLineOk

`func (o *ApiErrorSubErrorsInner) GetLineOk() (*int32, bool)`

GetLineOk returns a tuple with the Line field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLine

`func (o *ApiErrorSubErrorsInner) SetLine(v int32)`

SetLine sets Line field to given value.

### HasLine

`func (o *ApiErrorSubErrorsInner) HasLine() bool`

HasLine returns a boolean if a field has been set.

### GetColumn

`func (o *ApiErrorSubErrorsInner) GetColumn() int32`

GetColumn returns the Column field if non-nil, zero value otherwise.

### GetColumnOk

`func (o *ApiErrorSubErrorsInner) GetColumnOk() (*int32, bool)`

GetColumnOk returns a tuple with the Column field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetColumn

`func (o *ApiErrorSubErrorsInner) SetColumn(v int32)`

SetColumn sets Column field to given value.

### HasColumn

`func (o *ApiErrorSubErrorsInner) HasColumn() bool`

HasColumn returns a boolean if a field has been set.

### GetField

`func (o *ApiErrorSubErrorsInner) GetField() string`

GetField returns the Field field if non-nil, zero value otherwise.

### GetFieldOk

`func (o *ApiErrorSubErrorsInner) GetFieldOk() (*string, bool)`

GetFieldOk returns a tuple with the Field field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetField

`func (o *ApiErrorSubErrorsInner) SetField(v string)`

SetField sets Field field to given value.

### HasField

`func (o *ApiErrorSubErrorsInner) HasField() bool`

HasField returns a boolean if a field has been set.

### GetRejectedValue

`func (o *ApiErrorSubErrorsInner) GetRejectedValue() interface{}`

GetRejectedValue returns the RejectedValue field if non-nil, zero value otherwise.

### GetRejectedValueOk

`func (o *ApiErrorSubErrorsInner) GetRejectedValueOk() (*interface{}, bool)`

GetRejectedValueOk returns a tuple with the RejectedValue field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRejectedValue

`func (o *ApiErrorSubErrorsInner) SetRejectedValue(v interface{})`

SetRejectedValue sets RejectedValue field to given value.

### HasRejectedValue

`func (o *ApiErrorSubErrorsInner) HasRejectedValue() bool`

HasRejectedValue returns a boolean if a field has been set.

### SetRejectedValueNil

`func (o *ApiErrorSubErrorsInner) SetRejectedValueNil(b bool)`

 SetRejectedValueNil sets the value for RejectedValue to be an explicit nil

### UnsetRejectedValue
`func (o *ApiErrorSubErrorsInner) UnsetRejectedValue()`

UnsetRejectedValue ensures that no value is present for RejectedValue, not even an explicit nil
### GetCode

`func (o *ApiErrorSubErrorsInner) GetCode() string`

GetCode returns the Code field if non-nil, zero value otherwise.

### GetCodeOk

`func (o *ApiErrorSubErrorsInner) GetCodeOk() (*string, bool)`

GetCodeOk returns a tuple with the Code field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCode

`func (o *ApiErrorSubErrorsInner) SetCode(v string)`

SetCode sets Code field to given value.

### HasCode

`func (o *ApiErrorSubErrorsInner) HasCode() bool`

HasCode returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


