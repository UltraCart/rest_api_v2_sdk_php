# # SfvbOrderPageViewHistoryResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**analytics_events** | [**\ultracart\v2\models\SfvbOrderAnalyticsEvent[]**](SfvbOrderAnalyticsEvent.md) | One per platform and event id. | [optional]
**analytics_events_available** | **bool** | False when analytics provider events are not recorded completely for this session, which is the case for sessions that started before December 1 2026 (America New York time). | [optional]
**approval_expires_dts** | **string** | When that approval stops covering reads, as an ISO 8601 date and time. | [optional]
**approval_id** | **string** | The approval that covered this read, when pii_included is true. | [optional]
**customer_email** | **string** | The order&#39;s email.  Only with a customer details approval. | [optional]
**hint** | **string** | What to read next, or why something is missing. | [optional]
**order_id** | **string** | The order. | [optional]
**page_views** | [**\ultracart\v2\models\SfvbOrderPageView[]**](SfvbOrderPageView.md) | Pages in time order, then any upsell closer rows. | [optional]
**pii_included** | **bool** | True when a customer details approval covered this read, so URLs, the referrer, meta data and payloads are exactly as recorded and customer_email is set. | [optional]
**referrer** | **string** | The full referring URL.  Only with a customer details approval; summary.referrer_host has the host. | [optional]
**session_found** | **bool** | False when no analytics session could be found for the order, for example an order placed without the storefront&#39;s tracking or one whose session has not been processed yet. | [optional]
**session_start_dts** | **string** | When the session started, as an ISO 8601 date and time. | [optional]
**storefront_oid** | **int** | The storefront the order belongs to. | [optional]
**summary** | [**\ultracart\v2\models\SfvbOrderPageViewHistorySummary**](SfvbOrderPageViewHistorySummary.md) |  | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
