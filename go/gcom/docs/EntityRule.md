# EntityRule

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Type** | Pointer to **string** |  | [optional] 
**Domain** | Pointer to **string** |  | [optional] 
**Name** | Pointer to **string** |  | [optional] 
**Scope** | Pointer to **map[string]string** |  | [optional] 
**Lookup** | Pointer to **map[string]string** |  | [optional] 
**DefinedBy** | Pointer to [**[]PropertyRule**](PropertyRule.md) |  | [optional] 
**EnrichedBy** | Pointer to [**[]PropertyRule**](PropertyRule.md) |  | [optional] 
**DefinedStatically** | Pointer to [**[]StaticEntity**](StaticEntity.md) |  | [optional] 
**EnrichedStatically** | Pointer to [**[]StaticEnrichment**](StaticEnrichment.md) |  | [optional] 
**Disabled** | Pointer to **bool** |  | [optional] 
**RelatedMetricsRegex** | Pointer to **[]string** |  | [optional] 
**DisabledRules** | Pointer to [**[]PropertyRule**](PropertyRule.md) |  | [optional] 
**EffectiveDomain** | Pointer to **string** |  | [optional] 

## Methods

### NewEntityRule

`func NewEntityRule() *EntityRule`

NewEntityRule instantiates a new EntityRule object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewEntityRuleWithDefaults

`func NewEntityRuleWithDefaults() *EntityRule`

NewEntityRuleWithDefaults instantiates a new EntityRule object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetType

