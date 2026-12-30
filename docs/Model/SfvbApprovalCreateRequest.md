# # SfvbApprovalCreateRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**action** | **string** | The gated action to approve. | [optional]
**affiliate_network** | [**\ultracart\v2\models\SfvbAffiliateNetworkRequest**](SfvbAffiliateNetworkRequest.md) |  | [optional]
**comms_list_import** | [**\ultracart\v2\models\SfvbCommsProviderImportRequest**](SfvbCommsProviderImportRequest.md) |  | [optional]
**comms_settings** | [**\ultracart\v2\models\SfvbCommsSettingsUpdateRequest**](SfvbCommsSettingsUpdateRequest.md) |  | [optional]
**content** | **string** | For a file.put_script write, the exact script to be written, at most 256 KB, and for a file.put_template write the exact template.  For tracking_html.put, the exact HTML the write will send, at most 256 KB.  UltraCart reviews it and keeps only its hash, so send the same bytes again on the write.  Leave it out for a revert, which names params.version. | [optional]
**content_translation_rows** | [**\ultracart\v2\models\SfvbContentTranslationBatchRow[]**](SfvbContentTranslationBatchRow.md) | For content.translation_batch, exactly the rows the batch will send - the dry run&#39;s change rows, each with blog_post_oid or path, field, language, text and current_sha256.  UltraCart keeps only their hash. | [optional]
**coupon_item_batch** | [**\ultracart\v2\models\SfvbCouponItemBatchRequest**](SfvbCouponItemBatchRequest.md) |  | [optional]
**coupon_write** | [**\ultracart\v2\models\SfvbCouponWrite**](SfvbCouponWrite.md) |  | [optional]
**delegate_email** | **string** | Optional.  The email of a colleague on this account who should decide the request instead of the person who signed in.  They must hold an admin permission that covers the action; they get an email with a link and decide with their own authenticator code.  Any colleague who can&#39;t be used is refused with sfvb.delegate_not_allowed, for every reason alike.  The approval stays yours to poll and use. | [optional]
**experiment_start** | [**\ultracart\v2\models\SfvbExperimentStartRequest**](SfvbExperimentStartRequest.md) |  | [optional]
**flow_backfill** | [**\ultracart\v2\models\SfvbFlowBackfillRequest**](SfvbFlowBackfillRequest.md) |  | [optional]
**item_attribute_rows** | [**\ultracart\v2\models\SfvbItemAttributeBatchRow[]**](SfvbItemAttributeBatchRow.md) | For item.attribute_batch, exactly the rows the batch will send - the dry run&#39;s change rows, each with merchant_item_oid and current_sha256.  UltraCart keeps only their hash. | [optional]
**item_default_page_rows** | [**\ultracart\v2\models\SfvbItemDefaultPageRow[]**](SfvbItemDefaultPageRow.md) | For item.default_page, exactly the rows the apply will send - the dry run&#39;s ready rows, each with merchant_item_oid, page_oid and current_sha256.  UltraCart keeps only their hash. | [optional]
**item_preorder** | [**\ultracart\v2\models\SfvbItemPreorderRequest**](SfvbItemPreorderRequest.md) |  | [optional]
**item_preorder_children** | [**\ultracart\v2\models\SfvbItemPreorderChildrenRequest**](SfvbItemPreorderChildrenRequest.md) |  | [optional]
**item_pricing** | [**\ultracart\v2\models\SfvbItemPricingRequest**](SfvbItemPricingRequest.md) |  | [optional]
**item_translation_rows** | [**\ultracart\v2\models\SfvbItemTranslationBatchRow[]**](SfvbItemTranslationBatchRow.md) | For item.translation_batch, exactly the rows the batch will send - the dry run&#39;s change rows, each with merchant_item_oid, field, language, text and current_sha256.  UltraCart keeps only their hash. | [optional]
**item_variations** | [**\ultracart\v2\models\SfvbItemVariationsRequest**](SfvbItemVariationsRequest.md) |  | [optional]
**params** | [**\ultracart\v2\models\SfvbApprovalParams**](SfvbApprovalParams.md) |  | [optional]
**postcard_test_mail** | [**\ultracart\v2\models\SfvbCommsTestPostcardRequest**](SfvbCommsTestPostcardRequest.md) |  | [optional]
**reason** | **string** | Why the agent wants to do this, in a sentence.  Shown to the person as unverified text, capped at 500 characters. | [optional]
**redirect_rows** | [**\ultracart\v2\models\SfvbRedirectDeleteRow[]**](SfvbRedirectDeleteRow.md) | For redirect.delete_batch, exactly the rows the batch delete will send, up to 5,000, each with its hash_sha256.  UltraCart keeps only their hash. | [optional]
**segment_update** | [**\ultracart\v2\models\SfvbCommsSegmentWriteRequest**](SfvbCommsSegmentWriteRequest.md) |  | [optional]
**site_seo** | [**\ultracart\v2\models\SfvbSiteSeoRequest**](SfvbSiteSeoRequest.md) |  | [optional]
**smart_attribution** | [**\ultracart\v2\models\SfvbSmartAttributionRequest**](SfvbSmartAttributionRequest.md) |  | [optional]
**tracking_provider** | [**\ultracart\v2\models\SfvbTrackingProviderRequest**](SfvbTrackingProviderRequest.md) |  | [optional]
**transactional_email** | [**\ultracart\v2\models\SfvbTransactionalEmailUpdateRequest**](SfvbTransactionalEmailUpdateRequest.md) |  | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
