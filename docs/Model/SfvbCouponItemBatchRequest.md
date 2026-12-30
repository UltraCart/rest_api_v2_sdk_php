# # SfvbCouponItemBatchRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**coupons** | [**\ultracart\v2\models\SfvbCouponItemBatchRow[]**](SfvbCouponItemBatchRow.md) | For a dry run, optionally just these coupons (coupon_oid only), to check a few first.  To apply, exactly the coupons the dry run answered as change, with current_sha256.  Up to 1,000. | [optional]
**merchant_code_prefix** | **string** | Every coupon whose code starts with this, matched without regard to case.  At least 2 characters. | [optional]
**operations** | [**\ultracart\v2\models\SfvbCouponItemBatchOperation[]**](SfvbCouponItemBatchOperation.md) | The changes, applied in order to every coupon.  Up to 50. | [optional]
**plan_hash** | **string** | To apply, the plan_hash the dry run answered for exactly these coupons and operations. | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
