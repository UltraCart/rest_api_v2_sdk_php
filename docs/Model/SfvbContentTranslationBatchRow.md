# # SfvbContentTranslationBatchRow

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**blog_post_oid** | **int** | The blog post, on the batch for blog posts. | [optional]
**current_sha256** | **string** | The current_sha256 the dry run answered for this row.  Required to apply. | [optional]
**field** | **string** | For a blog post title, body or excerpt.  For a page title, description, or the word attribute, a colon and a page attribute&#39;s name, for a text or HTML page attribute.  A page attribute&#39;s translation shows only where the template renders it with getAttributeI18N. | [optional]
**language** | **string** | The language code.  To apply, send the code the dry run answered. | [optional]
**path** | **string** | The page path, such as /shop/, on the batch for pages. | [optional]
**text** | **string** | The hand translation.  Must not be empty. | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
