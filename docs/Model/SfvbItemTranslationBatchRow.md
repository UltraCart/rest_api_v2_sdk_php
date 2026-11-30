# # SfvbItemTranslationBatchRow

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**current_sha256** | **string** | The current_sha256 the dry run answered for this row.  Required to apply. | [optional]
**field** | **string** | title or extended_description. | [optional]
**language** | **string** | The language code.  To apply, send the code the dry run answered. | [optional]
**merchant_item_id** | **string** | The item by its merchant item id, for a dry run.  Send this or merchant_item_oid, not both. | [optional]
**merchant_item_oid** | **int** | The item.  Required to apply; the dry run answers it for a row that named merchant_item_id. | [optional]
**text** | **string** | The hand translation.  Must not be empty. | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
