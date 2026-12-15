# # SfvbTransactionalSms

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**content** | **string** | The message, with handlebar tokens such as {{orderId}}.  The stock message when none is saved yet. | [optional]
**content_is_stock** | **bool** | True when content is the stock message because none is saved.  Turning the text on saves it. | [optional]
**enabled** | **bool** | True when the text is sent.  It goes to the order&#39;s phone number (cell, then shipping, then billing). | [optional]
**max_length** | **int** | The longest message allowed, in characters. | [optional]
**phone_number** | **string** | The Twilio phone number (E.164) it is sent from, or none yet. | [optional]
**tokens** | **string[]** | The handlebar tokens this notification&#39;s message can use. | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
