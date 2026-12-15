# # SfvbEmailRenderSms

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**draft** | **bool** | True when sms_content was rendered instead of the saved message. | [optional]
**empty_tokens** | **string[]** | Tokens the message uses that came out empty for this order. | [optional]
**encoding** | **string** | GSM-7, or UCS-2 when a character isn&#39;t in the GSM alphabet (fewer characters fit in each message). | [optional]
**length** | **int** | Its length in characters. | [optional]
**notes** | **string[]** | What to know about this preview. | [optional]
**segments** | **int** | How many messages it is sent as; carriers bill each. | [optional]
**text** | **string** | The message with its tokens filled in.  Links are shown in full; a send shortens them. | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
