# PropertyRule

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Query** | Pointer to **string** |  | [optional] 
**LabelValues** | Pointer to **map[string]string** |  | [optional] 
**Literals** | Pointer to **map[string]string** |  | [optional] 
**MetricValue** | Pointer to **string** |  | [optional] 
**Disabled** | Pointer to **bool** |  | [optional] 
**PreserveInstancePort** | Pointer to **bool** |  | [optional] 

## Methods

### NewPropertyRule

`func NewPropertyRule() *PropertyRule`

NewPropertyRule instantiates a new PropertyRule object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewPropertyRuleWithDefaults

`func NewPropertyRuleWithDefaults() *PropertyRule`

NewPropertyRuleWithDefaults instantiates a new PropertyRule object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetQuery

`func (o *PropertyRule) GetQuery() string`

GetQuery returns the Query field if non-nil, zero value otherwise.

### GetQueryOk

`func (o *PropertyRule) GetQueryOk() (*string, bool)`

GetQueryOk returns a tuple with the Query field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetQuery

`func (o *PropertyRule) SetQuery(v string)`

SetQuery sets Query field to given value.

### HasQuery

`func (o *PropertyRule) HasQuery() bool`

HasQuery returns a boolean if a field has been set.

### GetLabelValues

`func (o *PropertyRule) GetLabelValues() map[string]string`

GetLabelValues returns the LabelValues field if non-nil, zero value otherwise.

### GetLabelValuesOk

`func (o *PropertyRule) GetLabelValuesOk() (*map[string]string, bool)`

GetLabelValuesOk returns a tuple with the LabelValues field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLabelValues

`func (o *PropertyRule) SetLabelValues(v map[string]string)`

SetLabelValues sets LabelValues field to given value.

### HasLabelValues

`func (o *PropertyRule) HasLabelValues() bool`

HasLabelValues returns a boolean if a field has been set.

### GetLiterals

`func (o *PropertyRule) GetLiterals() map[string]string`

GetLiterals returns the Literals field if non-nil, zero value otherwise.

### GetLiteralsOk

`func (o *PropertyRule) GetLiteralsOk() (*map[string]string, bool)`

GetLiteralsOk returns a tuple with the Literals field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLiterals

`func (o *PropertyRule) SetLiterals(v map[string]string)`

SetLiterals sets Literals field to given value.

### HasLiterals

`func (o *PropertyRule) HasLiterals() bool`

HasLiterals returns a boolean if a field has been set.

### GetMetricValue

`func (o *PropertyRule) GetMetricValue() string`

GetMetricValue returns the MetricValue field if non-nil, zero value otherwise.

### GetMetricValueOk

`func (o *PropertyRule) GetMetricValueOk() (*string, bool)`

GetMetricValueOk returns a tuple with the MetricValue field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMetricValue

`func (o *PropertyRule) SetMetricValue(v string)`

SetMetricValue sets MetricValue field to given value.

### HasMetricValue

`func (o *PropertyRule) HasMetricValue() bool`

HasMetricValue returns a boolean if a field has been set.

### GetDisabled

`func (o *PropertyRule) GetDisabled() bool`

GetDisabled returns the Disabled field if non-nil, zero value otherwise.

### GetDisabledOk

`func (o *PropertyRule) GetDisabledOk() (*bool, bool)`

GetDisabledOk returns a tuple with the Disabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDisabled

`func (o *PropertyRule) SetDisabled(v bool)`

SetDisabled sets Disabled field to given value.

### HasDisabled

`func (o *PropertyRule) HasDisabled() bool`

HasDisabled returns a boolean if a field has been set.

### GetPreserveInstancePort

`func (o *PropertyRule) GetPreserveInstancePort() bool`

GetPreserveInstancePort returns the PreserveInstancePort field if non-nil, zero value otherwise.

### GetPreserveInstancePortOk

`func (o *PropertyRule) GetPreserveInstancePortOk() (*bool, bool)`

GetPreserveInstancePortOk returns a tuple with the PreserveInstancePort field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPreserveInstancePort

`func (o *PropertyRule) SetPreserveInstancePort(v bool)`

SetPreserveInstancePort sets PreserveInstancePort field to given value.

### HasPreserveInstancePort

`func (o *PropertyRule) HasPreserveInstancePort() bool`

HasPreserveInstancePort returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


