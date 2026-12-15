# EntityPreviewDto

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Domain** | Pointer to **string** |  | [optional] 
**Type** | Pointer to **string** |  | [optional] 
**Status** | Pointer to **string** |  | [optional] 
**Matched** | Pointer to **int32** |  | [optional] 
**WouldCreate** | Pointer to **int32** |  | [optional] 
**AlreadyActive** | Pointer to **int32** |  | [optional] 
**WouldRevive** | Pointer to **int32** |  | [optional] 
**Samples** | Pointer to [**[]EntitySampleDto**](EntitySampleDto.md) |  | [optional] 

## Methods

### NewEntityPreviewDto

`func NewEntityPreviewDto() *EntityPreviewDto`

NewEntityPreviewDto instantiates a new EntityPreviewDto object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewEntityPreviewDtoWithDefaults

`func NewEntityPreviewDtoWithDefaults() *EntityPreviewDto`

NewEntityPreviewDtoWithDefaults instantiates a new EntityPreviewDto object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetDomain

`func (o *EntityPreviewDto) GetDomain() string`

GetDomain returns the Domain field if non-nil, zero value otherwise.

### GetDomainOk

`func (o *EntityPreviewDto) GetDomainOk() (*string, bool)`

GetDomainOk returns a tuple with the Domain field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDomain

`func (o *EntityPreviewDto) SetDomain(v string)`

SetDomain sets Domain field to given value.

### HasDomain

`func (o *EntityPreviewDto) HasDomain() bool`

HasDomain returns a boolean if a field has been set.

### GetType

`func (o *EntityPreviewDto) GetType() string`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *EntityPreviewDto) GetTypeOk() (*string, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *EntityPreviewDto) SetType(v string)`

SetType sets Type field to given value.

### HasType

`func (o *EntityPreviewDto) HasType() bool`

HasType returns a boolean if a field has been set.

### GetStatus

`func (o *EntityPreviewDto) GetStatus() string`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *EntityPreviewDto) GetStatusOk() (*string, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *EntityPreviewDto) SetStatus(v string)`

SetStatus sets Status field to given value.

### HasStatus

`func (o *EntityPreviewDto) HasStatus() bool`

HasStatus returns a boolean if a field has been set.

### GetMatched

`func (o *EntityPreviewDto) GetMatched() int32`

GetMatched returns the Matched field if non-nil, zero value otherwise.

### GetMatchedOk

`func (o *EntityPreviewDto) GetMatchedOk() (*int32, bool)`

GetMatchedOk returns a tuple with the Matched field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMatched

`func (o *EntityPreviewDto) SetMatched(v int32)`

SetMatched sets Matched field to given value.

### HasMatched

`func (o *EntityPreviewDto) HasMatched() bool`

HasMatched returns a boolean if a field has been set.

### GetWouldCreate

`func (o *EntityPreviewDto) GetWouldCreate() int32`

GetWouldCreate returns the WouldCreate field if non-nil, zero value otherwise.

### GetWouldCreateOk

`func (o *EntityPreviewDto) GetWouldCreateOk() (*int32, bool)`

GetWouldCreateOk returns a tuple with the WouldCreate field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWouldCreate

`func (o *EntityPreviewDto) SetWouldCreate(v int32)`

SetWouldCreate sets WouldCreate field to given value.

### HasWouldCreate

`func (o *EntityPreviewDto) HasWouldCreate() bool`

HasWouldCreate returns a boolean if a field has been set.

### GetAlreadyActive

`func (o *EntityPreviewDto) GetAlreadyActive() int32`

GetAlreadyActive returns the AlreadyActive field if non-nil, zero value otherwise.

### GetAlreadyActiveOk

`func (o *EntityPreviewDto) GetAlreadyActiveOk() (*int32, bool)`

GetAlreadyActiveOk returns a tuple with the AlreadyActive field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAlreadyActive

`func (o *EntityPreviewDto) SetAlreadyActive(v int32)`

SetAlreadyActive sets AlreadyActive field to given value.

### HasAlreadyActive

`func (o *EntityPreviewDto) HasAlreadyActive() bool`

HasAlreadyActive returns a boolean if a field has been set.

### GetWouldRevive

`func (o *EntityPreviewDto) GetWouldRevive() int32`

GetWouldRevive returns the WouldRevive field if non-nil, zero value otherwise.

### GetWouldReviveOk

`func (o *EntityPreviewDto) GetWouldReviveOk() (*int32, bool)`

GetWouldReviveOk returns a tuple with the WouldRevive field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWouldRevive

`func (o *EntityPreviewDto) SetWouldRevive(v int32)`

SetWouldRevive sets WouldRevive field to given value.

### HasWouldRevive

`func (o *EntityPreviewDto) HasWouldRevive() bool`

HasWouldRevive returns a boolean if a field has been set.

### GetSamples

`func (o *EntityPreviewDto) GetSamples() []EntitySampleDto`

GetSamples returns the Samples field if non-nil, zero value otherwise.

### GetSamplesOk

`func (o *EntityPreviewDto) GetSamplesOk() (*[]EntitySampleDto, bool)`

GetSamplesOk returns a tuple with the Samples field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSamples

`func (o *EntityPreviewDto) SetSamples(v []EntitySampleDto)`

SetSamples sets Samples field to given value.

### HasSamples

`func (o *EntityPreviewDto) HasSamples() bool`

HasSamples returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


