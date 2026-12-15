# ClaimDto

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Review** | Pointer to [**GraphAgentReviewDto**](GraphAgentReviewDto.md) |  | [optional] 
**ClaimToken** | Pointer to **string** |  | [optional] 

## Methods

### NewClaimDto

`func NewClaimDto() *ClaimDto`

NewClaimDto instantiates a new ClaimDto object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewClaimDtoWithDefaults

`func NewClaimDtoWithDefaults() *ClaimDto`

NewClaimDtoWithDefaults instantiates a new ClaimDto object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetReview

`func (o *ClaimDto) GetReview() GraphAgentReviewDto`

GetReview returns the Review field if non-nil, zero value otherwise.

### GetReviewOk

`func (o *ClaimDto) GetReviewOk() (*GraphAgentReviewDto, bool)`

GetReviewOk returns a tuple with the Review field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReview

`func (o *ClaimDto) SetReview(v GraphAgentReviewDto)`

SetReview sets Review field to given value.

### HasReview

`func (o *ClaimDto) HasReview() bool`

HasReview returns a boolean if a field has been set.

### GetClaimToken

`func (o *ClaimDto) GetClaimToken() string`

GetClaimToken returns the ClaimToken field if non-nil, zero value otherwise.

### GetClaimTokenOk

`func (o *ClaimDto) GetClaimTokenOk() (*string, bool)`

GetClaimTokenOk returns a tuple with the ClaimToken field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClaimToken

`func (o *ClaimDto) SetClaimToken(v string)`

SetClaimToken sets ClaimToken field to given value.

### HasClaimToken

`func (o *ClaimDto) HasClaimToken() bool`

HasClaimToken returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


