# # SfvbItemTranslationsResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**fields** | [**\ultracart\v2\models\SfvbItemTranslationField[]**](SfvbItemTranslationField.md) | title, then extended_description. | [optional]
**hash_sha256** | **string** | Over the English and every enabled language of both fields, even when one language was asked for.  Send it as If-Match to change a translation. | [optional]
**languages** | **string[]** | The languages reported - the storefront&#39;s enabled languages other than English, or the one asked for. | [optional]
**merchant_item_id** | **string** | The item&#39;s merchant item id. | [optional]
**merchant_item_oid** | **int** | The item. | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
