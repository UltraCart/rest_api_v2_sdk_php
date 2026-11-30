# # SfvbItemTranslationWriteRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**field** | **string** | title or extended_description. | [optional]
**language** | **string** | The language code, such as CHI, or its two-letter code.  Must be enabled on the storefront. | [optional]
**merchant_item_id** | **string** | The item by its merchant item id. | [optional]
**merchant_item_oid** | **int** | The item.  Send this or merchant_item_id, not both. | [optional]
**text** | **string** | The hand translation.  An empty string removes the translation in both stores so machine translation fills it again. | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
