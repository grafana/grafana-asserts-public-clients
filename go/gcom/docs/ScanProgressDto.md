# ScanProgressDto

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ClaimToken** | Pointer to **string** |  | [optional] 
**ChatId** | Pointer to **string** |  | [optional] 
**Error** | Pointer to **string** |  | [optional] 

## Methods

### NewScanProgressDto

`func NewScanProgressDto() *ScanProgressDto`

NewScanProgressDto instantiates a new ScanProgressDto object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewScanProgressDtoWithDefaults

`func NewScanProgressDtoWithDefaults() *ScanProgressDto`

NewScanProgressDtoWithDefaults instantiates a new ScanProgressDto object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetClaimToken

`func (o *ScanProgressDto) GetClaimToken() string`

GetClaimToken returns the ClaimToken field if non-nil, zero value otherwise.

### GetClaimTokenOk

`func (o *ScanProgressDto) GetClaimTokenOk() (*string, bool)`

GetClaimTokenOk returns a tuple with the ClaimToken field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClaimToken

`func (o *ScanProgressDto) SetClaimToken(v string)`

SetClaimToken sets ClaimToken field to given value.

### HasClaimToken

`func (o *ScanProgressDto) HasClaimToken() bool`

HasClaimToken returns a boolean if a field has been set.

### GetChatId

`func (o *ScanProgressDto) GetChatId() string`

GetChatId returns the ChatId field if non-nil, zero value otherwise.

### GetChatIdOk

`func (o *ScanProgressDto) GetChatIdOk() (*string, bool)`

GetChatIdOk returns a tuple with the ChatId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetChatId

`func (o *ScanProgressDto) SetChatId(v string)`

SetChatId sets ChatId field to given value.

### HasChatId

`func (o *ScanProgressDto) HasChatId() bool`

HasChatId returns a boolean if a field has been set.

### GetError

`func (o *ScanProgressDto) GetError() string`

GetError returns the Error field if non-nil, zero value otherwise.

### GetErrorOk

`func (o *ScanProgressDto) GetErrorOk() (*string, bool)`

GetErrorOk returns a tuple with the Error field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetError

`func (o *ScanProgressDto) SetError(v string)`

SetError sets Error field to given value.

### HasError

`func (o *ScanProgressDto) HasError() bool`

HasError returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


