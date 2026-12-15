# # SfvbTransactionalEmailUpdateRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**delivery_options** | [**\ultracart\v2\models\SfvbTransactionalDeliveryOption[]**](SfvbTransactionalDeliveryOption.md) | Options to turn on or off, each by name with selected. | [optional]
**dry_run** | **bool** | True to check the change and show it without writing anything or using an approval. | [optional]
**sending_domain_uuid** | **string** | A sending domain on this account. | [optional]
**sending_name** | **string** | The from name. | [optional]
**sending_user** | **string** | The part of the from address before the at sign. | [optional]
**sms_content** | **string** | The text message, using only this notification&#39;s tokens. | [optional]
**sms_enabled** | **bool** | True to send the text message, false to stop.  Turning it on with no number uses the storefront&#39;s SMS number, and with no message saves the stock one. | [optional]
**sms_phone_number** | **string** | A phone number (E.164) on the account&#39;s Twilio account to send the text from. | [optional]
**subject** | **string** | The subject line, 1 to 150 characters. | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
