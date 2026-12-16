# # SfvbOrderPageView

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**host** | **string** | The host name of the page.  Null on an upsell_closer row. | [optional]
**kind** | **string** | page, checkout, receipt or upsell_closer.  An upsell_closer row is the abandoned cart closer turning the cart into this order (or failing to), not a page. | [optional]
**meta_data** | [**\ultracart\v2\models\SfvbOrderPageViewParam[]**](SfvbOrderPageViewParam.md) | Meta data recorded with the page view, or the upsell closer&#39;s payment, route and error. | [optional]
**params** | [**\ultracart\v2\models\SfvbOrderPageViewParam[]**](SfvbOrderPageViewParam.md) | The query string parameters.  Sign in and cart tokens are always hidden. | [optional]
**path** | **string** | The path of the page, without the query string.  On an upsell_closer row, what the closer did. | [optional]
**time_on_page_seconds** | **int** | Seconds on the page, when the browser reported it. | [optional]
**url** | **string** | The whole URL as recorded, with its query string.  Only with a customer details approval; null otherwise. | [optional]
**view_dts** | **string** | When, as an ISO 8601 date and time. | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
