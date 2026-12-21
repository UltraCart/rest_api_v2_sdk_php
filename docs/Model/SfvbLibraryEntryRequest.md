# # SfvbLibraryEntryRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**cjson** | **string** | The fragment, one widget and its children.  Not a whole container. | [optional]
**description** | **string** | What the fragment is for, at most 1024 characters. | [optional]
**external_key** | **string** | Your own key for this entry in another system, such as a Figma component id.  At most 200 characters and unique among the entries you own.  Only your own account sees it.  On an update, leave this out to keep the stored key and send an empty string to clear it. | [optional]
**labels** | **string[]** | Your own labels, such as a project or funnel name.  At most 10, each at most 50 characters.  Only your own account sees them, and publishing never includes them.  On an update, leave this out to keep the stored labels and send an empty list to clear them. | [optional]
**name** | **string** | Entry name, at most 100 characters. | [optional]
**parameters** | [**\ultracart\v2\models\SfvbLibraryParameter[]**](SfvbLibraryParameter.md) | Named values the fragment expects its installer to supply. | [optional]
**screenshot** | [**\ultracart\v2\models\SfvbLibraryScreenshotRequest**](SfvbLibraryScreenshotRequest.md) |  | [optional]
**share_with_account** | **bool** | True to let the other users on this merchant account see the published revision. | [optional]
**taxonomy** | [**\ultracart\v2\models\SfvbLibraryTaxonomy**](SfvbLibraryTaxonomy.md) |  | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