`func (o *EntityRule) GetType() string`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *EntityRule) GetTypeOk() (*string, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *EntityRule) SetType(v string)`

SetType sets Type field to given value.

### HasType

`func (o *EntityRule) HasType() bool`

HasType returns a boolean if a field has been set.

### GetDomain

`func (o *EntityRule) GetDomain() string`

GetDomain returns the Domain field if non-nil, zero value otherwise.

### GetDomainOk

`func (o *EntityRule) GetDomainOk() (*string, bool)`

GetDomainOk returns a tuple with the Domain field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDomain

`func (o *EntityRule) SetDomain(v string)`

SetDomain sets Domain field to given value.

### HasDomain

`func (o *EntityRule) HasDomain() bool`

HasDomain returns a boolean if a field has been set.

### GetName

`func (o *EntityRule) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *EntityRule) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *EntityRule) SetName(v string)`

SetName sets Name field to given value.

### HasName

`func (o *EntityRule) HasName() bool`

HasName returns a boolean if a field has been set.

### GetScope

`func (o *EntityRule) GetScope() map[string]string`

GetScope returns the Scope field if non-nil, zero value otherwise.

### GetScopeOk

`func (o *EntityRule) GetScopeOk() (*map[string]string, bool)`

GetScopeOk returns a tuple with the Scope field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetScope

`func (o *EntityRule) SetScope(v map[string]string)`

SetScope sets Scope field to given value.

### HasScope

`func (o *EntityRule) HasScope() bool`

HasScope returns a boolean if a field has been set.

### GetLookup

`func (o *EntityRule) GetLookup() map[string]string`

GetLookup returns the Lookup field if non-nil, zero value otherwise.

### GetLookupOk

`func (o *EntityRule) GetLookupOk() (*map[string]string, bool)`

GetLookupOk returns a tuple with the Lookup field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLookup

`func (o *EntityRule) SetLookup(v map[string]string)`

SetLookup sets Lookup field to given value.

### HasLookup

`func (o *EntityRule) HasLookup() bool`

HasLookup returns a boolean if a field has been set.

### GetDefinedBy

`func (o *EntityRule) GetDefinedBy() []PropertyRule`

GetDefinedBy returns the DefinedBy field if non-nil, zero value otherwise.

### GetDefinedByOk

`func (o *EntityRule) GetDefinedByOk() (*[]PropertyRule, bool)`

GetDefinedByOk returns a tuple with the DefinedBy field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDefinedBy

`func (o *EntityRule) SetDefinedBy(v []PropertyRule)`

SetDefinedBy sets DefinedBy field to given value.

### HasDefinedBy

`func (o *EntityRule) HasDefinedBy() bool`

HasDefinedBy returns a boolean if a field has been set.

### GetEnrichedBy

`func (o *EntityRule) GetEnrichedBy() []PropertyRule`

GetEnrichedBy returns the EnrichedBy field if non-nil, zero value otherwise.

### GetEnrichedByOk

`func (o *EntityRule) GetEnrichedByOk() (*[]PropertyRule, bool)`

GetEnrichedByOk returns a tuple with the EnrichedBy field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnrichedBy

`func (o *EntityRule) SetEnrichedBy(v []PropertyRule)`

SetEnrichedBy sets EnrichedBy field to given value.

### HasEnrichedBy

`func (o *EntityRule) HasEnrichedBy() bool`

HasEnrichedBy returns a boolean if a field has been set.

### GetDefinedStatically

`func (o *EntityRule) GetDefinedStatically() []StaticEntity`

GetDefinedStatically returns the DefinedStatically field if non-nil, zero value otherwise.

### GetDefinedStaticallyOk

`func (o *EntityRule) GetDefinedStaticallyOk() (*[]StaticEntity, bool)`

GetDefinedStaticallyOk returns a tuple with the DefinedStatically field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDefinedStatically

`func (o *EntityRule) SetDefinedStatically(v []StaticEntity)`

SetDefinedStatically sets DefinedStatically field to given value.

### HasDefinedStatically

`func (o *EntityRule) HasDefinedStatically() bool`

HasDefinedStatically returns a boolean if a field has been set.

### GetEnrichedStatically

`func (o *EntityRule) GetEnrichedStatically() []StaticEnrichment`

GetEnrichedStatically returns the EnrichedStatically field if non-nil, zero value otherwise.

### GetEnrichedStaticallyOk

`func (o *EntityRule) GetEnrichedStaticallyOk() (*[]StaticEnrichment, bool)`

GetEnrichedStaticallyOk returns a tuple with the EnrichedStatically field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnrichedStatically

`func (o *EntityRule) SetEnrichedStatically(v []StaticEnrichment)`

SetEnrichedStatically sets EnrichedStatically field to given value.

### HasEnrichedStatically

`func (o *EntityRule) HasEnrichedStatically() bool`

HasEnrichedStatically returns a boolean if a field has been set.

### GetDisabled

`func (o *EntityRule) GetDisabled() bool`

GetDisabled returns the Disabled field if non-nil, zero value otherwise.

### GetDisabledOk

`func (o *EntityRule) GetDisabledOk() (*bool, bool)`

GetDisabledOk returns a tuple with the Disabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDisabled

`func (o *EntityRule) SetDisabled(v bool)`

SetDisabled sets Disabled field to given value.

### HasDisabled

`func (o *EntityRule) HasDisabled() bool`

HasDisabled returns a boolean if a field has been set.

### GetRelatedMetricsRegex

`func (o *EntityRule) GetRelatedMetricsRegex() []string`

GetRelatedMetricsRegex returns the RelatedMetricsRegex field if non-nil, zero value otherwise.

### GetRelatedMetricsRegexOk

`func (o *EntityRule) GetRelatedMetricsRegexOk() (*[]string, bool)`

GetRelatedMetricsRegexOk returns a tuple with the RelatedMetricsRegex field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRelatedMetricsRegex

`func (o *EntityRule) SetRelatedMetricsRegex(v []string)`

SetRelatedMetricsRegex sets RelatedMetricsRegex field to given value.

### HasRelatedMetricsRegex

`func (o *EntityRule) HasRelatedMetricsRegex() bool`

HasRelatedMetricsRegex returns a boolean if a field has been set.

### GetDisabledRules

`func (o *EntityRule) GetDisabledRules() []PropertyRule`

GetDisabledRules returns the DisabledRules field if non-nil, zero value otherwise.

### GetDisabledRulesOk

`func (o *EntityRule) GetDisabledRulesOk() (*[]PropertyRule, bool)`

GetDisabledRulesOk returns a tuple with the DisabledRules field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDisabledRules

`func (o *EntityRule) SetDisabledRules(v []PropertyRule)`

SetDisabledRules sets DisabledRules field to given value.

### HasDisabledRules

`func (o *EntityRule) HasDisabledRules() bool`

HasDisabledRules returns a boolean if a field has been set.

### GetEffectiveDomain

`func (o *EntityRule) GetEffectiveDomain() string`

GetEffectiveDomain returns the EffectiveDomain field if non-nil, zero value otherwise.

### GetEffectiveDomainOk

`func (o *EntityRule) GetEffectiveDomainOk() (*string, bool)`

GetEffectiveDomainOk returns a tuple with the EffectiveDomain field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEffectiveDomain

`func (o *EntityRule) SetEffectiveDomain(v string)`

SetEffectiveDomain sets EffectiveDomain field to given value.

### HasEffectiveDomain

`func (o *EntityRule) HasEffectiveDomain() bool`

HasEffectiveDomain returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


