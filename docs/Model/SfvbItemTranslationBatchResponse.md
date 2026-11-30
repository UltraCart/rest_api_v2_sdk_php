# # SfvbItemTranslationBatchResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**applied** | **bool** | True after an apply. | [optional]
**change** | **int** | Rows that would be stored, from a dry run. | [optional]
**deferred** | **int** | Rows the apply ran out of time for.  Nothing about them changed; send them again as a new batch. | [optional]
**error** | **int** | Rows that could not be stored, after an apply. | [optional]
**fields** | **string[]** | The fields of the rows that would be stored, or were. | [optional]
**invalid** | **int** | Rows refused by the checks. | [optional]
**item_count** | **int** | Distinct items with at least one row that would be stored, or was. | [optional]
**languages** | **string[]** | The languages of the rows that would be stored, or were. | [optional]
**not_found** | **int** | Rows naming an item that does not exist. | [optional]
**plan_hash** | **string** | The hash of the rows answered as change, with their current_sha256.  Apply exactly those rows with this hash. | [optional]
**rows** | [**\ultracart\v2\models\SfvbItemTranslationBatchRowResult[]**](SfvbItemTranslationBatchRowResult.md) | One result per row, in request order. | [optional]
**skipped_hand** | **int** | Rows left alone because a hand translation is already there. | [optional]
**stale** | **int** | Rows skipped because the translation changed since the dry run. | [optional]
**total** | **int** | Rows checked. | [optional]
**updated** | **int** | Rows stored, after an apply. | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
