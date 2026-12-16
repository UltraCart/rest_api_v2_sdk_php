# # SfvbContentTranslationBatchRowResult

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**blog_post_oid** | **int** | The blog post, on the batch for blog posts. | [optional]
**current_sha256** | **string** | The state of this field and language now.  Send it back to apply. | [optional]
**current_source** | **string** | What shoppers see now in this language. | [optional]
**field** | **string** | The field, normalized. | [optional]
**language** | **string** | The language code. | [optional]
**message** | **string** | Why a row is invalid, skipped, stale, error or deferred. | [optional]
**path** | **string** | The page path, normalized, on the batch for pages. | [optional]
**result** | **string** | change from a dry run, updated after an apply, skipped_hand (a hand translation is there and is never overwritten), stale (changed since the dry run), not_found, invalid, error when it could not be stored, or deferred when the apply ran out of time before reaching it (nothing changed, send it again). | [optional]
**row** | **int** | The row&#39;s position in the request, from 1. | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
