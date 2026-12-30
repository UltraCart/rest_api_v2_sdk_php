# # SfvbCouponItemCheck

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**exact** | **bool** | True when the stored id is exactly the one sent, case included.  A batch with any inexact item cannot be applied. | [optional]
**exists** | **bool** | True when an item with this id exists, in any case. | [optional]
**item** | **string** | The item id as sent. | [optional]
**stored_item_id** | **string** | The item id as the item stores it.  Absent when it does not exist. | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
