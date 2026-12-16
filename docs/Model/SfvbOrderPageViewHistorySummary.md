# # SfvbOrderPageViewHistorySummary

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**capi_count** | **int** | Events with a server to server leg, including errors and skips. | [optional]
**entry_source** | **string** | The first utm_source seen, or Direct. | [optional]
**error_count** | **int** | Events whose server to server send failed. | [optional]
**event_count** | **int** | Analytics provider events. | [optional]
**identity_mismatch_count** | **int** | Identity values sent that do not match the order. | [optional]
**pages_viewed** | **int** | Pages viewed, not counting upsell closer rows. | [optional]
**platforms** | **string[]** | The providers with at least one event. | [optional]
**referrer_host** | **string** | The host the session came from, or null for a direct visit. | [optional]
**session_span_seconds** | **int** | Seconds from the first row to the last. | [optional]
**skip_count** | **int** | Events whose server to server send was deliberately skipped. | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
