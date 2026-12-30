# # SfvbCouponItemBatchResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**appliable** | **bool** | False when an item the operations add is missing or not spelled exactly, or no coupon would change. | [optional]
**applied** | **bool** | True after an apply. | [optional]
**change** | **int** | Coupons that would change, from a dry run. | [optional]
**coupons** | [**\ultracart\v2\models\SfvbCouponItemBatchCouponResult[]**](SfvbCouponItemBatchCouponResult.md) | One result per coupon, ordered by merchant code. | [optional]
**different_structure** | **int** | Coupons of another type, or lacking a group the operations name.  Never changed. | [optional]
**error** | **int** | Coupons that could not be saved, after an apply. | [optional]
**expired** | **int** | Of total, coupons whose expiration date has passed. | [optional]
**invalid** | **int** | Coupons the operations would leave invalid, such as an empty group. | [optional]
**items_check** | [**\ultracart\v2\models\SfvbCouponItemCheck[]**](SfvbCouponItemCheck.md) | Each item the operations add, checked against the items on this account. | [optional]
**missing_items** | **int** | Coupons where an item to replace or remove is not in its group.  Never changed. | [optional]
**not_started** | **int** | Of total, coupons whose start date is ahead. | [optional]
**plan_hash** | **string** | The hash of the change coupons with their current_sha256 and the operations.  Apply exactly those coupons with this hash. | [optional]
**stale** | **int** | Coupons changed since the dry run, so not written. | [optional]
**total** | **int** | Coupons whose code starts with the prefix, whatever their dates, or the coupons an apply sent. | [optional]
**unchanged** | **int** | Coupons already as the operations leave them. | [optional]
**updated** | **int** | Coupons written, after an apply. | [optional]
**warnings** | **string[]** | What a write would also change, such as auto order rebills. | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
