# # SfvbOrderIdentityCheck

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**field** | **string** | Where in the payload, as a dotted path. | [optional]
**form** | **string** | hashed (SHA-256) or plain. | [optional]
**kind** | **string** | email or phone. | [optional]
**leg** | **string** | pixel for the browser pixel payload, capi for the server to server payload. | [optional]
**matches_order** | **bool** | True when the value is the order&#39;s own email or phone (hashed values are compared with the hash of the order&#39;s), false when it is not, null when the order has no value of that kind. | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
