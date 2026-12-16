# # SfvbContentTranslationWriteRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**blog_post_oid** | **int** | The blog post, on the batch for blog posts. | [optional]
**field** | **string** | For a blog post title, body or excerpt.  For a page title, description, or the word attribute, a colon and a page attribute&#39;s name, for a text or HTML page attribute.  A page attribute&#39;s translation shows only where the template renders it with getAttributeI18N. | [optional]
**language** | **string** | The language code, such as FRE, or its two-letter code.  Must be enabled on the storefront. | [optional]
**path** | **string** | The page path, such as /shop/, when writing a page. | [optional]
**text** | **string** | The hand translation.  An empty string removes the translation in both stores so machine translation fills it again. | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
