# # SfvbItemTranslationWriteRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**field** | **string** | title, extended_description, or the word attribute, a colon and an attribute&#39;s name, for a text or HTML item attribute.  An attribute&#39;s translation shows only where the template renders it with getAttributeValueI18N or getAttributeI18N. | [optional]
**language** | **string** | The language code, such as CHI, or its two-letter code.  Must be enabled on the storefront. | [optional]
**merchant_item_id** | **string** | The item by its merchant item id. | [optional]
**merchant_item_oid** | **int** | The item.  Send this or merchant_item_id, not both. | [optional]
**text** | **string** | The hand translation.  An empty string removes the translation in both stores so machine translation fills it again. | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
