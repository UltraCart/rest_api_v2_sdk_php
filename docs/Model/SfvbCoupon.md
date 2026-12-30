# # SfvbCoupon

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**coupon** | [**\ultracart\v2\models\Coupon**](Coupon.md) |  | [optional]
**hash_sha256** | **string** | The hash of the coupon as stored now.  Send it back with an update or delete; a coupon changed since is refused with version_conflict. | [optional]
**warnings** | **string[]** | What to know before changing this coupon, such as that auto order rebills apply it as it is at the time of the rebill. | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
