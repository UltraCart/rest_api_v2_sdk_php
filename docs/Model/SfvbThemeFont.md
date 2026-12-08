# # SfvbThemeFont

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**families** | [**\ultracart\v2\models\SfvbThemeFontFamily[]**](SfvbThemeFontFamily.md) | Ordered font stack.  The browser uses the first one it can load, so a generic family belongs last as the fallback. | [optional]
**size** | **string** | Font size as a number without units, for example 16.  Empty means the theme decides. | [optional]
**style** | **string** | CSS font style, normal or italic.  Empty means the theme decides.  Applied wherever the slot&#39;s family and weight apply. | [optional]
**weight** | **string** | CSS font weight, for example 400 or bold.  Empty means the theme decides. | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
