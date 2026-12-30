# UltraCart PHP SDK

UltraCart REST API Version 2

For more information, please visit [http://www.ultracart.com/api/](http://www.ultracart.com/api/).

Every API method has a sample for every language SDK.  See https://github.com/UltraCart/sdk_samples

## Installation & Usage

### Requirements

PHP 7.4 and later.  Works with PHP 8.

### Composer

To install the bindings via [Composer](https://getcomposer.org/), add the following to `composer.json`:

```json
{
  "require": {
    "ultracart/rest_api_v2_sdk_php": "4.1.281"
  }
}
```

Then run `composer install`

### Manual Installation
Download the files from [Packagist](https://packagist.org/packages/ultracart/rest_api_v2_sdk_php) and include `autoload.php`:

```php
<?php
require_once('/path/to/OpenAPIClient-php/vendor/autoload.php');
```

## Getting Started
See https://github.com/UltraCart/sdk_samples
This is just one sample.

Please follow the [installation procedure](#installation--usage) and then run the following:

```php
<?php

ini_set('display_errors', 1);

/*
 * OrderApi.getOrder() retrieves a single order for a given order_id.
 */

use ultracart\v2\api\OrderApi;

require_once '../vendor/autoload.php';
require_once '../constants.php';


$order_api = OrderApi::usingApiKey(Constants::API_KEY);

// The expansion variable instructs UltraCart how much information to return.  The order object is large and
// while it's easily manageable for a single order, when querying thousands of orders, is useful to reduce
// payload size.
// see www.ultracart.com/api/ for all the expansion fields available (this list below may become stale)
/*
Possible Order Expansions:
affiliate           affiliate.ledger                    auto_order
billing             channel_partner                     checkout
coupon              customer_profile                    digital_order
edi                 fraud_score                         gift
gift_certificate    internal                            item
linked_shipment     marketing                           payment
payment.transaction quote                               salesforce
shipping            shipping.tracking_number_details    summary
taxes
*/
$expansion = "item,summary,billing,shipping,shipping.tracking_number_details";

$order_id = 'DEMO-0009104390';
$api_response = $order_api->getOrder($order_id, $expansion);

if ($api_response->getError() != null) {
    error_log($api_response->getError()->getDeveloperMessage());
    error_log($api_response->getError()->getUserMessage());
    exit();
}

$order = $api_response->getOrder();

echo '<html lang="en"><body><pre>';
var_dump($order);
echo '</pre></body></html>';
```

## API Endpoints

All URIs are relative to *https://secure.ultracart.com/rest/v2*

Class | Method | HTTP request | Description
------------ | ------------- | ------------- | -------------
*AffiliateApi* | [**deleteAffiliate**](docs/Api/AffiliateApi.md#deleteaffiliate) | **DELETE** /affiliate/affiliates/{affiliate_oid} | Delete an affiliate
*AffiliateApi* | [**getAffiliate**](docs/Api/AffiliateApi.md#getaffiliate) | **GET** /affiliate/affiliates/{affiliate_oid} | Retrieve an affiliate
*AffiliateApi* | [**getAffiliatesByQuery**](docs/Api/AffiliateApi.md#getaffiliatesbyquery) | **POST** /affiliate/affiliates/query | Retrieve affiliates
*AffiliateApi* | [**getClicksByQuery**](docs/Api/AffiliateApi.md#getclicksbyquery) | **POST** /affiliate/clicks/query | Retrieve clicks
*AffiliateApi* | [**getLedgersByQuery**](docs/Api/AffiliateApi.md#getledgersbyquery) | **POST** /affiliate/ledgers/query | Retrieve ledger entries
*AffiliateApi* | [**insertAffiliate**](docs/Api/AffiliateApi.md#insertaffiliate) | **POST** /affiliate/affiliates | Insert an affiliate
*AffiliateApi* | [**sendAffiliateWelcomeEmail**](docs/Api/AffiliateApi.md#sendaffiliatewelcomeemail) | **POST** /affiliate/affiliates/{affiliate_oid}/welcome_email | Send a welcome email to an affiliate
*AffiliateApi* | [**updateAffiliate**](docs/Api/AffiliateApi.md#updateaffiliate) | **PUT** /affiliate/affiliates/{affiliate_oid} | Update an affiliate
*AutoOrderApi* | [**attemptAutoOrderRebill**](docs/Api/AutoOrderApi.md#attemptautoorderrebill) | **POST** /auto_order/auto_orders/{auto_order_oid}/rebill | Attempt a failed rebill on an auto order
*AutoOrderApi* | [**cancelAutoOrderItemByReferenceOrderId**](docs/Api/AutoOrderApi.md#cancelautoorderitembyreferenceorderid) | **POST** /auto_order/auto_orders/reference_order_id/{reference_order_id}/items/original/{original_item_id}/cancel | Cancel a single item on an auto order
*AutoOrderApi* | [**consolidateAutoOrders**](docs/Api/AutoOrderApi.md#consolidateautoorders) | **PUT** /auto_order/auto_orders/{auto_order_oid}/consolidate | Consolidates multiple auto orders
*AutoOrderApi* | [**establishAutoOrderByReferenceOrderId**](docs/Api/AutoOrderApi.md#establishautoorderbyreferenceorderid) | **POST** /auto_order/auto_orders/reference_order_id/{reference_order_id} | Establish an auto order by referencing a regular order id
*AutoOrderApi* | [**getAutoOrder**](docs/Api/AutoOrderApi.md#getautoorder) | **GET** /auto_order/auto_orders/{auto_order_oid} | Retrieve an auto order by oid
*AutoOrderApi* | [**getAutoOrderByCode**](docs/Api/AutoOrderApi.md#getautoorderbycode) | **GET** /auto_order/auto_orders/code/{auto_order_code} | Retrieve an auto order by code
*AutoOrderApi* | [**getAutoOrderByReferenceOrderId**](docs/Api/AutoOrderApi.md#getautoorderbyreferenceorderid) | **GET** /auto_order/auto_orders/reference_order_id/{reference_order_id} | Retrieve an auto order by order id
*AutoOrderApi* | [**getAutoOrderCancelReasons**](docs/Api/AutoOrderApi.md#getautoordercancelreasons) | **GET** /auto_order/auto_orders/cancel_reasons | Retrieve auto order cancel reasons.
*AutoOrderApi* | [**getAutoOrderEmails**](docs/Api/AutoOrderApi.md#getautoorderemails) | **GET** /auto_order/auto_orders/{auto_order_oid}/emails | Retrieve email delivery information for this auto order.
*AutoOrderApi* | [**getAutoOrderUpdateBillingUrl**](docs/Api/AutoOrderApi.md#getautoorderupdatebillingurl) | **GET** /auto_order/auto_orders/{auto_order_oid}/update_billing_url | Generate an auto order update billing url
*AutoOrderApi* | [**getAutoOrders**](docs/Api/AutoOrderApi.md#getautoorders) | **GET** /auto_order/auto_orders | Retrieve auto orders
*AutoOrderApi* | [**getAutoOrdersBatch**](docs/Api/AutoOrderApi.md#getautoordersbatch) | **POST** /auto_order/auto_orders/batch | Retrieve auto order batch
*AutoOrderApi* | [**getAutoOrdersByQuery**](docs/Api/AutoOrderApi.md#getautoordersbyquery) | **POST** /auto_order/auto_orders/query | Retrieve auto orders by query
*AutoOrderApi* | [**pauseAutoOrder**](docs/Api/AutoOrderApi.md#pauseautoorder) | **PUT** /auto_order/auto_orders/{auto_order_oid}/pause | Pause auto order
*AutoOrderApi* | [**updateAutoOrder**](docs/Api/AutoOrderApi.md#updateautoorder) | **PUT** /auto_order/auto_orders/{auto_order_oid} | Update an auto order
*AutoOrderApi* | [**updateAutoOrderItemAddOns**](docs/Api/AutoOrderApi.md#updateautoorderitemaddons) | **PUT** /auto_order/auto_orders/{auto_order_oid}/items/{auto_order_item_oid}/add_ons | Update an auto order item add ons
*AutoOrderApi* | [**updateAutoOrderItemFrequency**](docs/Api/AutoOrderApi.md#updateautoorderitemfrequency) | **PUT** /auto_order/auto_orders/{auto_order_oid}/items/{auto_order_item_oid}/frequency | Update an auto order item frequency
*AutoOrderApi* | [**updateAutoOrderItemProperties**](docs/Api/AutoOrderApi.md#updateautoorderitemproperties) | **PUT** /auto_order/auto_orders/{auto_order_oid}/items/{auto_order_item_oid}/properties | Update an auto order item properties
*AutoOrderApi* | [**updateAutoOrderPayment**](docs/Api/AutoOrderApi.md#updateautoorderpayment) | **PUT** /auto_order/auto_orders/{auto_order_oid}/payment | Update the payment information on an auto order
*AutoOrderApi* | [**updateAutoOrderProperties**](docs/Api/AutoOrderApi.md#updateautoorderproperties) | **PUT** /auto_order/auto_orders/{auto_order_oid}/properties | Update an auto order properties
*AutoOrderApi* | [**updateAutoOrdersBatch**](docs/Api/AutoOrderApi.md#updateautoordersbatch) | **PUT** /auto_order/auto_orders/batch | Update multiple auto orders
*BulkApi* | [**bulkCancelJob**](docs/Api/BulkApi.md#bulkcanceljob) | **DELETE** /bulk/{object}/{job_id} | Request cancellation of a bulk job
*BulkApi* | [**bulkGenerateUploadUrl**](docs/Api/BulkApi.md#bulkgenerateuploadurl) | **POST** /bulk/{object}/upload-url | Generate a presigned upload URL for a bulk payload
*BulkApi* | [**bulkGetJob**](docs/Api/BulkApi.md#bulkgetjob) | **GET** /bulk/{object}/{job_id} | Retrieve a bulk job&#39;s status and counts
*BulkApi* | [**bulkGetJobRecords**](docs/Api/BulkApi.md#bulkgetjobrecords) | **GET** /bulk/{object}/{job_id}/records | Paginate a bulk job&#39;s per-record results
*BulkApi* | [**bulkListJobs**](docs/Api/BulkApi.md#bulklistjobs) | **GET** /bulk/{object} | List bulk jobs for the calling merchant
*BulkApi* | [**bulkSubmitJob**](docs/Api/BulkApi.md#bulksubmitjob) | **POST** /bulk/{object} | Submit a bulk job
*ChannelPartnerApi* | [**cancelOrderByChannelPartnerOrderId**](docs/Api/ChannelPartnerApi.md#cancelorderbychannelpartnerorderid) | **DELETE** /channel_partner/cancel/by_channel_partner_order_id/{order_id} | Cancel channel partner order by channel partner order id
*ChannelPartnerApi* | [**cancelOrderByUltraCartOrderId**](docs/Api/ChannelPartnerApi.md#cancelorderbyultracartorderid) | **DELETE** /channel_partner/cancel/by_ultracart_order_id/{order_id} | Cancel channel partner order by UltraCart order id
*ChannelPartnerApi* | [**deleteChannelPartnerShipToPreference**](docs/Api/ChannelPartnerApi.md#deletechannelpartnershiptopreference) | **DELETE** /channel_partner/channel_partners/{channel_partner_oid}/ship_to_preferences/{channel_partner_ship_to_preference_oid} | Delete a ship to preference record for the channel partner.
*ChannelPartnerApi* | [**estimateShippingForChannelPartnerOrder**](docs/Api/ChannelPartnerApi.md#estimateshippingforchannelpartnerorder) | **POST** /channel_partner/estimate_shipping | Estimate shipping for channel partner order
*ChannelPartnerApi* | [**estimateTaxForChannelPartnerOrder**](docs/Api/ChannelPartnerApi.md#estimatetaxforchannelpartnerorder) | **POST** /channel_partner/estimate_tax | Estimate tax for channel partner order
*ChannelPartnerApi* | [**getChannelPartnerOrder**](docs/Api/ChannelPartnerApi.md#getchannelpartnerorder) | **GET** /channel_partner/orders/{order_id} | Retrieve a channel partner order
*ChannelPartnerApi* | [**getChannelPartnerOrderByChannelPartnerOrderId**](docs/Api/ChannelPartnerApi.md#getchannelpartnerorderbychannelpartnerorderid) | **GET** /channel_partner/orders/by_channel_partner_order_id/{order_id} | Retrieve a channel partner order by the channel partner order id
*ChannelPartnerApi* | [**getChannelPartnerReasonCodes**](docs/Api/ChannelPartnerApi.md#getchannelpartnerreasoncodes) | **GET** /channel_partner/channel_partners/{channel_partner_oid}/reason_codes | Retrieve reject and refund reason codes.
*ChannelPartnerApi* | [**getChannelPartnerShipToPreference**](docs/Api/ChannelPartnerApi.md#getchannelpartnershiptopreference) | **GET** /channel_partner/channel_partners/{channel_partner_oid}/ship_to_preferences/{channel_partner_ship_to_preference_oid} | Retrieve the ship to preference associated with the channel partner and the specific id.
*ChannelPartnerApi* | [**getChannelPartnerShipToPreferences**](docs/Api/ChannelPartnerApi.md#getchannelpartnershiptopreferences) | **GET** /channel_partner/channel_partners/{channel_partner_oid}/ship_to_preferences | Retrieve the ship to preferences associated with the channel partner.
*ChannelPartnerApi* | [**getChannelPartners**](docs/Api/ChannelPartnerApi.md#getchannelpartners) | **GET** /channel_partner/channel_partners | Retrieve the channel partners configured on the account.
*ChannelPartnerApi* | [**importChannelPartnerOrder**](docs/Api/ChannelPartnerApi.md#importchannelpartnerorder) | **POST** /channel_partner/import | Insert channel partner order
*ChannelPartnerApi* | [**insertChannelPartnerShipToPreference**](docs/Api/ChannelPartnerApi.md#insertchannelpartnershiptopreference) | **POST** /channel_partner/channel_partners/{channel_partner_oid}/ship_to_preferences | Insert a ship to preference record for the channel partner.
*ChannelPartnerApi* | [**refundChannelPartnerOrder**](docs/Api/ChannelPartnerApi.md#refundchannelpartnerorder) | **PUT** /channel_partner/orders/{order_id}/refund | Refund a channel partner order
*ChannelPartnerApi* | [**updateChannelPartnerShipToPreference**](docs/Api/ChannelPartnerApi.md#updatechannelpartnershiptopreference) | **PUT** /channel_partner/channel_partners/{channel_partner_oid}/ship_to_preferences/{channel_partner_ship_to_preference_oid} | Update a ship to preference record for the channel partner.
*CheckoutApi* | [**cityState**](docs/Api/CheckoutApi.md#citystate) | **POST** /checkout/city_state | City/State for Zip
*CheckoutApi* | [**finalizeOrder**](docs/Api/CheckoutApi.md#finalizeorder) | **POST** /checkout/cart/finalizeOrder | Finalize Order
*CheckoutApi* | [**getAffirmCheckout**](docs/Api/CheckoutApi.md#getaffirmcheckout) | **GET** /checkout/cart/{cart_id}/affirmCheckout | Get affirm checkout (by cart id)
*CheckoutApi* | [**getAllowedCountries**](docs/Api/CheckoutApi.md#getallowedcountries) | **POST** /checkout/allowedCountries | Allowed countries
*CheckoutApi* | [**getCart**](docs/Api/CheckoutApi.md#getcart) | **GET** /checkout/cart | Get cart
*CheckoutApi* | [**getCartByCartId**](docs/Api/CheckoutApi.md#getcartbycartid) | **GET** /checkout/cart/{cart_id} | Get cart (by cart id)
*CheckoutApi* | [**getCartByReturnCode**](docs/Api/CheckoutApi.md#getcartbyreturncode) | **GET** /checkout/return/{return_code} | Get cart (by return code)
*CheckoutApi* | [**getCartByReturnToken**](docs/Api/CheckoutApi.md#getcartbyreturntoken) | **GET** /checkout/return_token | Get cart (by return token)
*CheckoutApi* | [**getStateProvincesForCountry**](docs/Api/CheckoutApi.md#getstateprovincesforcountry) | **POST** /checkout/stateProvincesForCountry/{country_code} | Get state/province list for a country code
*CheckoutApi* | [**handoffCart**](docs/Api/CheckoutApi.md#handoffcart) | **POST** /checkout/cart/handoff | Handoff cart
*CheckoutApi* | [**login**](docs/Api/CheckoutApi.md#login) | **POST** /checkout/cart/profile/login | Profile login
*CheckoutApi* | [**logout**](docs/Api/CheckoutApi.md#logout) | **POST** /checkout/cart/profile/logout | Profile logout
*CheckoutApi* | [**register**](docs/Api/CheckoutApi.md#register) | **POST** /checkout/cart/profile/register | Profile registration
*CheckoutApi* | [**registerAffiliateClick**](docs/Api/CheckoutApi.md#registeraffiliateclick) | **POST** /checkout/affiliateClick/register | Register affiliate click
*CheckoutApi* | [**relatedItemsForCart**](docs/Api/CheckoutApi.md#relateditemsforcart) | **POST** /checkout/related_items | Related items
*CheckoutApi* | [**relatedItemsForItem**](docs/Api/CheckoutApi.md#relateditemsforitem) | **POST** /checkout/relatedItems/{item_id} | Related items (specific item)
*CheckoutApi* | [**setupBrowserKey**](docs/Api/CheckoutApi.md#setupbrowserkey) | **PUT** /checkout/browser_key | Setup Browser Application
*CheckoutApi* | [**updateCart**](docs/Api/CheckoutApi.md#updatecart) | **PUT** /checkout/cart | Update cart
*CheckoutApi* | [**validateCart**](docs/Api/CheckoutApi.md#validatecart) | **POST** /checkout/cart/validate | Validate
*ConversationApi* | [**deleteAgentProfileKnowledgeBaseDocument**](docs/Api/ConversationApi.md#deleteagentprofileknowledgebasedocument) | **DELETE** /conversation/agent/profiles/{user_id}/knowledge_base/{document_uuid} | Delete a knowledge base document
*ConversationApi* | [**deleteAgentProfileMcp**](docs/Api/ConversationApi.md#deleteagentprofilemcp) | **DELETE** /conversation/agent/profiles/{user_id}/mcps/{mcp_server_uuid} | Delete an agent MCP server
*ConversationApi* | [**deleteAgentStatusConfig**](docs/Api/ConversationApi.md#deleteagentstatusconfig) | **DELETE** /conversation/agent/status/config/{conversation_status_uuid} | Soft-deactivate a custom agent status
*ConversationApi* | [**deleteConversationCannedMessage**](docs/Api/ConversationApi.md#deleteconversationcannedmessage) | **DELETE** /conversation/canned_messages/{conversation_canned_message_oid} | Delete a conversation canned message
*ConversationApi* | [**deleteDepartment**](docs/Api/ConversationApi.md#deletedepartment) | **DELETE** /conversation/departments/{conversation_department_oid} | Delete a conversation department
*ConversationApi* | [**deleteEngagement**](docs/Api/ConversationApi.md#deleteengagement) | **DELETE** /conversation/engagements/{conversation_engagement_oid} | Delete a conversation engagement
*ConversationApi* | [**deletePbxAddress**](docs/Api/ConversationApi.md#deletepbxaddress) | **DELETE** /conversation/pbx/address/{conversationPbxAddressUuid} | Delete pbx address
*ConversationApi* | [**deletePbxAgentVoicemail**](docs/Api/ConversationApi.md#deletepbxagentvoicemail) | **DELETE** /conversation/pbx/agent/voicemails/{recording_sid} | Delete Agent Voicemail
*ConversationApi* | [**deletePbxAudio**](docs/Api/ConversationApi.md#deletepbxaudio) | **DELETE** /conversation/pbx/audio/{conversationPbxAudioUuid} | Delete pbx audio
*ConversationApi* | [**deletePbxClassOfService**](docs/Api/ConversationApi.md#deletepbxclassofservice) | **DELETE** /conversation/pbx/class_of_service/{classOfServiceUuid} | Delete pbx class of service
*ConversationApi* | [**deletePbxHardwarePhone**](docs/Api/ConversationApi.md#deletepbxhardwarephone) | **DELETE** /conversation/pbx/hardware_phone/{conversationPbxHardwarePhoneUuid} | Delete pbx hardware phone
*ConversationApi* | [**deletePbxMenu**](docs/Api/ConversationApi.md#deletepbxmenu) | **DELETE** /conversation/pbx/menu/{conversationPbxMenuUuid} | Delete pbx menu
*ConversationApi* | [**deletePbxPhoneNumber**](docs/Api/ConversationApi.md#deletepbxphonenumber) | **DELETE** /conversation/pbx/phone_number/{conversationPbxPhoneNumberUuid} | Delete pbx phoneNumber
*ConversationApi* | [**deletePbxQueue**](docs/Api/ConversationApi.md#deletepbxqueue) | **DELETE** /conversation/pbx/queue/{conversationPbxQueueUuid} | Delete pbx queue
*ConversationApi* | [**deletePbxQueueVoicemail**](docs/Api/ConversationApi.md#deletepbxqueuevoicemail) | **DELETE** /conversation/pbx/queues/{queue_uuid}/voicemails/{recording_sid} | Delete Queue Voicemail
*ConversationApi* | [**deletePbxTimeBased**](docs/Api/ConversationApi.md#deletepbxtimebased) | **DELETE** /conversation/pbx/time_based/{conversationPbxTimeBasedUuid} | Delete pbx timeBased
*ConversationApi* | [**deletePbxTimeRange**](docs/Api/ConversationApi.md#deletepbxtimerange) | **DELETE** /conversation/pbx/time_range/{conversationPbxTimeRangeUuid} | Delete pbx timeRange
*ConversationApi* | [**deletePbxVoicemailMailbox**](docs/Api/ConversationApi.md#deletepbxvoicemailmailbox) | **DELETE** /conversation/pbx/voicemail_mailbox/{conversationPbxVoicemailMailboxUuid} | Delete pbx voicemailMailbox
*ConversationApi* | [**deleteUserPbxAudio**](docs/Api/ConversationApi.md#deleteuserpbxaudio) | **DELETE** /conversation/pbx/audio/user/{conversationPbxAudioUuid} | Delete user pbx audio
*ConversationApi* | [**getAgentKeepAlive**](docs/Api/ConversationApi.md#getagentkeepalive) | **GET** /conversation/agent/keepalive | Agent keep alive
*ConversationApi* | [**getAgentProfile**](docs/Api/ConversationApi.md#getagentprofile) | **GET** /conversation/agent/profile | Get agent profile
*ConversationApi* | [**getAgentProfileKnowledgeBase**](docs/Api/ConversationApi.md#getagentprofileknowledgebase) | **GET** /conversation/agent/profiles/{user_id}/knowledge_base | Get the list of knowledge base documents associated with this agent profile
*ConversationApi* | [**getAgentProfileMcp**](docs/Api/ConversationApi.md#getagentprofilemcp) | **GET** /conversation/agent/profiles/{user_id}/mcps/{mcp_server_uuid} | Get an MCP server associated with this agent
*ConversationApi* | [**getAgentProfileMcpTools**](docs/Api/ConversationApi.md#getagentprofilemcptools) | **GET** /conversation/agent/profiles/{user_id}/mcps/{mcp_server_uuid}/tools | Get the tools available from the MCP server
*ConversationApi* | [**getAgentProfileMcps**](docs/Api/ConversationApi.md#getagentprofilemcps) | **GET** /conversation/agent/profiles/{user_id}/mcps | Get the list of MCP servers associated with this agent
*ConversationApi* | [**getAgentProfiles**](docs/Api/ConversationApi.md#getagentprofiles) | **GET** /conversation/agent/profiles | Get agent profiles
*ConversationApi* | [**getAgentStatusConfigs**](docs/Api/ConversationApi.md#getagentstatusconfigs) | **GET** /conversation/agent/status/config | List custom agent statuses
*ConversationApi* | [**getAgentStatusHeatmap**](docs/Api/ConversationApi.md#getagentstatusheatmap) | **POST** /conversation/agent/status/heatmap | Agent x hour-of-day heatmap
*ConversationApi* | [**getAgentStatusSummary**](docs/Api/ConversationApi.md#getagentstatussummary) | **GET** /conversation/agent/status/rollup/summary | Dashboard summary for a date range
*ConversationApi* | [**getAgentStatusTimeline**](docs/Api/ConversationApi.md#getagentstatustimeline) | **GET** /conversation/agent/status/history/{agent_user_id}/timeline | Day timeline for a single agent
*ConversationApi* | [**getAgentWebsocketAuthorization**](docs/Api/ConversationApi.md#getagentwebsocketauthorization) | **PUT** /conversation/agent/auth | Get agent websocket authorization
*ConversationApi* | [**getConversation**](docs/Api/ConversationApi.md#getconversation) | **GET** /conversation/conversations/{conversation_uuid} | Retrieve a conversation
*ConversationApi* | [**getConversationCannedMessages**](docs/Api/ConversationApi.md#getconversationcannedmessages) | **GET** /conversation/canned_messages | Retrieve a list of canned messages ordered by short_code
*ConversationApi* | [**getConversationContext**](docs/Api/ConversationApi.md#getconversationcontext) | **PUT** /conversation/conversations/{conversation_uuid}/context | Get a webchat conversation context
*ConversationApi* | [**getConversationDepartmentMemberList**](docs/Api/ConversationApi.md#getconversationdepartmentmemberlist) | **GET** /conversation/department_members | Retrieve a list of possible department members
*ConversationApi* | [**getConversationDepartments**](docs/Api/ConversationApi.md#getconversationdepartments) | **GET** /conversation/departments | Retrieve a list of departments ordered by name
*ConversationApi* | [**getConversationEngagement**](docs/Api/ConversationApi.md#getconversationengagement) | **GET** /conversation/engagements/{conversation_engagement_oid} | Retrieve an engagement
*ConversationApi* | [**getConversationEngagements**](docs/Api/ConversationApi.md#getconversationengagements) | **GET** /conversation/engagements | Retrieve a list of engagements ordered by name
*ConversationApi* | [**getConversationItemVariations**](docs/Api/ConversationApi.md#getconversationitemvariations) | **GET** /conversation/items/{merchant_item_id}/variations | Retrieve an item with sparse variations populated
*ConversationApi* | [**getConversationKnowledgeBaseDocumentUploadUrl**](docs/Api/ConversationApi.md#getconversationknowledgebasedocumentuploadurl) | **GET** /conversation/agent/profiles/{user_id}/knowledge_base/upload_url/{extension} | Get a pre-signed conversation knowledge base document upload URL
*ConversationApi* | [**getConversationMessages**](docs/Api/ConversationApi.md#getconversationmessages) | **GET** /conversation/conversations/{conversation_uuid}/messages/{since} | Retrieve conversation messages
*ConversationApi* | [**getConversationMultimediaUploadUrl**](docs/Api/ConversationApi.md#getconversationmultimediauploadurl) | **GET** /conversation/upload_url/{extension} | Get a presigned conversation multimedia upload URL
*ConversationApi* | [**getConversationPbxAudioUploadUrl**](docs/Api/ConversationApi.md#getconversationpbxaudiouploadurl) | **GET** /conversation/pbx/audio/upload_url/{extension} | Get a pre-signed conversation multimedia upload URL
*ConversationApi* | [**getConversationPbxCustomerSnapshot**](docs/Api/ConversationApi.md#getconversationpbxcustomersnapshot) | **POST** /conversation/pbx/customer_snapshot | Get orders and customer information for a phone number
*ConversationApi* | [**getConversationPermissions**](docs/Api/ConversationApi.md#getconversationpermissions) | **GET** /conversation/permissions | Retrieve conversation permissions
*ConversationApi* | [**getConversationWebchatQueueStatuses**](docs/Api/ConversationApi.md#getconversationwebchatqueuestatuses) | **GET** /conversation/conversations/queues/statuses | Retrieve a conversation webchat queue statuses
*ConversationApi* | [**getConversations**](docs/Api/ConversationApi.md#getconversations) | **GET** /conversation/conversations | Retrieve a list of conversation summaries newest to oldest
*ConversationApi* | [**getConversationsAutocomplete**](docs/Api/ConversationApi.md#getconversationsautocomplete) | **POST** /conversation/conversations/autocomplete | Retrieve a list of matching terms for a search field
*ConversationApi* | [**getConversationsSearch**](docs/Api/ConversationApi.md#getconversationssearch) | **POST** /conversation/conversations/search | Search conversations
*ConversationApi* | [**getLocationsForEngagement**](docs/Api/ConversationApi.md#getlocationsforengagement) | **POST** /conversation/locations | Get location data for engagement configuration
*ConversationApi* | [**getPbxAddress**](docs/Api/ConversationApi.md#getpbxaddress) | **GET** /conversation/pbx/address/{conversationPbxAddressUuid} | Get pbx address
*ConversationApi* | [**getPbxAddresses**](docs/Api/ConversationApi.md#getpbxaddresses) | **GET** /conversation/pbx/address | Get pbx addresses
*ConversationApi* | [**getPbxAgent**](docs/Api/ConversationApi.md#getpbxagent) | **GET** /conversation/pbx/agent/{conversationPbxAgentUuid} | Get pbx agent
*ConversationApi* | [**getPbxAgentVoicemail**](docs/Api/ConversationApi.md#getpbxagentvoicemail) | **GET** /conversation/pbx/agent/voicemails/{recording_sid} | Get Agent Voicemail
*ConversationApi* | [**getPbxAgentVoicemails**](docs/Api/ConversationApi.md#getpbxagentvoicemails) | **GET** /conversation/pbx/agent/voicemails | Get Agent Voicemails
*ConversationApi* | [**getPbxAgents**](docs/Api/ConversationApi.md#getpbxagents) | **GET** /conversation/pbx/agent | Get pbx agents
*ConversationApi* | [**getPbxAudio**](docs/Api/ConversationApi.md#getpbxaudio) | **GET** /conversation/pbx/audio/{conversationPbxAudioUuid} | Get pbx audio
*ConversationApi* | [**getPbxAudioUsage**](docs/Api/ConversationApi.md#getpbxaudiousage) | **GET** /conversation/pbx/audio/{conversationPbxAudioUuid}/usage | Get pbx audio usage
*ConversationApi* | [**getPbxAudios**](docs/Api/ConversationApi.md#getpbxaudios) | **GET** /conversation/pbx/audio | Get pbx audios
*ConversationApi* | [**getPbxCall**](docs/Api/ConversationApi.md#getpbxcall) | **GET** /conversation/pbx/call/{callUuid} | Get pbx call record
*ConversationApi* | [**getPbxClassOfService**](docs/Api/ConversationApi.md#getpbxclassofservice) | **GET** /conversation/pbx/class_of_service/{classOfServiceUuid} | Get pbx class of service
*ConversationApi* | [**getPbxClassesOfService**](docs/Api/ConversationApi.md#getpbxclassesofservice) | **GET** /conversation/pbx/class_of_service | Get pbx classes of service
*ConversationApi* | [**getPbxCosAuditLogs**](docs/Api/ConversationApi.md#getpbxcosauditlogs) | **GET** /conversation/pbx/class_of_service/audit_log | Get pbx class of service audit logs
*ConversationApi* | [**getPbxDefaultTimezone**](docs/Api/ConversationApi.md#getpbxdefaulttimezone) | **GET** /conversation/pbx/config/default-timezone | Get the merchant default timezone
*ConversationApi* | [**getPbxHardwarePhone**](docs/Api/ConversationApi.md#getpbxhardwarephone) | **GET** /conversation/pbx/hardware_phone/{conversationPbxHardwarePhoneUuid} | Get pbx hardware phone
*ConversationApi* | [**getPbxHardwarePhoneManufacturers**](docs/Api/ConversationApi.md#getpbxhardwarephonemanufacturers) | **GET** /conversation/pbx/hardware_phone/manufacturers | Get pbx hardware phone manufacturers
*ConversationApi* | [**getPbxHardwarePhones**](docs/Api/ConversationApi.md#getpbxhardwarephones) | **GET** /conversation/pbx/hardware_phone | Get pbx hardware phones
*ConversationApi* | [**getPbxMenu**](docs/Api/ConversationApi.md#getpbxmenu) | **GET** /conversation/pbx/menu/{conversationPbxMenuUuid} | Get pbx menu
*ConversationApi* | [**getPbxMenus**](docs/Api/ConversationApi.md#getpbxmenus) | **GET** /conversation/pbx/menu | Get pbx menus
*ConversationApi* | [**getPbxPayConnectors**](docs/Api/ConversationApi.md#getpbxpayconnectors) | **GET** /conversation/pbx/pay_connector | Get pbx pay connectors
*ConversationApi* | [**getPbxPhoneNumber**](docs/Api/ConversationApi.md#getpbxphonenumber) | **GET** /conversation/pbx/phone_number/{conversationPbxPhoneNumberUuid} | Get pbx phoneNumber
*ConversationApi* | [**getPbxPhoneNumbers**](docs/Api/ConversationApi.md#getpbxphonenumbers) | **GET** /conversation/pbx/phone_number | Get pbx phoneNumbers
*ConversationApi* | [**getPbxQueue**](docs/Api/ConversationApi.md#getpbxqueue) | **GET** /conversation/pbx/queue/{conversationPbxQueueUuid} | Get pbx queue
*ConversationApi* | [**getPbxQueueVoicemail**](docs/Api/ConversationApi.md#getpbxqueuevoicemail) | **GET** /conversation/pbx/queues/{queue_uuid}/voicemails/{recording_sid} | Get Queue Voicemail
*ConversationApi* | [**getPbxQueueVoicemails**](docs/Api/ConversationApi.md#getpbxqueuevoicemails) | **GET** /conversation/pbx/queues/{queue_uuid}/voicemails | Get Queue Voicemails
*ConversationApi* | [**getPbxQueues**](docs/Api/ConversationApi.md#getpbxqueues) | **GET** /conversation/pbx/queue | Get pbx queues
*ConversationApi* | [**getPbxTimeBased**](docs/Api/ConversationApi.md#getpbxtimebased) | **GET** /conversation/pbx/time_based/{conversationPbxTimeBasedUuid} | Get pbx timeBased
*ConversationApi* | [**getPbxTimeBaseds**](docs/Api/ConversationApi.md#getpbxtimebaseds) | **GET** /conversation/pbx/time_based | Get pbx timeBaseds
*ConversationApi* | [**getPbxTimeRange**](docs/Api/ConversationApi.md#getpbxtimerange) | **GET** /conversation/pbx/time_range/{conversationPbxTimeRangeUuid} | Get pbx timeRange
*ConversationApi* | [**getPbxTimeRanges**](docs/Api/ConversationApi.md#getpbxtimeranges) | **GET** /conversation/pbx/time_range | Get pbx timeRanges
*ConversationApi* | [**getPbxVoicemailCapabilities**](docs/Api/ConversationApi.md#getpbxvoicemailcapabilities) | **GET** /conversation/pbx/voicemail/capabilities | Get pbx voicemail capabilities
*ConversationApi* | [**getPbxVoicemailMailbox**](docs/Api/ConversationApi.md#getpbxvoicemailmailbox) | **GET** /conversation/pbx/voicemail_mailbox/{conversationPbxVoicemailMailboxUuid} | Get pbx voicemailMailbox
*ConversationApi* | [**getPbxVoicemailMailboxes**](docs/Api/ConversationApi.md#getpbxvoicemailmailboxes) | **GET** /conversation/pbx/voicemail_mailbox | Get pbx voicemailMailboxes
*ConversationApi* | [**getUserPbxAudio**](docs/Api/ConversationApi.md#getuserpbxaudio) | **GET** /conversation/pbx/audio/user/{conversationPbxAudioUuid} | Get user pbx audio
*ConversationApi* | [**getUserPbxAudios**](docs/Api/ConversationApi.md#getuserpbxaudios) | **GET** /conversation/pbx/audio/user | Get user pbx audios
*ConversationApi* | [**getVirtualAgentBudget**](docs/Api/ConversationApi.md#getvirtualagentbudget) | **GET** /conversation/virtualagent/budget | Get virtual agent budget
*ConversationApi* | [**getVirtualAgentCapabilities**](docs/Api/ConversationApi.md#getvirtualagentcapabilities) | **GET** /conversation/virtualagent/capabilities | Get virtual agent capabilities
*ConversationApi* | [**insertAgentProfileKnowledgeBaseDocument**](docs/Api/ConversationApi.md#insertagentprofileknowledgebasedocument) | **POST** /conversation/agent/profiles/{user_id}/knowledge_base | Insert a knowledge base document
*ConversationApi* | [**insertAgentProfileMcp**](docs/Api/ConversationApi.md#insertagentprofilemcp) | **POST** /conversation/agent/profiles/{user_id}/mcps | Insert an agent MCP server
*ConversationApi* | [**insertAgentStatusConfig**](docs/Api/ConversationApi.md#insertagentstatusconfig) | **POST** /conversation/agent/status/config | Create a custom agent status
*ConversationApi* | [**insertConversationCannedMessage**](docs/Api/ConversationApi.md#insertconversationcannedmessage) | **POST** /conversation/canned_messages | Insert a canned message
*ConversationApi* | [**insertConversationDepartment**](docs/Api/ConversationApi.md#insertconversationdepartment) | **POST** /conversation/departments | Insert a department
*ConversationApi* | [**insertConversationEngagement**](docs/Api/ConversationApi.md#insertconversationengagement) | **POST** /conversation/engagements | Insert a engagement
*ConversationApi* | [**insertPbxAddress**](docs/Api/ConversationApi.md#insertpbxaddress) | **POST** /conversation/pbx/address | Insert pbx address
*ConversationApi* | [**insertPbxAudio**](docs/Api/ConversationApi.md#insertpbxaudio) | **POST** /conversation/pbx/audio | Insert pbx audio
*ConversationApi* | [**insertPbxClassOfService**](docs/Api/ConversationApi.md#insertpbxclassofservice) | **POST** /conversation/pbx/class_of_service | Insert pbx class of service
*ConversationApi* | [**insertPbxHardwarePhone**](docs/Api/ConversationApi.md#insertpbxhardwarephone) | **POST** /conversation/pbx/hardware_phone | Insert pbx hardware phone
*ConversationApi* | [**insertPbxMenu**](docs/Api/ConversationApi.md#insertpbxmenu) | **POST** /conversation/pbx/menu | Insert pbx menu
*ConversationApi* | [**insertPbxQueue**](docs/Api/ConversationApi.md#insertpbxqueue) | **POST** /conversation/pbx/queue | Insert pbx queue
*ConversationApi* | [**insertPbxTimeBased**](docs/Api/ConversationApi.md#insertpbxtimebased) | **POST** /conversation/pbx/time_based | Insert pbx timeBased
*ConversationApi* | [**insertPbxTimeRange**](docs/Api/ConversationApi.md#insertpbxtimerange) | **POST** /conversation/pbx/time_range | Insert pbx timeRange
*ConversationApi* | [**insertPbxVoicemailMailbox**](docs/Api/ConversationApi.md#insertpbxvoicemailmailbox) | **POST** /conversation/pbx/voicemail_mailbox | Insert pbx voicemailMailbox
*ConversationApi* | [**insertUserPbxAudio**](docs/Api/ConversationApi.md#insertuserpbxaudio) | **POST** /conversation/pbx/audio/user | Insert user pbx audio
*ConversationApi* | [**joinAgentTestSession**](docs/Api/ConversationApi.md#joinagenttestsession) | **PUT** /conversation/agent/profiles/{user_id}/test_session/{conversation_uuid}/join | Join a test conversation as the simulated customer
*ConversationApi* | [**joinConversation**](docs/Api/ConversationApi.md#joinconversation) | **PUT** /conversation/conversations/{conversation_uuid}/join | Join a conversation
*ConversationApi* | [**leaveConversation**](docs/Api/ConversationApi.md#leaveconversation) | **DELETE** /conversation/conversations/{conversation_uuid}/leave | Leave a conversation
*ConversationApi* | [**listenedPbxAgentVoicemail**](docs/Api/ConversationApi.md#listenedpbxagentvoicemail) | **GET** /conversation/pbx/agent/voicemails/{recording_sid}/listened | Listened Agent Voicemail
*ConversationApi* | [**listenedPbxQueueVoicemail**](docs/Api/ConversationApi.md#listenedpbxqueuevoicemail) | **GET** /conversation/pbx/queues/{queue_uuid}/voicemails/{recording_sid}/listened | Listened Queue Voicemail
*ConversationApi* | [**markReadConversation**](docs/Api/ConversationApi.md#markreadconversation) | **PUT** /conversation/conversations/{conversation_uuid}/markread | Mark a conversation as read
*ConversationApi* | [**protectPbxPhoneNumber**](docs/Api/ConversationApi.md#protectpbxphonenumber) | **PUT** /conversation/pbx/phone_number/{conversationPbxPhoneNumberUuid}/protect | Protect pbx phoneNumber from deletion
*ConversationApi* | [**purchasePbxPhoneNumber**](docs/Api/ConversationApi.md#purchasepbxphonenumber) | **POST** /conversation/pbx/phone_number | Purchase pbx phone number
*ConversationApi* | [**regeneratePasswordForPbxHardwarePhone**](docs/Api/ConversationApi.md#regeneratepasswordforpbxhardwarephone) | **POST** /conversation/pbx/hardware_phone/{conversationPbxHardwarePhoneUuid}/regenerate_password | Update pbx hardware phone
*ConversationApi* | [**resetConversationPbxQueueStatistics**](docs/Api/ConversationApi.md#resetconversationpbxqueuestatistics) | **POST** /conversation/pbx/queues/{queue_uuid}/reset_statistics | reset statistics within the queue
*ConversationApi* | [**searchAgentStatusHistory**](docs/Api/ConversationApi.md#searchagentstatushistory) | **POST** /conversation/agent/status/history/search | Search agent status history
*ConversationApi* | [**searchAgentStatusRollups**](docs/Api/ConversationApi.md#searchagentstatusrollups) | **POST** /conversation/agent/status/rollup/search | Search per-(agent, day) rollups
*ConversationApi* | [**searchConversationCannedMessages**](docs/Api/ConversationApi.md#searchconversationcannedmessages) | **POST** /conversation/canned_messages/search | Search for canned messages by short_code
*ConversationApi* | [**searchPbxAvailablePhoneNumbers**](docs/Api/ConversationApi.md#searchpbxavailablephonenumbers) | **GET** /conversation/pbx/phone_number/search | Search for available phone numbers
*ConversationApi* | [**searchPbxCalls**](docs/Api/ConversationApi.md#searchpbxcalls) | **POST** /conversation/pbx/call/search | Search pbx call records
*ConversationApi* | [**smsUnsubscribeConversation**](docs/Api/ConversationApi.md#smsunsubscribeconversation) | **PUT** /conversation/conversations/{conversation_uuid}/sms_unsubscribe | Unsubscribe any SMS participants in this conversation
*ConversationApi* | [**startAgentTestSession**](docs/Api/ConversationApi.md#startagenttestsession) | **PUT** /conversation/agent/profiles/{user_id}/test_session | Start a test conversation with this AI agent
*ConversationApi* | [**startConversation**](docs/Api/ConversationApi.md#startconversation) | **PUT** /conversation/conversations | Start a conversation
*ConversationApi* | [**updateAgentProfile**](docs/Api/ConversationApi.md#updateagentprofile) | **PUT** /conversation/agent/profile | Update agent profile
*ConversationApi* | [**updateAgentProfileMcp**](docs/Api/ConversationApi.md#updateagentprofilemcp) | **POST** /conversation/agent/profiles/{user_id}/mcps/{mcp_server_uuid} | Update an agent MCP server
*ConversationApi* | [**updateAgentStatusConfig**](docs/Api/ConversationApi.md#updateagentstatusconfig) | **PUT** /conversation/agent/status/config/{conversation_status_uuid} | Update a custom agent status
*ConversationApi* | [**updateConversationCannedMessage**](docs/Api/ConversationApi.md#updateconversationcannedmessage) | **PUT** /conversation/canned_messages/{conversation_canned_message_oid} | Update a canned message
*ConversationApi* | [**updateConversationDepartment**](docs/Api/ConversationApi.md#updateconversationdepartment) | **PUT** /conversation/departments/{conversation_department_oid} | Update a department
*ConversationApi* | [**updateConversationEngagement**](docs/Api/ConversationApi.md#updateconversationengagement) | **PUT** /conversation/engagements/{conversation_engagement_oid} | Update a engagement
*ConversationApi* | [**updateConversationWebchatQueueStatus**](docs/Api/ConversationApi.md#updateconversationwebchatqueuestatus) | **PUT** /conversation/conversations/queues/{queue_name}/status | Update status within the queue
*ConversationApi* | [**updatePbxAddress**](docs/Api/ConversationApi.md#updatepbxaddress) | **PUT** /conversation/pbx/address/{conversationPbxAddressUuid} | Update pbx address
*ConversationApi* | [**updatePbxAgent**](docs/Api/ConversationApi.md#updatepbxagent) | **PUT** /conversation/pbx/agent/{conversationPbxAgentUuid} | Update pbx agent
*ConversationApi* | [**updatePbxAudio**](docs/Api/ConversationApi.md#updatepbxaudio) | **PUT** /conversation/pbx/audio/{conversationPbxAudioUuid} | Update pbx audio
*ConversationApi* | [**updatePbxCall**](docs/Api/ConversationApi.md#updatepbxcall) | **PUT** /conversation/pbx/call/{callUuid} | Update pbx call record
*ConversationApi* | [**updatePbxClassOfService**](docs/Api/ConversationApi.md#updatepbxclassofservice) | **PUT** /conversation/pbx/class_of_service/{classOfServiceUuid} | Update pbx class of service
*ConversationApi* | [**updatePbxDefaultTimezone**](docs/Api/ConversationApi.md#updatepbxdefaulttimezone) | **PUT** /conversation/pbx/config/default-timezone | Set the merchant default timezone
*ConversationApi* | [**updatePbxHardwarePhone**](docs/Api/ConversationApi.md#updatepbxhardwarephone) | **PUT** /conversation/pbx/hardware_phone/{conversationPbxHardwarePhoneUuid} | Update pbx hardware phone
*ConversationApi* | [**updatePbxMenu**](docs/Api/ConversationApi.md#updatepbxmenu) | **PUT** /conversation/pbx/menu/{conversationPbxMenuUuid} | Update pbx menu
*ConversationApi* | [**updatePbxPhoneNumber**](docs/Api/ConversationApi.md#updatepbxphonenumber) | **PUT** /conversation/pbx/phone_number/{conversationPbxPhoneNumberUuid} | Update pbx phoneNumber
*ConversationApi* | [**updatePbxQueue**](docs/Api/ConversationApi.md#updatepbxqueue) | **PUT** /conversation/pbx/queue/{conversationPbxQueueUuid} | Update pbx queue
*ConversationApi* | [**updatePbxTimeBased**](docs/Api/ConversationApi.md#updatepbxtimebased) | **PUT** /conversation/pbx/time_based/{conversationPbxTimeBasedUuid} | Update pbx timeBased
*ConversationApi* | [**updatePbxTimeRange**](docs/Api/ConversationApi.md#updatepbxtimerange) | **PUT** /conversation/pbx/time_range/{conversationPbxTimeRangeUuid} | Update pbx timeRange
*ConversationApi* | [**updatePbxVoicemailMailbox**](docs/Api/ConversationApi.md#updatepbxvoicemailmailbox) | **PUT** /conversation/pbx/voicemail_mailbox/{conversationPbxVoicemailMailboxUuid} | Update pbx voicemailMailbox
*ConversationApi* | [**updateUserPbxAudio**](docs/Api/ConversationApi.md#updateuserpbxaudio) | **PUT** /conversation/pbx/audio/user/{conversationPbxAudioUuid} | Update user pbx audio
*ConversationApi* | [**updateVirtualAgentBudget**](docs/Api/ConversationApi.md#updatevirtualagentbudget) | **PUT** /conversation/virtualagent/budget | Update virtual agent budget
*ConversationApi* | [**updateVirtualAgentCapabilities**](docs/Api/ConversationApi.md#updatevirtualagentcapabilities) | **PUT** /conversation/virtualagent/capabilities | Update virtual agent capabilities
*ConversationEmbedApi* | [**embedOauthDeviceAuthorize**](docs/Api/ConversationEmbedApi.md#embedoauthdeviceauthorize) | **POST** /conversation_embed/oauth/device/authorize | Initiate a device authorization flow for an embed widget.
*ConversationEmbedApi* | [**embedOauthRevoke**](docs/Api/ConversationEmbedApi.md#embedoauthrevoke) | **POST** /conversation_embed/oauth/device/revoke | Revoke an embed widget access or refresh token.
*ConversationEmbedApi* | [**embedOauthToken**](docs/Api/ConversationEmbedApi.md#embedoauthtoken) | **POST** /conversation_embed/oauth/device/token | Exchange a device_code or refresh_token for an access token (embed widget).
*ConversationEmbedApi* | [**getEmbedPbxAuth**](docs/Api/ConversationEmbedApi.md#getembedpbxauth) | **PUT** /conversation_embed/pbx-auth | Get PBX authorization for the embedded softphone widget.
*CouponApi* | [**deleteCoupon**](docs/Api/CouponApi.md#deletecoupon) | **DELETE** /coupon/coupons/{coupon_oid} | Delete a coupon
*CouponApi* | [**deleteCouponsByCode**](docs/Api/CouponApi.md#deletecouponsbycode) | **DELETE** /coupon/coupons/by_code | Deletes multiple coupons
*CouponApi* | [**deleteCouponsByOid**](docs/Api/CouponApi.md#deletecouponsbyoid) | **DELETE** /coupon/coupons/by_oid | Deletes multiple coupons
*CouponApi* | [**doesCouponCodeExist**](docs/Api/CouponApi.md#doescouponcodeexist) | **GET** /coupon/coupons/merchant_code/{merchant_code}/exists | Determines if a coupon merchant code already exists
*CouponApi* | [**generateCouponCodes**](docs/Api/CouponApi.md#generatecouponcodes) | **POST** /coupon/coupons/{coupon_oid}/generate_codes | Generates one time codes for a coupon
*CouponApi* | [**generateOneTimeCodesByMerchantCode**](docs/Api/CouponApi.md#generateonetimecodesbymerchantcode) | **POST** /coupon/coupons/merchant_code/{merchant_code}/generate_codes | Generates one time codes by merchant code
*CouponApi* | [**getAutoApply**](docs/Api/CouponApi.md#getautoapply) | **GET** /coupon/auto_apply | Retrieve auto apply rules and conditions
*CouponApi* | [**getCoupon**](docs/Api/CouponApi.md#getcoupon) | **GET** /coupon/coupons/{coupon_oid} | Retrieve a coupon
*CouponApi* | [**getCouponByMerchantCode**](docs/Api/CouponApi.md#getcouponbymerchantcode) | **GET** /coupon/coupons/merchant_code/{merchant_code} | Retrieve a coupon by merchant code
*CouponApi* | [**getCoupons**](docs/Api/CouponApi.md#getcoupons) | **GET** /coupon/coupons | Retrieve coupons
*CouponApi* | [**getCouponsByQuery**](docs/Api/CouponApi.md#getcouponsbyquery) | **POST** /coupon/coupons/query | Retrieve coupons by query
*CouponApi* | [**getEditorValues**](docs/Api/CouponApi.md#geteditorvalues) | **GET** /coupon/editor_values | Retrieve values needed for a coupon editor
*CouponApi* | [**insertCoupon**](docs/Api/CouponApi.md#insertcoupon) | **POST** /coupon/coupons | Insert a coupon
*CouponApi* | [**insertCoupons**](docs/Api/CouponApi.md#insertcoupons) | **POST** /coupon/coupons/batch | Insert multiple coupons
*CouponApi* | [**searchItems**](docs/Api/CouponApi.md#searchitems) | **GET** /coupon/searchItems | Searches for items to display within a coupon editor and assign to coupons
*CouponApi* | [**updateAutoApply**](docs/Api/CouponApi.md#updateautoapply) | **POST** /coupon/auto_apply | Update auto apply rules and conditions
*CouponApi* | [**updateCoupon**](docs/Api/CouponApi.md#updatecoupon) | **PUT** /coupon/coupons/{coupon_oid} | Update a coupon
*CouponApi* | [**updateCoupons**](docs/Api/CouponApi.md#updatecoupons) | **PUT** /coupon/coupons/batch | Update multiple coupons
*CouponApi* | [**uploadCouponCodes**](docs/Api/CouponApi.md#uploadcouponcodes) | **POST** /coupon/coupons/{coupon_oid}/upload_codes | Upload one-time codes for a coupon
*CustomerApi* | [**addCustomerStoreCredit**](docs/Api/CustomerApi.md#addcustomerstorecredit) | **POST** /customer/customers/{customer_profile_oid}/store_credit | Adds store credit to a customer
*CustomerApi* | [**adjustInternalCertificate**](docs/Api/CustomerApi.md#adjustinternalcertificate) | **POST** /customer/customers/{customer_profile_oid}/adjust_cashback_balance | Updates the cashback balance for a customer by updating the internal gift certificate used, creating the gift certificate if needed.
*CustomerApi* | [**adjustLoyaltyPoints**](docs/Api/CustomerApi.md#adjustloyaltypoints) | **POST** /customer/customers/{customer_profile_oid}/adjust_loyalty_points | Adjusts the loyalty points for a customer by adding a record to the loyalty ledger.
*CustomerApi* | [**deleteCustomer**](docs/Api/CustomerApi.md#deletecustomer) | **DELETE** /customer/customers/{customer_profile_oid} | Delete a customer
*CustomerApi* | [**deleteWishListItem**](docs/Api/CustomerApi.md#deletewishlistitem) | **DELETE** /customer/customers/{customer_profile_oid}/wishlist/{customer_wishlist_item_oid} | Delete a customer wishlist item
*CustomerApi* | [**getCustomer**](docs/Api/CustomerApi.md#getcustomer) | **GET** /customer/customers/{customer_profile_oid} | Retrieve a customer
*CustomerApi* | [**getCustomerByEmail**](docs/Api/CustomerApi.md#getcustomerbyemail) | **GET** /customer/customers/by_email/{email} | Retrieve a customer by Email
*CustomerApi* | [**getCustomerEditorValues**](docs/Api/CustomerApi.md#getcustomereditorvalues) | **GET** /customer/editor_values | Retrieve values needed for a customer profile editor
*CustomerApi* | [**getCustomerEmailLists**](docs/Api/CustomerApi.md#getcustomeremaillists) | **GET** /customer/email_lists | Retrieve all email lists across all storefronts
*CustomerApi* | [**getCustomerLoyalty**](docs/Api/CustomerApi.md#getcustomerloyalty) | **GET** /customer/customers/{customer_profile_oid}/loyalty | Retrieve the loyalty points, ledger and redemptions for a customer
*CustomerApi* | [**getCustomerStoreCredit**](docs/Api/CustomerApi.md#getcustomerstorecredit) | **GET** /customer/customers/{customer_profile_oid}/store_credit | Retrieve the customer store credit accumulated through loyalty programs
*CustomerApi* | [**getCustomerWishList**](docs/Api/CustomerApi.md#getcustomerwishlist) | **GET** /customer/customers/{customer_profile_oid}/wishlist | Retrieve wishlist items for customer
*CustomerApi* | [**getCustomerWishListItem**](docs/Api/CustomerApi.md#getcustomerwishlistitem) | **GET** /customer/customers/{customer_profile_oid}/wishlist/{customer_wishlist_item_oid} | Retrieve wishlist item for customer
*CustomerApi* | [**getCustomers**](docs/Api/CustomerApi.md#getcustomers) | **GET** /customer/customers | Retrieve customers
*CustomerApi* | [**getCustomersByQuery**](docs/Api/CustomerApi.md#getcustomersbyquery) | **POST** /customer/customers/query | Retrieve customers by query
*CustomerApi* | [**getCustomersForDataTables**](docs/Api/CustomerApi.md#getcustomersfordatatables) | **POST** /customer/customers/dataTables | Retrieve customers for DataTables plugin
*CustomerApi* | [**getEmailVerificationToken**](docs/Api/CustomerApi.md#getemailverificationtoken) | **POST** /customer/customers/email_verify/get_token | Create a token that can be used to verify a customer email address
*CustomerApi* | [**getMagicLink**](docs/Api/CustomerApi.md#getmagiclink) | **PUT** /customer/customers/{customer_profile_oid}/magic_link/{storefront_host_name} | getMagicLink
*CustomerApi* | [**getQuickBooksOnlineCustomers**](docs/Api/CustomerApi.md#getquickbooksonlinecustomers) | **GET** /customer/quickbooks_online/customers | Search the merchant&#39;s QuickBooks Online customers
*CustomerApi* | [**insertCustomer**](docs/Api/CustomerApi.md#insertcustomer) | **POST** /customer/customers | Insert a customer
*CustomerApi* | [**insertWishListItem**](docs/Api/CustomerApi.md#insertwishlistitem) | **POST** /customer/customers/{customer_profile_oid}/wishlist | Insert a customer wishlist item
*CustomerApi* | [**mergeCustomer**](docs/Api/CustomerApi.md#mergecustomer) | **PUT** /customer/customers/{customer_profile_oid}/merge | Merge customer into this customer
*CustomerApi* | [**searchCustomerProfileValues**](docs/Api/CustomerApi.md#searchcustomerprofilevalues) | **POST** /customer/search | Searches for all matching values (using POST)
*CustomerApi* | [**searchCustomers**](docs/Api/CustomerApi.md#searchcustomers) | **GET** /customer/customers/search | Search for customers
*CustomerApi* | [**updateCustomer**](docs/Api/CustomerApi.md#updatecustomer) | **PUT** /customer/customers/{customer_profile_oid} | Update a customer
*CustomerApi* | [**updateCustomerEmailLists**](docs/Api/CustomerApi.md#updatecustomeremaillists) | **POST** /customer/customers/{customer_profile_oid}/email_lists | Update email list subscriptions for a customer
*CustomerApi* | [**updateCustomerEmailSuppression**](docs/Api/CustomerApi.md#updatecustomeremailsuppression) | **POST** /customer/customers/{customer_profile_oid}/email_suppression | Clear email suppression for a customer
*CustomerApi* | [**updateWishListItem**](docs/Api/CustomerApi.md#updatewishlistitem) | **PUT** /customer/customers/{customer_profile_oid}/wishlist/{customer_wishlist_item_oid} | Update a customer wishlist item
*CustomerApi* | [**validateEmailVerificationToken**](docs/Api/CustomerApi.md#validateemailverificationtoken) | **POST** /customer/customers/email_verify/validate_token | Validate a token that can be used to verify a customer email address
*DatawarehouseApi* | [**analyzeCustomReport**](docs/Api/DatawarehouseApi.md#analyzecustomreport) | **PUT** /datawarehouse/custom_reports/{custom_report_oid}/analysis | Analyze a custom report
*DatawarehouseApi* | [**deleteCustomDashboard**](docs/Api/DatawarehouseApi.md#deletecustomdashboard) | **DELETE** /datawarehouse/custom_dashboards/{custom_dashboard_oid} | Delete a custom dashboard
*DatawarehouseApi* | [**deleteCustomDashboardSchedule**](docs/Api/DatawarehouseApi.md#deletecustomdashboardschedule) | **DELETE** /datawarehouse/custom_dashboards/{custom_dashboard_oid}/schedules/{custom_dashboard_schedule_oid} | Delete a custom dashboard schedule
*DatawarehouseApi* | [**deleteCustomReport**](docs/Api/DatawarehouseApi.md#deletecustomreport) | **DELETE** /datawarehouse/custom_reports/{custom_report_oid} | Delete a custom report
*DatawarehouseApi* | [**deleteReport**](docs/Api/DatawarehouseApi.md#deletereport) | **DELETE** /datawarehouse/reports/{report_oid} | Delete a report
*DatawarehouseApi* | [**dryRunReportQueries**](docs/Api/DatawarehouseApi.md#dryrunreportqueries) | **PUT** /datawarehouse/reports/dryrun | Dry run the report queries
*DatawarehouseApi* | [**executeCustomReport**](docs/Api/DatawarehouseApi.md#executecustomreport) | **PUT** /datawarehouse/custom_reports/{custom_report_oid}/execute | Execute a custom report
*DatawarehouseApi* | [**executeCustomReports**](docs/Api/DatawarehouseApi.md#executecustomreports) | **PUT** /datawarehouse/custom_reports/execute | Execute a custom reports
*DatawarehouseApi* | [**executeReportQueries**](docs/Api/DatawarehouseApi.md#executereportqueries) | **PUT** /datawarehouse/reports/execute | Execute the report queries
*DatawarehouseApi* | [**getCustomDashboard**](docs/Api/DatawarehouseApi.md#getcustomdashboard) | **GET** /datawarehouse/custom_dashboards/{custom_dashboard_oid} | Get a custom dashboard
*DatawarehouseApi* | [**getCustomDashboardSchedules**](docs/Api/DatawarehouseApi.md#getcustomdashboardschedules) | **GET** /datawarehouse/custom_dashboards/{custom_dashboard_oid}/schedules | Get custom dashboards
*DatawarehouseApi* | [**getCustomDashboards**](docs/Api/DatawarehouseApi.md#getcustomdashboards) | **GET** /datawarehouse/custom_dashboards | Get custom dashboards
*DatawarehouseApi* | [**getCustomReport**](docs/Api/DatawarehouseApi.md#getcustomreport) | **GET** /datawarehouse/custom_reports/{custom_report_oid} | Get a custom report
*DatawarehouseApi* | [**getCustomReportAccountConfig**](docs/Api/DatawarehouseApi.md#getcustomreportaccountconfig) | **GET** /datawarehouse/custom_reports/account_config | Get custom report account configuration
*DatawarehouseApi* | [**getCustomReportChartPngUploadUrl**](docs/Api/DatawarehouseApi.md#getcustomreportchartpnguploadurl) | **GET** /datawarehouse/custom_reports/{custom_report_oid}/chart_png | Upload a PNG of a custom report chart
*DatawarehouseApi* | [**getCustomReports**](docs/Api/DatawarehouseApi.md#getcustomreports) | **GET** /datawarehouse/custom_reports | Get custom reports
*DatawarehouseApi* | [**getReport**](docs/Api/DatawarehouseApi.md#getreport) | **GET** /datawarehouse/reports/{report_oid} | Get a report
*DatawarehouseApi* | [**getReportDataSet**](docs/Api/DatawarehouseApi.md#getreportdataset) | **GET** /datawarehouse/reports/dataset/{dataset_uuid} | Get a report data set
*DatawarehouseApi* | [**getReportDataSetPage**](docs/Api/DatawarehouseApi.md#getreportdatasetpage) | **GET** /datawarehouse/reports/dataset/{dataset_uuid}/pages/{page_number} | Get a report data set page
*DatawarehouseApi* | [**getReportWebsocketAuthorization**](docs/Api/DatawarehouseApi.md#getreportwebsocketauthorization) | **PUT** /datawarehouse/reports/auth | Get report websocket authorization
*DatawarehouseApi* | [**getReports**](docs/Api/DatawarehouseApi.md#getreports) | **GET** /datawarehouse/reports | Get list of reports available
*DatawarehouseApi* | [**insertCustomDashboard**](docs/Api/DatawarehouseApi.md#insertcustomdashboard) | **POST** /datawarehouse/custom_dashboards | Create a custom dashboard
*DatawarehouseApi* | [**insertCustomDashboardSchedule**](docs/Api/DatawarehouseApi.md#insertcustomdashboardschedule) | **POST** /datawarehouse/custom_dashboards/{custom_dashboard_oid}/schedules | Create a custom dashboard schedule
*DatawarehouseApi* | [**insertCustomReport**](docs/Api/DatawarehouseApi.md#insertcustomreport) | **POST** /datawarehouse/custom_reports | Create a custom report
*DatawarehouseApi* | [**insertReport**](docs/Api/DatawarehouseApi.md#insertreport) | **POST** /datawarehouse/reports | Create a report
*DatawarehouseApi* | [**updateCustomDashboard**](docs/Api/DatawarehouseApi.md#updatecustomdashboard) | **PUT** /datawarehouse/custom_dashboards/{custom_dashboard_oid} | Update a custom dashboard
*DatawarehouseApi* | [**updateCustomDashboardSchedule**](docs/Api/DatawarehouseApi.md#updatecustomdashboardschedule) | **PUT** /datawarehouse/custom_dashboards/{custom_dashboard_oid}/schedules/{custom_dashboard_schedule_oid} | Update a custom dashboard schedule
*DatawarehouseApi* | [**updateCustomReport**](docs/Api/DatawarehouseApi.md#updatecustomreport) | **PUT** /datawarehouse/custom_reports/{custom_report_oid} | Update a custom report
*DatawarehouseApi* | [**updateCustomReportAccountConfig**](docs/Api/DatawarehouseApi.md#updatecustomreportaccountconfig) | **PUT** /datawarehouse/custom_reports/account_config | Update custom report account config
*DatawarehouseApi* | [**updateReport**](docs/Api/DatawarehouseApi.md#updatereport) | **PUT** /datawarehouse/reports/{report_oid} | Update a report
*FraudApi* | [**declineEmail**](docs/Api/FraudApi.md#declineemail) | **POST** /fraud/decline_email | Decline email during checkout fraud review
*FraudApi* | [**deleteFraudRule**](docs/Api/FraudApi.md#deletefraudrule) | **DELETE** /fraud/rules/{fraud_rule_oid} | Delete a fraud rule
*FraudApi* | [**establishFraudRulesFromOrder**](docs/Api/FraudApi.md#establishfraudrulesfromorder) | **POST** /fraud/rules/from_order | Establish fraud rules from an order
*FraudApi* | [**getFraudLookupValues**](docs/Api/FraudApi.md#getfraudlookupvalues) | **GET** /fraud/lookup_values | Retrieve fraud rule lookup values
*FraudApi* | [**insertFraudRule**](docs/Api/FraudApi.md#insertfraudrule) | **POST** /fraud/rules | Insert a fraud rule
*FraudApi* | [**searchFraudRules**](docs/Api/FraudApi.md#searchfraudrules) | **POST** /fraud/rules/search | Search fraud rules
*FulfillmentApi* | [**acknowledgeOrders**](docs/Api/FulfillmentApi.md#acknowledgeorders) | **PUT** /fulfillment/distribution_centers/{distribution_center_code}/acknowledgements | Acknowledge receipt of orders.
*FulfillmentApi* | [**generatePackingSlip**](docs/Api/FulfillmentApi.md#generatepackingslip) | **GET** /fulfillment/distribution_centers/{distribution_center_code}/orders/{order_id} | Generate a packing slip for this order for the given distribution center.
*FulfillmentApi* | [**getDistributionCenterOrders**](docs/Api/FulfillmentApi.md#getdistributioncenterorders) | **GET** /fulfillment/distribution_centers/{distribution_center_code}/orders | Retrieve orders queued up for this distribution center.
*FulfillmentApi* | [**getDistributionCenters**](docs/Api/FulfillmentApi.md#getdistributioncenters) | **GET** /fulfillment/distribution_centers | Retrieve distribution centers
*FulfillmentApi* | [**shipOrders**](docs/Api/FulfillmentApi.md#shiporders) | **POST** /fulfillment/distribution_centers/{distribution_center_code}/shipments | Mark orders as shipped
*FulfillmentApi* | [**updateInventory**](docs/Api/FulfillmentApi.md#updateinventory) | **POST** /fulfillment/distribution_centers/{distribution_center_code}/inventory | Update inventory
*GiftCertificateApi* | [**addGiftCertificateLedgerEntry**](docs/Api/GiftCertificateApi.md#addgiftcertificateledgerentry) | **POST** /gift_certificate/gift_certificates/{gift_certificate_oid}/ledger_entry | Add a gift certificate ledger entry
*GiftCertificateApi* | [**createGiftCertificate**](docs/Api/GiftCertificateApi.md#creategiftcertificate) | **POST** /gift_certificate/gift_certificates | Create a gift certificate
*GiftCertificateApi* | [**deleteGiftCertificate**](docs/Api/GiftCertificateApi.md#deletegiftcertificate) | **DELETE** /gift_certificate/gift_certificates/{gift_certificate_oid} | Delete a gift certificate
*GiftCertificateApi* | [**getGiftCertificateByCode**](docs/Api/GiftCertificateApi.md#getgiftcertificatebycode) | **POST** /gift_certificate/gift_certificates/by_code/{code} | Retrieve gift certificate by code
*GiftCertificateApi* | [**getGiftCertificateByOid**](docs/Api/GiftCertificateApi.md#getgiftcertificatebyoid) | **POST** /gift_certificate/gift_certificates/{gift_certificate_oid} | Retrieve gift certificate by oid
*GiftCertificateApi* | [**getGiftCertificatesByEmail**](docs/Api/GiftCertificateApi.md#getgiftcertificatesbyemail) | **POST** /gift_certificate/gift_certificates/by_email/{email} | Retrieve gift certificate by email
*GiftCertificateApi* | [**getGiftCertificatesByQuery**](docs/Api/GiftCertificateApi.md#getgiftcertificatesbyquery) | **POST** /gift_certificate/gift_certificates/query | Retrieve gift certificates by query
*GiftCertificateApi* | [**updateGiftCertificate**](docs/Api/GiftCertificateApi.md#updategiftcertificate) | **PUT** /gift_certificate/gift_certificates/{gift_certificate_oid} | Update a gift certificate
*IntegrationLogApi* | [**getIntegrationLog**](docs/Api/IntegrationLogApi.md#getintegrationlog) | **GET** /integration_log/query/{pk}/{sk} | Retrieve an integration log
*IntegrationLogApi* | [**getIntegrationLogFile**](docs/Api/IntegrationLogApi.md#getintegrationlogfile) | **GET** /integration_log/query/{pk}/{sk}/{uuid} | Retrieve an integration log file
*IntegrationLogApi* | [**getIntegrationLogFilePdf**](docs/Api/IntegrationLogApi.md#getintegrationlogfilepdf) | **GET** /integration_log/query/{pk}/{sk}/{uuid}/pdf | Retrieve an integration log file converted to PDF
*IntegrationLogApi* | [**getIntegrationLogSummariesQuery**](docs/Api/IntegrationLogApi.md#getintegrationlogsummariesquery) | **POST** /integration_log/summary/query | Retrieve integration log summaries
*IntegrationLogApi* | [**getIntegrationLogsQuery**](docs/Api/IntegrationLogApi.md#getintegrationlogsquery) | **POST** /integration_log/query | Retrieve integration logs
*ItemApi* | [**deleteAllGatedCodes**](docs/Api/ItemApi.md#deleteallgatedcodes) | **DELETE** /item/items/{merchant_item_oid}/gated_codes | Delete all gated access codes for an item
*ItemApi* | [**deleteDigitalItem**](docs/Api/ItemApi.md#deletedigitalitem) | **DELETE** /item/digital_library/{digital_item_oid} | Delete a digital item, which is a file within the digital library, not an actual merchant item
*ItemApi* | [**deleteGatedCode**](docs/Api/ItemApi.md#deletegatedcode) | **DELETE** /item/items/{merchant_item_oid}/gated_codes/{merchant_item_gated_code_oid} | Delete a gated access code by OID
*ItemApi* | [**deleteItem**](docs/Api/ItemApi.md#deleteitem) | **DELETE** /item/items/{merchant_item_oid} | Delete an item
*ItemApi* | [**deleteReview**](docs/Api/ItemApi.md#deletereview) | **DELETE** /item/items/{merchant_item_oid}/reviews/{review_oid} | Delete a review
*ItemApi* | [**generateGatedCodes**](docs/Api/ItemApi.md#generategatedcodes) | **POST** /item/items/{merchant_item_oid}/gated_codes/generate | Generate a batch of gated access codes
*ItemApi* | [**getDigitalItem**](docs/Api/ItemApi.md#getdigitalitem) | **GET** /item/digital_library/{digital_item_oid} | Retrieve a digital item from the digital library, which are digital files that may be attached to normal items
*ItemApi* | [**getDigitalItems**](docs/Api/ItemApi.md#getdigitalitems) | **GET** /item/digital_library | Retrieve digital items from the digital library which are digital files that may be attached to normal items
*ItemApi* | [**getDigitalItemsByExternalId**](docs/Api/ItemApi.md#getdigitalitemsbyexternalid) | **GET** /item/digital_library/by_external/{external_id} | Retrieves digital items from the digital library (which are digital files that may be attached to normal items) that having a matching external id
*ItemApi* | [**getGatedCodes**](docs/Api/ItemApi.md#getgatedcodes) | **GET** /item/items/{merchant_item_oid}/gated_codes | Get gated access codes for an item
*ItemApi* | [**getInventorySnapshot**](docs/Api/ItemApi.md#getinventorysnapshot) | **GET** /item/items/inventory_snapshot | Retrieve a list of item inventories.  This method may be called once every 15 minutes.  More than that will result in a 429 response.
*ItemApi* | [**getItem**](docs/Api/ItemApi.md#getitem) | **GET** /item/items/{merchant_item_oid} | Retrieve an item
*ItemApi* | [**getItemByMerchantItemId**](docs/Api/ItemApi.md#getitembymerchantitemid) | **GET** /item/items/merchant_item_id/{merchant_item_id} | Retrieve an item by item id
*ItemApi* | [**getItems**](docs/Api/ItemApi.md#getitems) | **GET** /item/items | Retrieve items
*ItemApi* | [**getPricingTiers**](docs/Api/ItemApi.md#getpricingtiers) | **GET** /item/pricing_tiers | Retrieve pricing tiers
*ItemApi* | [**getReview**](docs/Api/ItemApi.md#getreview) | **GET** /item/items/{merchant_item_oid}/reviews/{review_oid} | Get a review
*ItemApi* | [**getReviews**](docs/Api/ItemApi.md#getreviews) | **GET** /item/items/{merchant_item_oid}/reviews | Get reviews for an item
*ItemApi* | [**getUnassociatedDigitalItems**](docs/Api/ItemApi.md#getunassociateddigitalitems) | **GET** /item/digital_library/unassociated | Retrieve digital items from the digital library (which are digital files that may be attached to normal items) not yet associated with actual items
*ItemApi* | [**insertDigitalItem**](docs/Api/ItemApi.md#insertdigitalitem) | **POST** /item/digital_library | Create a file within the digital library
*ItemApi* | [**insertGatedCode**](docs/Api/ItemApi.md#insertgatedcode) | **POST** /item/items/{merchant_item_oid}/gated_codes | Add a single gated access code to an item
*ItemApi* | [**insertItem**](docs/Api/ItemApi.md#insertitem) | **POST** /item/items | Create an item
*ItemApi* | [**insertReview**](docs/Api/ItemApi.md#insertreview) | **POST** /item/items/{merchant_item_oid}/reviews | Insert a review
*ItemApi* | [**insertUpdateItemContentAttribute**](docs/Api/ItemApi.md#insertupdateitemcontentattribute) | **POST** /item/items/{merchant_item_oid}/content/attributes | Upsert an item content attribute
*ItemApi* | [**replaceGatedCodes**](docs/Api/ItemApi.md#replacegatedcodes) | **PUT** /item/items/{merchant_item_oid}/gated_codes | Replace the full list of gated access codes for an item
*ItemApi* | [**updateDigitalItem**](docs/Api/ItemApi.md#updatedigitalitem) | **PUT** /item/digital_library/{digital_item_oid} | Updates a file within the digital library
*ItemApi* | [**updateItem**](docs/Api/ItemApi.md#updateitem) | **PUT** /item/items/{merchant_item_oid} | Update an item
*ItemApi* | [**updateItems**](docs/Api/ItemApi.md#updateitems) | **PUT** /item/items/batch | Update multiple items
*ItemApi* | [**updateReview**](docs/Api/ItemApi.md#updatereview) | **PUT** /item/items/{merchant_item_oid}/reviews/{review_oid} | Update a review
*ItemApi* | [**uploadTemporaryMultimedia**](docs/Api/ItemApi.md#uploadtemporarymultimedia) | **POST** /item/temp_multimedia | Upload an image to the temporary multimedia.
*OauthApi* | [**oauthAccessToken**](docs/Api/OauthApi.md#oauthaccesstoken) | **POST** /oauth/token | Exchange authorization code for access token.
*OauthApi* | [**oauthDeviceAuthorize**](docs/Api/OauthApi.md#oauthdeviceauthorize) | **POST** /oauth/device/authorize | Initiate a device authorization flow.
*OauthApi* | [**oauthMe**](docs/Api/OauthApi.md#oauthme) | **GET** /oauth/me | Identify the merchant account this access token belongs to.
*OauthApi* | [**oauthRevoke**](docs/Api/OauthApi.md#oauthrevoke) | **POST** /oauth/revoke | Revoke this OAuth application.
*OrderApi* | [**adjustOrderTotal**](docs/Api/OrderApi.md#adjustordertotal) | **POST** /order/orders/{order_id}/adjust_order_total/{desired_total} | Adjusts an order total
*OrderApi* | [**assignRma**](docs/Api/OrderApi.md#assignrma) | **POST** /order/orders/{order_id}/rma | Associates an RMA with an order
*OrderApi* | [**assignToAffiliate**](docs/Api/OrderApi.md#assigntoaffiliate) | **POST** /order/orders/{order_id}/assignToAffiliate | Assigns an order to an affiliate
*OrderApi* | [**blockRefundOnOrder**](docs/Api/OrderApi.md#blockrefundonorder) | **GET** /order/orders/{order_id}/refund_block | Set a refund block on an order
*OrderApi* | [**cancelOrder**](docs/Api/OrderApi.md#cancelorder) | **POST** /order/orders/{order_id}/cancel | Cancel an order
*OrderApi* | [**cancelOrderWithOptions**](docs/Api/OrderApi.md#cancelorderwithoptions) | **POST** /order/orders/{order_id}/cancel_with_options | Cancel an order with options
*OrderApi* | [**deleteOrder**](docs/Api/OrderApi.md#deleteorder) | **DELETE** /order/orders/{order_id} | Delete an order
*OrderApi* | [**duplicateOrder**](docs/Api/OrderApi.md#duplicateorder) | **POST** /order/orders/{order_id}/duplicate | Duplicate an order
*OrderApi* | [**format**](docs/Api/OrderApi.md#format) | **POST** /order/orders/{order_id}/format | Format order
*OrderApi* | [**generateInvoice**](docs/Api/OrderApi.md#generateinvoice) | **GET** /order/orders/{order_id}/invoice | Generate an invoice for this order.
*OrderApi* | [**generateOrderToken**](docs/Api/OrderApi.md#generateordertoken) | **GET** /order/orders/token/{order_id} | Generate an order token for a given order id
*OrderApi* | [**generatePackingSlipAllDC**](docs/Api/OrderApi.md#generatepackingslipalldc) | **GET** /order/orders/{order_id}/packing_slip | Generate a packing slip for this order across all distribution centers.
*OrderApi* | [**generatePackingSlipSpecificDC**](docs/Api/OrderApi.md#generatepackingslipspecificdc) | **GET** /order/orders/{order_id}/packing_slip/{distribution_center_code} | Generate a packing slip for this order for the given distribution center.
*OrderApi* | [**getAccountsReceivableDetailValueHistogram**](docs/Api/OrderApi.md#getaccountsreceivabledetailvaluehistogram) | **GET** /order/accounts_receivable/detail_value_histogram | Retrieve a value histogram for a given AR transaction-detail name
*OrderApi* | [**getAccountsReceivableGatewayDetailNames**](docs/Api/OrderApi.md#getaccountsreceivablegatewaydetailnames) | **GET** /order/accounts_receivable/gateway_detail_names | Retrieve gateway / detail-name picker data for the AR filter modal
*OrderApi* | [**getAccountsReceivableRetryConfig**](docs/Api/OrderApi.md#getaccountsreceivableretryconfig) | **GET** /order/accountsReceivableRetryConfig | Retrieve A/R Retry Configuration
*OrderApi* | [**getAccountsReceivableRetryStats**](docs/Api/OrderApi.md#getaccountsreceivableretrystats) | **GET** /order/accountsReceivableRetryConfig/stats | Retrieve A/R Retry Statistics
*OrderApi* | [**getOrder**](docs/Api/OrderApi.md#getorder) | **GET** /order/orders/{order_id} | Retrieve an order
*OrderApi* | [**getOrderByToken**](docs/Api/OrderApi.md#getorderbytoken) | **POST** /order/orders/token | Retrieve an order using a token
*OrderApi* | [**getOrderCustomerActivity**](docs/Api/OrderApi.md#getordercustomeractivity) | **GET** /order/orders/{order_id}/customer_activity | Retrieve customer activity for this order.
*OrderApi* | [**getOrderEdiDocuments**](docs/Api/OrderApi.md#getorderedidocuments) | **GET** /order/orders/{order_id}/edi | Retrieve EDI documents associated with this order.
*OrderApi* | [**getOrderEmails**](docs/Api/OrderApi.md#getorderemails) | **GET** /order/orders/{order_id}/emails | Retrieve email delivery information for this order.
*OrderApi* | [**getOrderPageViewHistory**](docs/Api/OrderApi.md#getorderpageviewhistory) | **GET** /order/orders/{order_id}/page_view_history | Retrieve page view history for this order.
*OrderApi* | [**getOrderUpsellCart**](docs/Api/OrderApi.md#getorderupsellcart) | **PUT** /order/orders/{order_id}/upsell_with_cart | Get Order Upsell Cart
*OrderApi* | [**getOrders**](docs/Api/OrderApi.md#getorders) | **GET** /order/orders | Retrieve orders
*OrderApi* | [**getOrdersBatch**](docs/Api/OrderApi.md#getordersbatch) | **POST** /order/orders/batch | Retrieve order batch
*OrderApi* | [**getOrdersByQuery**](docs/Api/OrderApi.md#getordersbyquery) | **POST** /order/orders/query | Retrieve orders by query
*OrderApi* | [**getOrdersByRma**](docs/Api/OrderApi.md#getordersbyrma) | **GET** /order/orders/rma/{rma} | Retrieve orders by RMA
*OrderApi* | [**getUpdateBillingUrl**](docs/Api/OrderApi.md#getupdatebillingurl) | **GET** /order/orders/{order_id}/auto_order_update_billing_url | Generate an auto order update billing url
*OrderApi* | [**heldOrderAddItemsAndRelease**](docs/Api/OrderApi.md#heldorderadditemsandrelease) | **PUT** /order/orders/{order_id}/hold/add_items_and_release | Add items and release a held order
*OrderApi* | [**heldOrderRelease**](docs/Api/OrderApi.md#heldorderrelease) | **PUT** /order/orders/{order_id}/hold/release | Release a held order
*OrderApi* | [**insertOrder**](docs/Api/OrderApi.md#insertorder) | **POST** /order/orders | Insert an order
*OrderApi* | [**isRefundableOrder**](docs/Api/OrderApi.md#isrefundableorder) | **GET** /order/orders/{order_id}/refundable | Determine if an order can be refunded
*OrderApi* | [**processPayment**](docs/Api/OrderApi.md#processpayment) | **POST** /order/orders/{order_id}/process_payment | Process payment
*OrderApi* | [**refundOrder**](docs/Api/OrderApi.md#refundorder) | **PUT** /order/orders/{order_id}/refund | Refund an order
*OrderApi* | [**replaceOrderItemMerchantItemId**](docs/Api/OrderApi.md#replaceorderitemmerchantitemid) | **PUT** /order/orders/{order_id}/replace_item_id | Replaces an order item id
*OrderApi* | [**replacement**](docs/Api/OrderApi.md#replacement) | **POST** /order/orders/{order_id}/replacement | Replacement order
*OrderApi* | [**resendReceipt**](docs/Api/OrderApi.md#resendreceipt) | **POST** /order/orders/{order_id}/resend_receipt | Resend receipt
*OrderApi* | [**resendShipmentConfirmation**](docs/Api/OrderApi.md#resendshipmentconfirmation) | **POST** /order/orders/{order_id}/resend_shipment_confirmation | Resend shipment confirmation
*OrderApi* | [**sendUpdateBillingEmail**](docs/Api/OrderApi.md#sendupdatebillingemail) | **POST** /order/orders/{order_id}/send_update_billing_email | Send update billing email
*OrderApi* | [**unblockRefundOnOrder**](docs/Api/OrderApi.md#unblockrefundonorder) | **GET** /order/orders/{order_id}/refund_unblock | Remove a refund block on an order
*OrderApi* | [**updateAccountsReceivableRetryConfig**](docs/Api/OrderApi.md#updateaccountsreceivableretryconfig) | **POST** /order/accountsReceivableRetryConfig | Update A/R Retry Configuration
*OrderApi* | [**updateOrder**](docs/Api/OrderApi.md#updateorder) | **PUT** /order/orders/{order_id} | Update an order
*OrderApi* | [**validateOrder**](docs/Api/OrderApi.md#validateorder) | **POST** /order/validate | Validate
*SfvbApi* | [**addSfvbPageBlogPosts**](docs/Api/SfvbApi.md#addsfvbpageblogposts) | **POST** /sfvb/storefronts/{storefront_oid}/pages/blog_posts/add | Assign blog posts to a page
*SfvbApi* | [**addSfvbPageItems**](docs/Api/SfvbApi.md#addsfvbpageitems) | **POST** /sfvb/storefronts/{storefront_oid}/pages/items/add | Assign items to a page
*SfvbApi* | [**archiveSfvbCampaign**](docs/Api/SfvbApi.md#archivesfvbcampaign) | **PUT** /sfvb/storefronts/{storefront_oid}/campaigns/{campaign_uuid}/archive | Archive or unarchive a campaign
*SfvbApi* | [**archiveSfvbCommsList**](docs/Api/SfvbApi.md#archivesfvbcommslist) | **PUT** /sfvb/storefronts/{storefront_oid}/lists/{list_uuid}/archive | Archive an email list
*SfvbApi* | [**archiveSfvbCommsSegment**](docs/Api/SfvbApi.md#archivesfvbcommssegment) | **PUT** /sfvb/storefronts/{storefront_oid}/segments/{segment_uuid}/archive | Archive a segment
*SfvbApi* | [**archiveSfvbFlow**](docs/Api/SfvbApi.md#archivesfvbflow) | **PUT** /sfvb/storefronts/{storefront_oid}/flows/{flow_uuid}/archive | Archive or unarchive a flow
*SfvbApi* | [**archiveSfvbUpsellPath**](docs/Api/SfvbApi.md#archivesfvbupsellpath) | **POST** /sfvb/storefronts/{storefront_oid}/upsell_paths/{upsell_path_oid}/archive | Archive an upsell path
*SfvbApi* | [**attachSfvbBlogPostImage**](docs/Api/SfvbApi.md#attachsfvbblogpostimage) | **POST** /sfvb/storefronts/{storefront_oid}/blog_posts/{blog_post_oid}/images/attach | Attach an image to a blog post
*SfvbApi* | [**backfillSfvbCommsFlow**](docs/Api/SfvbApi.md#backfillsfvbcommsflow) | **POST** /sfvb/storefronts/{storefront_oid}/comms/flows/{flow_uuid}/backfill | Back populate a live flow, or count who it would enroll
*SfvbApi* | [**checkSfvbRedirect**](docs/Api/SfvbApi.md#checksfvbredirect) | **POST** /sfvb/storefronts/{storefront_oid}/redirects/check | Check a redirect rule without creating it
*SfvbApi* | [**clearSfvbLibraryScreenshot**](docs/Api/SfvbApi.md#clearsfvblibraryscreenshot) | **DELETE** /sfvb/storefronts/{storefront_oid}/library/{library_oid}/screenshot | Remove a library entry&#39;s screenshot
*SfvbApi* | [**cloneSfvbCampaign**](docs/Api/SfvbApi.md#clonesfvbcampaign) | **POST** /sfvb/storefronts/{storefront_oid}/campaigns/{campaign_uuid}/clone | Copy a campaign on the same storefront
*SfvbApi* | [**cloneSfvbFlow**](docs/Api/SfvbApi.md#clonesfvbflow) | **POST** /sfvb/storefronts/{storefront_oid}/flows/{flow_uuid}/clone | Copy a flow on the same storefront
*SfvbApi* | [**compileSfvbCjson**](docs/Api/SfvbApi.md#compilesfvbcjson) | **POST** /sfvb/cjson/compile | Compile CJSON to Velocity
*SfvbApi* | [**createSfvbCampaign**](docs/Api/SfvbApi.md#createsfvbcampaign) | **POST** /sfvb/storefronts/{storefront_oid}/campaigns | Create a draft campaign
*SfvbApi* | [**createSfvbFlow**](docs/Api/SfvbApi.md#createsfvbflow) | **POST** /sfvb/storefronts/{storefront_oid}/flows | Create a draft flow
*SfvbApi* | [**createSfvbLibraryEntry**](docs/Api/SfvbApi.md#createsfvblibraryentry) | **POST** /sfvb/storefronts/{storefront_oid}/library | Save a fragment to the library
*SfvbApi* | [**createSfvbPreviewAccess**](docs/Api/SfvbApi.md#createsfvbpreviewaccess) | **POST** /sfvb/storefronts/{storefront_oid}/preview_access | One time link that opens a preview in a browser with no UltraCart login
*SfvbApi* | [**createSfvbPreviewSession**](docs/Api/SfvbApi.md#createsfvbpreviewsession) | **POST** /sfvb/storefronts/{storefront_oid}/preview_sessions | Create a preview session
*SfvbApi* | [**deleteSfvbAffiliateNetwork**](docs/Api/SfvbApi.md#deletesfvbaffiliatenetwork) | **DELETE** /sfvb/storefronts/{storefront_oid}/tracking/affiliate_networks/{affiliate_network_oid} | Delete an affiliate network
*SfvbApi* | [**deleteSfvbApproval**](docs/Api/SfvbApi.md#deletesfvbapproval) | **DELETE** /sfvb/approvals/{approval_id} | Cancel a pending approval request
*SfvbApi* | [**deleteSfvbBlogPost**](docs/Api/SfvbApi.md#deletesfvbblogpost) | **DELETE** /sfvb/storefronts/{storefront_oid}/blog_posts/{blog_post_oid} | Delete a blog post
*SfvbApi* | [**deleteSfvbCommsCampaignFolder**](docs/Api/SfvbApi.md#deletesfvbcommscampaignfolder) | **DELETE** /sfvb/storefronts/{storefront_oid}/campaign_folders/{folder_uuid} | Delete a campaign folder
*SfvbApi* | [**deleteSfvbCommsFlowFolder**](docs/Api/SfvbApi.md#deletesfvbcommsflowfolder) | **DELETE** /sfvb/storefronts/{storefront_oid}/flow_folders/{folder_uuid} | Delete a flow folder
*SfvbApi* | [**deleteSfvbCommsFolder**](docs/Api/SfvbApi.md#deletesfvbcommsfolder) | **DELETE** /sfvb/storefronts/{storefront_oid}/list_segment_folders/{folder_uuid} | Delete a list and segment folder
*SfvbApi* | [**deleteSfvbCommsSendingDomain**](docs/Api/SfvbApi.md#deletesfvbcommssendingdomain) | **DELETE** /sfvb/comms/sending_domains/{domain} | Remove a sending domain
*SfvbApi* | [**deleteSfvbCommsTwilioAccount**](docs/Api/SfvbApi.md#deletesfvbcommstwilioaccount) | **DELETE** /sfvb/comms/twilio_account | Remove the Twilio account
*SfvbApi* | [**deleteSfvbCoupon**](docs/Api/SfvbApi.md#deletesfvbcoupon) | **DELETE** /sfvb/coupons/{coupon_oid} | Delete a coupon
*SfvbApi* | [**deleteSfvbFile**](docs/Api/SfvbApi.md#deletesfvbfile) | **DELETE** /sfvb/storefronts/{storefront_oid}/files | Delete a storefront file
*SfvbApi* | [**deleteSfvbItemAttribute**](docs/Api/SfvbApi.md#deletesfvbitemattribute) | **DELETE** /sfvb/storefronts/{storefront_oid}/items/attributes | Delete an attribute from an item
*SfvbApi* | [**deleteSfvbItemMultimedia**](docs/Api/SfvbApi.md#deletesfvbitemmultimedia) | **DELETE** /sfvb/storefronts/{storefront_oid}/items/multimedia | Detach an image from an item
*SfvbApi* | [**deleteSfvbLibraryEntry**](docs/Api/SfvbApi.md#deletesfvblibraryentry) | **DELETE** /sfvb/storefronts/{storefront_oid}/library/{library_oid} | Delete or retire a library entry
*SfvbApi* | [**deleteSfvbNotFoundEntry**](docs/Api/SfvbApi.md#deletesfvbnotfoundentry) | **DELETE** /sfvb/storefronts/{storefront_oid}/not_found/{not_found_id} | Remove a 404 path from the log
*SfvbApi* | [**deleteSfvbPageMultimedia**](docs/Api/SfvbApi.md#deletesfvbpagemultimedia) | **DELETE** /sfvb/storefronts/{storefront_oid}/pages/multimedia | Detach an image from a page
*SfvbApi* | [**deleteSfvbPreviewSession**](docs/Api/SfvbApi.md#deletesfvbpreviewsession) | **DELETE** /sfvb/storefronts/{storefront_oid}/preview_sessions/{preview_session_id} | Delete a preview session
*SfvbApi* | [**deleteSfvbRedirect**](docs/Api/SfvbApi.md#deletesfvbredirect) | **DELETE** /sfvb/storefronts/{storefront_oid}/redirects/{redirect_id} | Delete a redirect rule
*SfvbApi* | [**deleteSfvbRedirects**](docs/Api/SfvbApi.md#deletesfvbredirects) | **POST** /sfvb/storefronts/{storefront_oid}/redirects/delete | Delete up to 5,000 redirect rules in one call
*SfvbApi* | [**deleteSfvbSecretRequest**](docs/Api/SfvbApi.md#deletesfvbsecretrequest) | **DELETE** /sfvb/secrets/{request_id} | Cancel a pending secret request
*SfvbApi* | [**deleteSfvbSequenceStep**](docs/Api/SfvbApi.md#deletesfvbsequencestep) | **DELETE** /sfvb/storefronts/{storefront_oid}/sequences/{sequence_uuid}/steps/{step_uuid} | Remove one step
*SfvbApi* | [**deleteSfvbSmartAttribution**](docs/Api/SfvbApi.md#deletesfvbsmartattribution) | **DELETE** /sfvb/storefronts/{storefront_oid}/smart_attribution | Delete a storefront&#39;s Smart Attribution configuration
*SfvbApi* | [**deleteSfvbTrackingProvider**](docs/Api/SfvbApi.md#deletesfvbtrackingprovider) | **DELETE** /sfvb/storefronts/{storefront_oid}/tracking/providers/{provider} | Clear one tracking provider
*SfvbApi* | [**deleteSfvbUtmShortcode**](docs/Api/SfvbApi.md#deletesfvbutmshortcode) | **DELETE** /sfvb/storefronts/{storefront_oid}/utm_shortcodes/{shortcode_oid} | Delete a UTM shortcode
*SfvbApi* | [**detachSfvbBlogPostImage**](docs/Api/SfvbApi.md#detachsfvbblogpostimage) | **POST** /sfvb/storefronts/{storefront_oid}/blog_posts/{blog_post_oid}/images/detach | Detach an image from a blog post
*SfvbApi* | [**disableSfvbI18nLanguage**](docs/Api/SfvbApi.md#disablesfvbi18nlanguage) | **POST** /sfvb/storefronts/{storefront_oid}/i18n/languages/{code}/disable | Disable a language
*SfvbApi* | [**disableSfvbUpsellOffer**](docs/Api/SfvbApi.md#disablesfvbupselloffer) | **POST** /sfvb/storefronts/{storefront_oid}/upsell_offers/{upsell_offer_oid}/disable | Disable an upsell offer
*SfvbApi* | [**disableSfvbUpsellPath**](docs/Api/SfvbApi.md#disablesfvbupsellpath) | **POST** /sfvb/storefronts/{storefront_oid}/upsell_paths/{upsell_path_oid}/disable | Disable an upsell path
*SfvbApi* | [**downloadSfvbFile**](docs/Api/SfvbApi.md#downloadsfvbfile) | **GET** /sfvb/storefronts/{storefront_oid}/files/download | Read a storefront file&#39;s raw bytes
*SfvbApi* | [**dryRunSfvbBlogPostTranslationBatch**](docs/Api/SfvbApi.md#dryrunsfvbblogposttranslationbatch) | **POST** /sfvb/storefronts/{storefront_oid}/blog_posts/translations/batch/dry_run | Check hand translations across many blog posts without storing them
*SfvbApi* | [**dryRunSfvbCouponItemBatch**](docs/Api/SfvbApi.md#dryrunsfvbcouponitembatch) | **POST** /sfvb/coupons/item_batch/dry_run | Check item changes across coupons without writing them
*SfvbApi* | [**dryRunSfvbItemAttributeBatch**](docs/Api/SfvbApi.md#dryrunsfvbitemattributebatch) | **POST** /sfvb/storefronts/{storefront_oid}/items/attributes/batch/dry_run | Check attribute changes across many items without writing them
*SfvbApi* | [**dryRunSfvbItemDefaultPage**](docs/Api/SfvbApi.md#dryrunsfvbitemdefaultpage) | **POST** /sfvb/storefronts/{storefront_oid}/items/default_page/dry_run | Check moving items&#39; default (canonical) pages
*SfvbApi* | [**dryRunSfvbItemTranslationBatch**](docs/Api/SfvbApi.md#dryrunsfvbitemtranslationbatch) | **POST** /sfvb/storefronts/{storefront_oid}/items/translations/batch/dry_run | Check hand translations across many items without storing them
*SfvbApi* | [**dryRunSfvbPageTranslationBatch**](docs/Api/SfvbApi.md#dryrunsfvbpagetranslationbatch) | **POST** /sfvb/storefronts/{storefront_oid}/pages/translations/batch/dry_run | Check hand translations across many pages without storing them
*SfvbApi* | [**dryRunSfvbRedirectDelete**](docs/Api/SfvbApi.md#dryrunsfvbredirectdelete) | **POST** /sfvb/storefronts/{storefront_oid}/redirects/delete/dry_run | Check a batch delete of redirect rules without writing it
*SfvbApi* | [**dryRunSfvbRedirectImport**](docs/Api/SfvbApi.md#dryrunsfvbredirectimport) | **POST** /sfvb/storefronts/{storefront_oid}/redirects/import/dry_run | Check a redirect import without writing it
*SfvbApi* | [**duplicateSfvbLibraryEntry**](docs/Api/SfvbApi.md#duplicatesfvblibraryentry) | **POST** /sfvb/storefronts/{storefront_oid}/library/{library_oid}/duplicate | Copy a library entry into a new private entry
*SfvbApi* | [**duplicateSfvbPage**](docs/Api/SfvbApi.md#duplicatesfvbpage) | **POST** /sfvb/storefronts/{storefront_oid}/pages/duplicate | Copy a page to a new path
*SfvbApi* | [**duplicateSfvbTheme**](docs/Api/SfvbApi.md#duplicatesfvbtheme) | **POST** /sfvb/storefronts/{storefront_oid}/themes/{theme_oid}/duplicate | Duplicate a theme
*SfvbApi* | [**duplicateSfvbUpsellOffer**](docs/Api/SfvbApi.md#duplicatesfvbupselloffer) | **POST** /sfvb/storefronts/{storefront_oid}/upsell_offers/{upsell_offer_oid}/duplicate | Duplicate an upsell offer
*SfvbApi* | [**duplicateSfvbUpsellPath**](docs/Api/SfvbApi.md#duplicatesfvbupsellpath) | **POST** /sfvb/storefronts/{storefront_oid}/upsell_paths/{upsell_path_oid}/duplicate | Duplicate an upsell path or one of its variations
*SfvbApi* | [**enableSfvbI18nLanguage**](docs/Api/SfvbApi.md#enablesfvbi18nlanguage) | **POST** /sfvb/storefronts/{storefront_oid}/i18n/languages/{code}/enable | Enable a language
*SfvbApi* | [**enableSfvbSmartAttribution**](docs/Api/SfvbApi.md#enablesfvbsmartattribution) | **POST** /sfvb/storefronts/{storefront_oid}/smart_attribution/enable | Turn Smart Attribution on in report_only mode
*SfvbApi* | [**enableSfvbUpsellOffer**](docs/Api/SfvbApi.md#enablesfvbupselloffer) | **POST** /sfvb/storefronts/{storefront_oid}/upsell_offers/{upsell_offer_oid}/enable | Enable an upsell offer
*SfvbApi* | [**enableSfvbUpsellPath**](docs/Api/SfvbApi.md#enablesfvbupsellpath) | **POST** /sfvb/storefronts/{storefront_oid}/upsell_paths/{upsell_path_oid}/enable | Enable an upsell path
*SfvbApi* | [**endSfvbExperiment**](docs/Api/SfvbApi.md#endsfvbexperiment) | **POST** /sfvb/storefronts/{storefront_oid}/experiments/{experiment_oid}/end | End an experiment
*SfvbApi* | [**exportSfvbNotFound**](docs/Api/SfvbApi.md#exportsfvbnotfound) | **GET** /sfvb/storefronts/{storefront_oid}/not_found/export | Export the open 404 paths
*SfvbApi* | [**favoriteSfvbLibraryEntry**](docs/Api/SfvbApi.md#favoritesfvblibraryentry) | **PUT** /sfvb/storefronts/{storefront_oid}/library/{library_oid}/favorite | Favorite a library entry
*SfvbApi* | [**fixSfvbNotFoundEntry**](docs/Api/SfvbApi.md#fixsfvbnotfoundentry) | **POST** /sfvb/storefronts/{storefront_oid}/not_found/{not_found_id}/fixed | Mark a 404 path fixed
*SfvbApi* | [**flushSfvbStoreFrontCache**](docs/Api/SfvbApi.md#flushsfvbstorefrontcache) | **POST** /sfvb/cache/flush | Flush the StoreFront page cache
*SfvbApi* | [**getSfvbAffiliateNetwork**](docs/Api/SfvbApi.md#getsfvbaffiliatenetwork) | **GET** /sfvb/storefronts/{storefront_oid}/tracking/affiliate_networks/{affiliate_network_oid} | Read one affiliate network
*SfvbApi* | [**getSfvbAffiliateNetworks**](docs/Api/SfvbApi.md#getsfvbaffiliatenetworks) | **GET** /sfvb/storefronts/{storefront_oid}/tracking/affiliate_networks | List a storefront&#39;s affiliate networks
*SfvbApi* | [**getSfvbApproval**](docs/Api/SfvbApi.md#getsfvbapproval) | **GET** /sfvb/approvals/{approval_id} | Read one approval request
*SfvbApi* | [**getSfvbApprovals**](docs/Api/SfvbApi.md#getsfvbapprovals) | **GET** /sfvb/approvals | List this sign-in&#39;s approval requests
*SfvbApi* | [**getSfvbBlogPost**](docs/Api/SfvbApi.md#getsfvbblogpost) | **GET** /sfvb/storefronts/{storefront_oid}/blog_posts/{blog_post_oid} | Read a blog post
*SfvbApi* | [**getSfvbBlogPostTranslations**](docs/Api/SfvbApi.md#getsfvbblogposttranslations) | **GET** /sfvb/storefronts/{storefront_oid}/blog_posts/{blog_post_oid}/translations | Read a blog post&#39;s title, body and excerpt translations
*SfvbApi* | [**getSfvbCampaign**](docs/Api/SfvbApi.md#getsfvbcampaign) | **GET** /sfvb/storefronts/{storefront_oid}/campaigns/{campaign_uuid} | Get a campaign
*SfvbApi* | [**getSfvbCjsonUsedElements**](docs/Api/SfvbApi.md#getsfvbcjsonusedelements) | **POST** /sfvb/cjson/elements | Element types used by a container
*SfvbApi* | [**getSfvbCodeLibraryEmail**](docs/Api/SfvbApi.md#getsfvbcodelibraryemail) | **GET** /sfvb/storefronts/{storefront_oid}/code_library/emails/{library_item_oid} | One code library email item, with its body and file list
*SfvbApi* | [**getSfvbCommsCampaignFolder**](docs/Api/SfvbApi.md#getsfvbcommscampaignfolder) | **GET** /sfvb/storefronts/{storefront_oid}/campaign_folders/{folder_uuid} | Read one campaign folder
*SfvbApi* | [**getSfvbCommsCampaignFolders**](docs/Api/SfvbApi.md#getsfvbcommscampaignfolders) | **GET** /sfvb/storefronts/{storefront_oid}/campaign_folders | List the campaign folders
*SfvbApi* | [**getSfvbCommsDashboardStats**](docs/Api/SfvbApi.md#getsfvbcommsdashboardstats) | **GET** /sfvb/storefronts/{storefront_oid}/comms/stats/dashboard | Read every flow&#39;s and campaign&#39;s counts over a window, with the account&#39;s daily sending
*SfvbApi* | [**getSfvbCommsEmailClicks**](docs/Api/SfvbApi.md#getsfvbcommsemailclicks) | **GET** /sfvb/storefronts/{storefront_oid}/comms/sequences/{commseq_uuid}/emails/{email_uuid}/clicks | Read each link in one email and how often it was clicked
*SfvbApi* | [**getSfvbCommsFlowFolder**](docs/Api/SfvbApi.md#getsfvbcommsflowfolder) | **GET** /sfvb/storefronts/{storefront_oid}/flow_folders/{folder_uuid} | Read one flow folder
*SfvbApi* | [**getSfvbCommsFlowFolders**](docs/Api/SfvbApi.md#getsfvbcommsflowfolders) | **GET** /sfvb/storefronts/{storefront_oid}/flow_folders | List the flow folders
*SfvbApi* | [**getSfvbCommsFolder**](docs/Api/SfvbApi.md#getsfvbcommsfolder) | **GET** /sfvb/storefronts/{storefront_oid}/list_segment_folders/{folder_uuid} | Read one list and segment folder
*SfvbApi* | [**getSfvbCommsFolders**](docs/Api/SfvbApi.md#getsfvbcommsfolders) | **GET** /sfvb/storefronts/{storefront_oid}/list_segment_folders | List the list and segment folders
*SfvbApi* | [**getSfvbCommsList**](docs/Api/SfvbApi.md#getsfvbcommslist) | **GET** /sfvb/storefronts/{storefront_oid}/lists/{list_uuid} | Read one email list
*SfvbApi* | [**getSfvbCommsListMembers**](docs/Api/SfvbApi.md#getsfvbcommslistmembers) | **GET** /sfvb/storefronts/{storefront_oid}/lists/{list_uuid}/members | Read one page of a list&#39;s members
*SfvbApi* | [**getSfvbCommsLookup**](docs/Api/SfvbApi.md#getsfvbcommslookup) | **GET** /sfvb/comms/lookup | Find which storefront a communications uuid lives on
*SfvbApi* | [**getSfvbCommsPlan**](docs/Api/SfvbApi.md#getsfvbcommsplan) | **GET** /sfvb/storefronts/{storefront_oid}/comms/plan | Read the account&#39;s communications plan and sending health
*SfvbApi* | [**getSfvbCommsProviders**](docs/Api/SfvbApi.md#getsfvbcommsproviders) | **GET** /sfvb/storefronts/{storefront_oid}/comms/providers | List the email providers the account can import lists from
*SfvbApi* | [**getSfvbCommsSegment**](docs/Api/SfvbApi.md#getsfvbcommssegment) | **GET** /sfvb/storefronts/{storefront_oid}/segments/{segment_uuid} | Read one segment, with its rule
*SfvbApi* | [**getSfvbCommsSegmentMembers**](docs/Api/SfvbApi.md#getsfvbcommssegmentmembers) | **GET** /sfvb/storefronts/{storefront_oid}/segments/{segment_uuid}/members | Read one page of a segment&#39;s members
*SfvbApi* | [**getSfvbCommsSendingDomain**](docs/Api/SfvbApi.md#getsfvbcommssendingdomain) | **GET** /sfvb/comms/sending_domains/{domain} | Read a sending domain
*SfvbApi* | [**getSfvbCommsSendingDomains**](docs/Api/SfvbApi.md#getsfvbcommssendingdomains) | **GET** /sfvb/comms/sending_domains | List the sending domains
*SfvbApi* | [**getSfvbCommsSequenceStats**](docs/Api/SfvbApi.md#getsfvbcommssequencestats) | **GET** /sfvb/storefronts/{storefront_oid}/comms/sequences/{commseq_uuid}/stats | Read a flow&#39;s or campaign&#39;s counts, overall and step by step
*SfvbApi* | [**getSfvbCommsSettings**](docs/Api/SfvbApi.md#getsfvbcommssettings) | **GET** /sfvb/storefronts/{storefront_oid}/comms/settings | Read a storefront&#39;s communications settings
*SfvbApi* | [**getSfvbCommsTemplate**](docs/Api/SfvbApi.md#getsfvbcommstemplate) | **GET** /sfvb/storefronts/{storefront_oid}/comms/templates/{email_template_oid} | Read one saved email template&#39;s body
*SfvbApi* | [**getSfvbCommsTemplates**](docs/Api/SfvbApi.md#getsfvbcommstemplates) | **GET** /sfvb/storefronts/{storefront_oid}/comms/templates | List the email templates a new email can start from
*SfvbApi* | [**getSfvbCommsTwilioAccount**](docs/Api/SfvbApi.md#getsfvbcommstwilioaccount) | **GET** /sfvb/comms/twilio_account | Read the Twilio account
*SfvbApi* | [**getSfvbCommsUnreferenced**](docs/Api/SfvbApi.md#getsfvbcommsunreferenced) | **GET** /sfvb/storefronts/{storefront_oid}/comms/unreferenced | List the emails and postcards on a storefront that no step names
*SfvbApi* | [**getSfvbContainer**](docs/Api/SfvbApi.md#getsfvbcontainer) | **GET** /sfvb/storefronts/{storefront_oid}/containers/{owner_type}/{owner_object_id} | Read a container stored outside the file system
*SfvbApi* | [**getSfvbContainerVersion**](docs/Api/SfvbApi.md#getsfvbcontainerversion) | **GET** /sfvb/storefronts/{storefront_oid}/container_versions/{container_history_oid} | Read the CJSON stored in one container history entry
*SfvbApi* | [**getSfvbCoupon**](docs/Api/SfvbApi.md#getsfvbcoupon) | **GET** /sfvb/coupons/{coupon_oid} | Read a coupon
*SfvbApi* | [**getSfvbCouponByCode**](docs/Api/SfvbApi.md#getsfvbcouponbycode) | **GET** /sfvb/coupons/by_code/{merchant_code} | Read a coupon by its code
*SfvbApi* | [**getSfvbCouponHistory**](docs/Api/SfvbApi.md#getsfvbcouponhistory) | **GET** /sfvb/coupons/{coupon_oid}/history | Read a coupon&#39;s changes
*SfvbApi* | [**getSfvbCoupons**](docs/Api/SfvbApi.md#getsfvbcoupons) | **GET** /sfvb/coupons | List coupons
*SfvbApi* | [**getSfvbDocsGap**](docs/Api/SfvbApi.md#getsfvbdocsgap) | **GET** /sfvb/docs/gaps/{report_id} | Get a documentation-gap report&#39;s status
*SfvbApi* | [**getSfvbElement**](docs/Api/SfvbApi.md#getsfvbelement) | **GET** /sfvb/elements/{element_type} | Configuration schema and field card for one element type
*SfvbApi* | [**getSfvbEmail**](docs/Api/SfvbApi.md#getsfvbemail) | **GET** /sfvb/storefronts/{storefront_oid}/emails/{email_uuid} | Get a flow or campaign email&#39;s subject and preview text
*SfvbApi* | [**getSfvbEvents**](docs/Api/SfvbApi.md#getsfvbevents) | **GET** /sfvb/events | Replay events
*SfvbApi* | [**getSfvbEventsAuthorization**](docs/Api/SfvbApi.md#getsfvbeventsauthorization) | **PUT** /sfvb/events/auth | Open the event stream
*SfvbApi* | [**getSfvbExperiment**](docs/Api/SfvbApi.md#getsfvbexperiment) | **GET** /sfvb/storefronts/{storefront_oid}/experiments/{experiment_oid} | Read one experiment and its statistics
*SfvbApi* | [**getSfvbExperimentObjectives**](docs/Api/SfvbApi.md#getsfvbexperimentobjectives) | **GET** /sfvb/storefronts/{storefront_oid}/experiments/objectives | List the objectives an experiment can optimize
*SfvbApi* | [**getSfvbFileContent**](docs/Api/SfvbApi.md#getsfvbfilecontent) | **GET** /sfvb/storefronts/{storefront_oid}/files/content | Read a storefront file
*SfvbApi* | [**getSfvbFileContents**](docs/Api/SfvbApi.md#getsfvbfilecontents) | **POST** /sfvb/storefronts/{storefront_oid}/files/content | Read several storefront files
*SfvbApi* | [**getSfvbFileUploadUrl**](docs/Api/SfvbApi.md#getsfvbfileuploadurl) | **GET** /sfvb/storefronts/{storefront_oid}/files/upload_url/{extension} | Get a URL to upload a binary asset to
*SfvbApi* | [**getSfvbFlow**](docs/Api/SfvbApi.md#getsfvbflow) | **GET** /sfvb/storefronts/{storefront_oid}/flows/{flow_uuid} | Get a flow
*SfvbApi* | [**getSfvbI18nGlossary**](docs/Api/SfvbApi.md#getsfvbi18nglossary) | **GET** /sfvb/storefronts/{storefront_oid}/i18n/glossary | Read the storefront&#39;s translation glossary
*SfvbApi* | [**getSfvbI18nLanguages**](docs/Api/SfvbApi.md#getsfvbi18nlanguages) | **GET** /sfvb/storefronts/{storefront_oid}/i18n/languages | List a storefront&#39;s languages
*SfvbApi* | [**getSfvbI18nMachineTranslations**](docs/Api/SfvbApi.md#getsfvbi18nmachinetranslations) | **GET** /sfvb/storefronts/{storefront_oid}/i18n/machine_translations | Read where a widget setting&#39;s translations come from
*SfvbApi* | [**getSfvbI18nMessage**](docs/Api/SfvbApi.md#getsfvbi18nmessage) | **GET** /sfvb/storefronts/{storefront_oid}/i18n/messages/{key} | Read one built-in message
*SfvbApi* | [**getSfvbI18nMessageMachineTranslations**](docs/Api/SfvbApi.md#getsfvbi18nmessagemachinetranslations) | **GET** /sfvb/storefronts/{storefront_oid}/i18n/messages/{key}/machine_translations | Read where a message&#39;s translations come from
*SfvbApi* | [**getSfvbItem**](docs/Api/SfvbApi.md#getsfvbitem) | **GET** /sfvb/storefronts/{storefront_oid}/items | Read an item&#39;s storefront facing content
*SfvbApi* | [**getSfvbItemPages**](docs/Api/SfvbApi.md#getsfvbitempages) | **GET** /sfvb/storefronts/{storefront_oid}/items/pages | Read the pages an item is on and its default page
*SfvbApi* | [**getSfvbItemPreorder**](docs/Api/SfvbApi.md#getsfvbitempreorder) | **GET** /sfvb/storefronts/{storefront_oid}/items/preorder | Read an item&#39;s pre-order flag and ETA
*SfvbApi* | [**getSfvbItemPreorderChildren**](docs/Api/SfvbApi.md#getsfvbitempreorderchildren) | **GET** /sfvb/storefronts/{storefront_oid}/items/preorder/children | Read the pre-order flag and ETA of a parent item&#39;s variations
*SfvbApi* | [**getSfvbItemPricing**](docs/Api/SfvbApi.md#getsfvbitempricing) | **GET** /sfvb/storefronts/{storefront_oid}/items/pricing | Read what an item charges
*SfvbApi* | [**getSfvbItemRelated**](docs/Api/SfvbApi.md#getsfvbitemrelated) | **GET** /sfvb/storefronts/{storefront_oid}/items/related | Read an item&#39;s related items
*SfvbApi* | [**getSfvbItemTranslations**](docs/Api/SfvbApi.md#getsfvbitemtranslations) | **GET** /sfvb/storefronts/{storefront_oid}/items/translations | Read an item&#39;s title, extended description and text attribute translations
*SfvbApi* | [**getSfvbItemVariations**](docs/Api/SfvbApi.md#getsfvbitemvariations) | **GET** /sfvb/storefronts/{storefront_oid}/items/variations | Read an item&#39;s variations
*SfvbApi* | [**getSfvbLibraryEntry**](docs/Api/SfvbApi.md#getsfvblibraryentry) | **GET** /sfvb/storefronts/{storefront_oid}/library/{library_oid} | Read one library entry including its CJSON
*SfvbApi* | [**getSfvbLibraryHistory**](docs/Api/SfvbApi.md#getsfvblibraryhistory) | **GET** /sfvb/storefronts/{storefront_oid}/library/{library_oid}/history | List a library entry&#39;s published revisions
*SfvbApi* | [**getSfvbLibraryShareTargets**](docs/Api/SfvbApi.md#getsfvblibrarysharetargets) | **GET** /sfvb/storefronts/{storefront_oid}/library/share_targets | List the accounts a library entry can be shared with
*SfvbApi* | [**getSfvbLibraryTaxonomy**](docs/Api/SfvbApi.md#getsfvblibrarytaxonomy) | **GET** /sfvb/storefronts/{storefront_oid}/library/taxonomy | List the allowed library tags
*SfvbApi* | [**getSfvbMenu**](docs/Api/SfvbApi.md#getsfvbmenu) | **GET** /sfvb/storefronts/{storefront_oid}/menus/{code} | Read one store menu and its entries
*SfvbApi* | [**getSfvbMenus**](docs/Api/SfvbApi.md#getsfvbmenus) | **GET** /sfvb/storefronts/{storefront_oid}/menus | List a storefront&#39;s store menus
*SfvbApi* | [**getSfvbNotFound**](docs/Api/SfvbApi.md#getsfvbnotfound) | **GET** /sfvb/storefronts/{storefront_oid}/not_found | List the paths that answered 404
*SfvbApi* | [**getSfvbNotFoundEntry**](docs/Api/SfvbApi.md#getsfvbnotfoundentry) | **GET** /sfvb/storefronts/{storefront_oid}/not_found/{not_found_id} | Read one 404 path with its recent hits
*SfvbApi* | [**getSfvbNotFoundPage**](docs/Api/SfvbApi.md#getsfvbnotfoundpage) | **GET** /sfvb/storefronts/{storefront_oid}/not_found_page | What renders the storefront&#39;s 404 page
*SfvbApi* | [**getSfvbNotFoundSummary**](docs/Api/SfvbApi.md#getsfvbnotfoundsummary) | **GET** /sfvb/storefronts/{storefront_oid}/not_found/summary | The 404 log&#39;s trend
*SfvbApi* | [**getSfvbOrderPageViewHistory**](docs/Api/SfvbApi.md#getsfvborderpageviewhistory) | **GET** /sfvb/storefronts/{storefront_oid}/orders/{order_id}/page_view_history | Read an order&#39;s page view history and the analytics provider events of its session
*SfvbApi* | [**getSfvbPage**](docs/Api/SfvbApi.md#getsfvbpage) | **GET** /sfvb/storefronts/{storefront_oid}/pages | Read a page&#39;s attributes and images
*SfvbApi* | [**getSfvbPageBlogPosts**](docs/Api/SfvbApi.md#getsfvbpageblogposts) | **GET** /sfvb/storefronts/{storefront_oid}/pages/blog_posts | Read the blog posts assigned to a page
*SfvbApi* | [**getSfvbPageItems**](docs/Api/SfvbApi.md#getsfvbpageitems) | **GET** /sfvb/storefronts/{storefront_oid}/pages/items | Read the items assigned to a page
*SfvbApi* | [**getSfvbPageSelectors**](docs/Api/SfvbApi.md#getsfvbpageselectors) | **GET** /sfvb/storefronts/{storefront_oid}/pages/selectors | Read a page&#39;s selectors
*SfvbApi* | [**getSfvbPageTranslations**](docs/Api/SfvbApi.md#getsfvbpagetranslations) | **GET** /sfvb/storefronts/{storefront_oid}/pages/translations | Read a page&#39;s title, description and text attribute translations
*SfvbApi* | [**getSfvbPostcardTracking**](docs/Api/SfvbApi.md#getsfvbpostcardtracking) | **GET** /sfvb/storefronts/{storefront_oid}/postcards/{postcard_uuid}/tracking | Read one page of the cards mailed for a postcard
*SfvbApi* | [**getSfvbPreviewUrl**](docs/Api/SfvbApi.md#getsfvbpreviewurl) | **GET** /sfvb/storefronts/{storefront_oid}/preview_sessions/{preview_session_id}/url | URL that renders a preview session
*SfvbApi* | [**getSfvbRecording**](docs/Api/SfvbApi.md#getsfvbrecording) | **GET** /sfvb/storefronts/{storefront_oid}/recordings/{screen_recording_uuid} | Get a screen recording
*SfvbApi* | [**getSfvbRecordingPageViewEvents**](docs/Api/SfvbApi.md#getsfvbrecordingpageviewevents) | **GET** /sfvb/storefronts/{storefront_oid}/recordings/{screen_recording_uuid}/page_views/{screen_recording_page_view_uuid}/events | Get one recorded page view&#39;s replay events
*SfvbApi* | [**getSfvbRecordingSettings**](docs/Api/SfvbApi.md#getsfvbrecordingsettings) | **GET** /sfvb/storefronts/{storefront_oid}/recording_settings | Get the storefront&#39;s screen recording settings
*SfvbApi* | [**getSfvbRedirect**](docs/Api/SfvbApi.md#getsfvbredirect) | **GET** /sfvb/storefronts/{storefront_oid}/redirects/{redirect_id} | Read one redirect rule
*SfvbApi* | [**getSfvbRedirects**](docs/Api/SfvbApi.md#getsfvbredirects) | **GET** /sfvb/storefronts/{storefront_oid}/redirects | List the storefront&#39;s redirect rules
*SfvbApi* | [**getSfvbSearchFacets**](docs/Api/SfvbApi.md#getsfvbsearchfacets) | **GET** /sfvb/storefronts/{storefront_oid}/search/facets | Read the storefront&#39;s faceted search configuration
*SfvbApi* | [**getSfvbSecretKinds**](docs/Api/SfvbApi.md#getsfvbsecretkinds) | **GET** /sfvb/secrets/kinds | List the secrets this server collects
*SfvbApi* | [**getSfvbSecretRequest**](docs/Api/SfvbApi.md#getsfvbsecretrequest) | **GET** /sfvb/secrets/{request_id} | Read one secret request
*SfvbApi* | [**getSfvbSecretRequests**](docs/Api/SfvbApi.md#getsfvbsecretrequests) | **GET** /sfvb/secrets | List this sign-in&#39;s secret requests
*SfvbApi* | [**getSfvbSequence**](docs/Api/SfvbApi.md#getsfvbsequence) | **GET** /sfvb/storefronts/{storefront_oid}/sequences/{sequence_uuid} | Get a campaign&#39;s or flow&#39;s steps as a tree
*SfvbApi* | [**getSfvbSequenceStepDispatchLogs**](docs/Api/SfvbApi.md#getsfvbsequencestepdispatchlogs) | **GET** /sfvb/storefronts/{storefront_oid}/sequences/{sequence_uuid}/steps/{step_uuid}/dispatch_logs | Read a flow or campaign step&#39;s dispatch log and counts
*SfvbApi* | [**getSfvbServerLog**](docs/Api/SfvbApi.md#getsfvbserverlog) | **GET** /sfvb/storefronts/{storefront_oid}/logs/{log_id} | Get one storefront render log
*SfvbApi* | [**getSfvbSession**](docs/Api/SfvbApi.md#getsfvbsession) | **GET** /sfvb/session | Who this token is
*SfvbApi* | [**getSfvbSiteAttributes**](docs/Api/SfvbApi.md#getsfvbsiteattributes) | **GET** /sfvb/storefronts/{storefront_oid}/attributes | Read a storefront&#39;s site attributes
*SfvbApi* | [**getSfvbSiteSeo**](docs/Api/SfvbApi.md#getsfvbsiteseo) | **GET** /sfvb/storefronts/{storefront_oid}/seo | Read a storefront&#39;s search engine settings
*SfvbApi* | [**getSfvbSitemaps**](docs/Api/SfvbApi.md#getsfvbsitemaps) | **GET** /sfvb/storefronts/{storefront_oid}/sitemaps | Read a storefront&#39;s sitemaps and robots.txt
*SfvbApi* | [**getSfvbSmartAttribution**](docs/Api/SfvbApi.md#getsfvbsmartattribution) | **GET** /sfvb/storefronts/{storefront_oid}/smart_attribution | Read a storefront&#39;s Smart Attribution configuration
*SfvbApi* | [**getSfvbTestOrders**](docs/Api/SfvbApi.md#getsfvbtestorders) | **GET** /sfvb/storefronts/{storefront_oid}/test_orders | List recent test orders
*SfvbApi* | [**getSfvbTheme**](docs/Api/SfvbApi.md#getsfvbtheme) | **GET** /sfvb/storefronts/{storefront_oid}/themes/{theme_oid} | Get a theme
*SfvbApi* | [**getSfvbThemeAttributes**](docs/Api/SfvbApi.md#getsfvbthemeattributes) | **GET** /sfvb/storefronts/{storefront_oid}/themes/{theme_oid}/attributes | Read a theme&#39;s colors, fonts and settings
*SfvbApi* | [**getSfvbThemeJob**](docs/Api/SfvbApi.md#getsfvbthemejob) | **GET** /sfvb/storefronts/{storefront_oid}/theme_jobs/{job_id} | Status of an asynchronous theme job
*SfvbApi* | [**getSfvbThemeUpgradeCheck**](docs/Api/SfvbApi.md#getsfvbthemeupgradecheck) | **GET** /sfvb/storefronts/{storefront_oid}/themes/{theme_oid}/upgrade_check | Check what upgrading a theme would do
*SfvbApi* | [**getSfvbTrackingCheckPlan**](docs/Api/SfvbApi.md#getsfvbtrackingcheckplan) | **GET** /sfvb/storefronts/{storefront_oid}/tracking/check_plan | Plan a browser check of a storefront&#39;s tracking
*SfvbApi* | [**getSfvbTrackingHtml**](docs/Api/SfvbApi.md#getsfvbtrackinghtml) | **GET** /sfvb/storefronts/{storefront_oid}/tracking/html/{slot} | Read one custom tracking HTML slot
*SfvbApi* | [**getSfvbTrackingHtmlSlots**](docs/Api/SfvbApi.md#getsfvbtrackinghtmlslots) | **GET** /sfvb/storefronts/{storefront_oid}/tracking/html | List a storefront&#39;s custom tracking HTML slots
*SfvbApi* | [**getSfvbTrackingProvider**](docs/Api/SfvbApi.md#getsfvbtrackingprovider) | **GET** /sfvb/storefronts/{storefront_oid}/tracking/providers/{provider} | Read one tracking provider
*SfvbApi* | [**getSfvbTrackingProviders**](docs/Api/SfvbApi.md#getsfvbtrackingproviders) | **GET** /sfvb/storefronts/{storefront_oid}/tracking/providers | List a storefront&#39;s tracking providers
*SfvbApi* | [**getSfvbTrackingSettings**](docs/Api/SfvbApi.md#getsfvbtrackingsettings) | **GET** /sfvb/storefronts/{storefront_oid}/tracking | Read a storefront&#39;s privacy rules and advanced conversion settings
*SfvbApi* | [**getSfvbTransactionalEmail**](docs/Api/SfvbApi.md#getsfvbtransactionalemail) | **GET** /sfvb/storefronts/{storefront_oid}/transactional_emails/{file_name} | Read a transactional email&#39;s subject, delivery options, sender and text message
*SfvbApi* | [**getSfvbTransactionalEmails**](docs/Api/SfvbApi.md#getsfvbtransactionalemails) | **GET** /sfvb/storefronts/{storefront_oid}/transactional_emails | List the transactional emails a storefront sends
*SfvbApi* | [**getSfvbUpsellOffer**](docs/Api/SfvbApi.md#getsfvbupselloffer) | **GET** /sfvb/storefronts/{storefront_oid}/upsell_offers/{upsell_offer_oid} | Get an upsell offer
*SfvbApi* | [**getSfvbUpsellPath**](docs/Api/SfvbApi.md#getsfvbupsellpath) | **GET** /sfvb/storefronts/{storefront_oid}/upsell_paths/{upsell_path_oid} | Get an upsell path
*SfvbApi* | [**getSfvbUtmShortcode**](docs/Api/SfvbApi.md#getsfvbutmshortcode) | **GET** /sfvb/storefronts/{storefront_oid}/utm_shortcodes/{shortcode_oid} | Read one UTM shortcode
*SfvbApi* | [**getSfvbUtmShortcodes**](docs/Api/SfvbApi.md#getsfvbutmshortcodes) | **GET** /sfvb/storefronts/{storefront_oid}/utm_shortcodes | List a storefront&#39;s UTM shortcodes
*SfvbApi* | [**getSfvbVersion**](docs/Api/SfvbApi.md#getsfvbversion) | **GET** /sfvb/version | Compiler version for this merchant
*SfvbApi* | [**ignoreSfvbNotFoundEntry**](docs/Api/SfvbApi.md#ignoresfvbnotfoundentry) | **POST** /sfvb/storefronts/{storefront_oid}/not_found/{not_found_id}/ignore | Ignore a 404 path
*SfvbApi* | [**importSfvbCommsProviderLists**](docs/Api/SfvbApi.md#importsfvbcommsproviderlists) | **POST** /sfvb/storefronts/{storefront_oid}/comms/providers/import | Import lists from another email provider
*SfvbApi* | [**importSfvbRedirects**](docs/Api/SfvbApi.md#importsfvbredirects) | **POST** /sfvb/storefronts/{storefront_oid}/redirects/import | Apply a reviewed redirect import
*SfvbApi* | [**insertSfvbAffiliateNetwork**](docs/Api/SfvbApi.md#insertsfvbaffiliatenetwork) | **POST** /sfvb/storefronts/{storefront_oid}/tracking/affiliate_networks | Add an affiliate network
*SfvbApi* | [**insertSfvbApproval**](docs/Api/SfvbApi.md#insertsfvbapproval) | **POST** /sfvb/approvals | Request a human approval
*SfvbApi* | [**insertSfvbBlogPost**](docs/Api/SfvbApi.md#insertsfvbblogpost) | **POST** /sfvb/storefronts/{storefront_oid}/blog_posts | Create a blog post
*SfvbApi* | [**insertSfvbCodeLibraryEmail**](docs/Api/SfvbApi.md#insertsfvbcodelibraryemail) | **POST** /sfvb/storefronts/{storefront_oid}/code_library/emails | Save a reusable email to this account&#39;s code library
*SfvbApi* | [**insertSfvbCommsCampaignFolder**](docs/Api/SfvbApi.md#insertsfvbcommscampaignfolder) | **POST** /sfvb/storefronts/{storefront_oid}/campaign_folders | Create a campaign folder
*SfvbApi* | [**insertSfvbCommsFlowFolder**](docs/Api/SfvbApi.md#insertsfvbcommsflowfolder) | **POST** /sfvb/storefronts/{storefront_oid}/flow_folders | Create a flow folder
*SfvbApi* | [**insertSfvbCommsFolder**](docs/Api/SfvbApi.md#insertsfvbcommsfolder) | **POST** /sfvb/storefronts/{storefront_oid}/list_segment_folders | Create a list and segment folder
*SfvbApi* | [**insertSfvbCommsList**](docs/Api/SfvbApi.md#insertsfvbcommslist) | **POST** /sfvb/storefronts/{storefront_oid}/lists | Create an email list
*SfvbApi* | [**insertSfvbCommsSegment**](docs/Api/SfvbApi.md#insertsfvbcommssegment) | **POST** /sfvb/storefronts/{storefront_oid}/segments | Create a segment
*SfvbApi* | [**insertSfvbCommsSendingDomain**](docs/Api/SfvbApi.md#insertsfvbcommssendingdomain) | **POST** /sfvb/comms/sending_domains | Add a sending domain
*SfvbApi* | [**insertSfvbCommsTwilioAccount**](docs/Api/SfvbApi.md#insertsfvbcommstwilioaccount) | **POST** /sfvb/comms/twilio_account | Connect the Twilio account
*SfvbApi* | [**insertSfvbCoupon**](docs/Api/SfvbApi.md#insertsfvbcoupon) | **POST** /sfvb/coupons | Create a coupon
*SfvbApi* | [**insertSfvbDocsGap**](docs/Api/SfvbApi.md#insertsfvbdocsgap) | **POST** /sfvb/docs/gaps | Send UltraCart a documentation-gap report
*SfvbApi* | [**insertSfvbItemChild**](docs/Api/SfvbApi.md#insertsfvbitemchild) | **POST** /sfvb/storefronts/{storefront_oid}/items/children | Create a child item for a parent&#39;s variations
*SfvbApi* | [**insertSfvbLocation**](docs/Api/SfvbApi.md#insertsfvblocation) | **POST** /sfvb/location | Add the caller&#39;s address to this StoreFront CLI sign-in
*SfvbApi* | [**insertSfvbLocationApproval**](docs/Api/SfvbApi.md#insertsfvblocationapproval) | **POST** /sfvb/location/approval | Ask to use this StoreFront CLI sign-in from the caller&#39;s address
*SfvbApi* | [**insertSfvbPage**](docs/Api/SfvbApi.md#insertsfvbpage) | **POST** /sfvb/storefronts/{storefront_oid}/pages | Create a page
*SfvbApi* | [**insertSfvbRedirect**](docs/Api/SfvbApi.md#insertsfvbredirect) | **POST** /sfvb/storefronts/{storefront_oid}/redirects | Create a 301 redirect rule
*SfvbApi* | [**insertSfvbSecretRequest**](docs/Api/SfvbApi.md#insertsfvbsecretrequest) | **POST** /sfvb/secrets | Ask a person to enter secret values
*SfvbApi* | [**insertSfvbSequenceStep**](docs/Api/SfvbApi.md#insertsfvbsequencestep) | **POST** /sfvb/storefronts/{storefront_oid}/sequences/{sequence_uuid}/steps | Add an email step, with its new email, a wait step, a postcard step, with its new postcard, or a split or condition step
*SfvbApi* | [**insertSfvbUpsellOffer**](docs/Api/SfvbApi.md#insertsfvbupselloffer) | **POST** /sfvb/storefronts/{storefront_oid}/upsell_offers | Create an upsell offer
*SfvbApi* | [**insertSfvbUpsellPath**](docs/Api/SfvbApi.md#insertsfvbupsellpath) | **POST** /sfvb/storefronts/{storefront_oid}/upsell_paths | Create an upsell path
*SfvbApi* | [**insertSfvbUtmShortcode**](docs/Api/SfvbApi.md#insertsfvbutmshortcode) | **POST** /sfvb/storefronts/{storefront_oid}/utm_shortcodes | Create a UTM shortcode
*SfvbApi* | [**installSfvbLibraryEntry**](docs/Api/SfvbApi.md#installsfvblibraryentry) | **POST** /sfvb/storefronts/{storefront_oid}/library/{library_oid}/install | Install a library entry into a storefront
*SfvbApi* | [**listSfvbBlogPosts**](docs/Api/SfvbApi.md#listsfvbblogposts) | **GET** /sfvb/storefronts/{storefront_oid}/blog_posts | List the storefront&#39;s blog posts
*SfvbApi* | [**listSfvbCampaigns**](docs/Api/SfvbApi.md#listsfvbcampaigns) | **GET** /sfvb/storefronts/{storefront_oid}/campaigns | List the storefront&#39;s campaigns
*SfvbApi* | [**listSfvbCodeLibraryEmails**](docs/Api/SfvbApi.md#listsfvbcodelibraryemails) | **GET** /sfvb/storefronts/{storefront_oid}/code_library/emails | Email items from the code library that can start a new email step
*SfvbApi* | [**listSfvbCommsLists**](docs/Api/SfvbApi.md#listsfvbcommslists) | **GET** /sfvb/storefronts/{storefront_oid}/lists | List the storefront&#39;s email lists
*SfvbApi* | [**listSfvbCommsSegments**](docs/Api/SfvbApi.md#listsfvbcommssegments) | **GET** /sfvb/storefronts/{storefront_oid}/segments | List the storefront&#39;s segments
*SfvbApi* | [**listSfvbContainerVersions**](docs/Api/SfvbApi.md#listsfvbcontainerversions) | **GET** /sfvb/storefronts/{storefront_oid}/container_versions | Version history for a container stored outside the file system
*SfvbApi* | [**listSfvbElements**](docs/Api/SfvbApi.md#listsfvbelements) | **GET** /sfvb/elements | List every SFVB element type
*SfvbApi* | [**listSfvbExperiments**](docs/Api/SfvbApi.md#listsfvbexperiments) | **GET** /sfvb/storefronts/{storefront_oid}/experiments | List the storefront&#39;s experiments
*SfvbApi* | [**listSfvbFileVersions**](docs/Api/SfvbApi.md#listsfvbfileversions) | **GET** /sfvb/storefronts/{storefront_oid}/files/versions | Version history for a storefront file
*SfvbApi* | [**listSfvbFiles**](docs/Api/SfvbApi.md#listsfvbfiles) | **GET** /sfvb/storefronts/{storefront_oid}/files | List a storefront directory
*SfvbApi* | [**listSfvbFlows**](docs/Api/SfvbApi.md#listsfvbflows) | **GET** /sfvb/storefronts/{storefront_oid}/flows | List the storefront&#39;s flows
*SfvbApi* | [**listSfvbI18nMessages**](docs/Api/SfvbApi.md#listsfvbi18nmessages) | **GET** /sfvb/storefronts/{storefront_oid}/i18n/messages | List built-in messages
*SfvbApi* | [**listSfvbItemContainers**](docs/Api/SfvbApi.md#listsfvbitemcontainers) | **GET** /sfvb/storefronts/{storefront_oid}/item_containers | List the item containers on the account
*SfvbApi* | [**listSfvbLibraryInstalls**](docs/Api/SfvbApi.md#listsfvblibraryinstalls) | **GET** /sfvb/storefronts/{storefront_oid}/library/installs | List the library entries installed on a storefront
*SfvbApi* | [**listSfvbPages**](docs/Api/SfvbApi.md#listsfvbpages) | **GET** /sfvb/storefronts/{storefront_oid}/pages/list | List the storefront&#39;s pages
*SfvbApi* | [**listSfvbServerLogs**](docs/Api/SfvbApi.md#listsfvbserverlogs) | **GET** /sfvb/storefronts/{storefront_oid}/logs | List recent storefront render logs
*SfvbApi* | [**listSfvbStorefronts**](docs/Api/SfvbApi.md#listsfvbstorefronts) | **GET** /sfvb/storefronts | List storefronts
*SfvbApi* | [**listSfvbTemplates**](docs/Api/SfvbApi.md#listsfvbtemplates) | **GET** /sfvb/storefronts/{storefront_oid}/templates | List the active theme&#39;s templates
*SfvbApi* | [**listSfvbThemes**](docs/Api/SfvbApi.md#listsfvbthemes) | **GET** /sfvb/storefronts/{storefront_oid}/themes | List themes for a storefront
*SfvbApi* | [**listSfvbUpsellOffers**](docs/Api/SfvbApi.md#listsfvbupselloffers) | **GET** /sfvb/storefronts/{storefront_oid}/upsell_offers | List upsell offers
*SfvbApi* | [**listSfvbUpsellPaths**](docs/Api/SfvbApi.md#listsfvbupsellpaths) | **GET** /sfvb/storefronts/{storefront_oid}/upsell_paths | List upsell paths
*SfvbApi* | [**moveSfvbPage**](docs/Api/SfvbApi.md#movesfvbpage) | **POST** /sfvb/storefronts/{storefront_oid}/pages/move | Move or rename a page
*SfvbApi* | [**moveSfvbSequenceStep**](docs/Api/SfvbApi.md#movesfvbsequencestep) | **POST** /sfvb/storefronts/{storefront_oid}/sequences/{sequence_uuid}/steps/{step_uuid}/move | Move one step
*SfvbApi* | [**moveSfvbUpsellPath**](docs/Api/SfvbApi.md#movesfvbupsellpath) | **POST** /sfvb/storefronts/{storefront_oid}/upsell_paths/{upsell_path_oid}/move | Move an upsell path
*SfvbApi* | [**proofSfvbSequencePostcard**](docs/Api/SfvbApi.md#proofsfvbsequencepostcard) | **POST** /sfvb/storefronts/{storefront_oid}/sequences/{sequence_uuid}/steps/{step_uuid}/postcard_proof | Proof a postcard step without mailing it
*SfvbApi* | [**publishSfvbLibraryEntry**](docs/Api/SfvbApi.md#publishsfvblibraryentry) | **POST** /sfvb/storefronts/{storefront_oid}/library/{library_oid}/publish | Publish a library entry&#39;s draft
*SfvbApi* | [**putSfvbBlogPostTranslation**](docs/Api/SfvbApi.md#putsfvbblogposttranslation) | **PUT** /sfvb/storefronts/{storefront_oid}/blog_posts/{blog_post_oid}/translations | Set or remove one hand translation of a blog post&#39;s title, body or excerpt
*SfvbApi* | [**putSfvbContainer**](docs/Api/SfvbApi.md#putsfvbcontainer) | **PUT** /sfvb/storefronts/{storefront_oid}/containers/{owner_type}/{owner_object_id} | Write a container stored outside the file system
*SfvbApi* | [**putSfvbExperimentVariation**](docs/Api/SfvbApi.md#putsfvbexperimentvariation) | **PUT** /sfvb/storefronts/{storefront_oid}/experiments/{experiment_oid}/variations/{variation_number} | Pause or resume a variation
*SfvbApi* | [**putSfvbFileContent**](docs/Api/SfvbApi.md#putsfvbfilecontent) | **PUT** /sfvb/storefronts/{storefront_oid}/files/content | Write a storefront file
*SfvbApi* | [**putSfvbI18nGlossary**](docs/Api/SfvbApi.md#putsfvbi18nglossary) | **PUT** /sfvb/storefronts/{storefront_oid}/i18n/glossary | Replace the storefront&#39;s translation glossary
*SfvbApi* | [**putSfvbI18nMessage**](docs/Api/SfvbApi.md#putsfvbi18nmessage) | **PUT** /sfvb/storefronts/{storefront_oid}/i18n/messages/{key} | Change one built-in message
*SfvbApi* | [**putSfvbItemAttributes**](docs/Api/SfvbApi.md#putsfvbitemattributes) | **PUT** /sfvb/storefronts/{storefront_oid}/items/attributes | Change some of an item&#39;s attributes
*SfvbApi* | [**putSfvbItemContent**](docs/Api/SfvbApi.md#putsfvbitemcontent) | **PUT** /sfvb/storefronts/{storefront_oid}/items/content | Change an item&#39;s title or long description
*SfvbApi* | [**putSfvbItemMultimedia**](docs/Api/SfvbApi.md#putsfvbitemmultimedia) | **PUT** /sfvb/storefronts/{storefront_oid}/items/multimedia | Attach an image to an item
*SfvbApi* | [**putSfvbItemMultimediaDescription**](docs/Api/SfvbApi.md#putsfvbitemmultimediadescription) | **PUT** /sfvb/storefronts/{storefront_oid}/items/multimedia/description | Change an item image&#39;s description
*SfvbApi* | [**putSfvbItemPreorder**](docs/Api/SfvbApi.md#putsfvbitempreorder) | **PUT** /sfvb/storefronts/{storefront_oid}/items/preorder | Change an item&#39;s pre-order flag or ETA
*SfvbApi* | [**putSfvbItemPreorderChildren**](docs/Api/SfvbApi.md#putsfvbitempreorderchildren) | **PUT** /sfvb/storefronts/{storefront_oid}/items/preorder/children | Change the pre-order flag or ETA of several variations of one parent
*SfvbApi* | [**putSfvbItemPricing**](docs/Api/SfvbApi.md#putsfvbitempricing) | **PUT** /sfvb/storefronts/{storefront_oid}/items/pricing | Change what an item charges
*SfvbApi* | [**putSfvbItemRelated**](docs/Api/SfvbApi.md#putsfvbitemrelated) | **PUT** /sfvb/storefronts/{storefront_oid}/items/related | Replace an item&#39;s related items
*SfvbApi* | [**putSfvbItemSeo**](docs/Api/SfvbApi.md#putsfvbitemseo) | **PUT** /sfvb/storefronts/{storefront_oid}/items/seo | Change an item&#39;s search metadata
*SfvbApi* | [**putSfvbItemTranslation**](docs/Api/SfvbApi.md#putsfvbitemtranslation) | **PUT** /sfvb/storefronts/{storefront_oid}/items/translations | Set or remove one hand translation of an item&#39;s title, extended description or text attribute
*SfvbApi* | [**putSfvbItemVariations**](docs/Api/SfvbApi.md#putsfvbitemvariations) | **PUT** /sfvb/storefronts/{storefront_oid}/items/variations | Change an item&#39;s variations
*SfvbApi* | [**putSfvbMenu**](docs/Api/SfvbApi.md#putsfvbmenu) | **PUT** /sfvb/storefronts/{storefront_oid}/menus/{code} | Replace a store menu&#39;s entries
*SfvbApi* | [**putSfvbPageAttributes**](docs/Api/SfvbApi.md#putsfvbpageattributes) | **PUT** /sfvb/storefronts/{storefront_oid}/pages/attributes | Change a page&#39;s attributes
*SfvbApi* | [**putSfvbPageMultimedia**](docs/Api/SfvbApi.md#putsfvbpagemultimedia) | **PUT** /sfvb/storefronts/{storefront_oid}/pages/multimedia | Attach an image to a page
*SfvbApi* | [**putSfvbPageSelectors**](docs/Api/SfvbApi.md#putsfvbpageselectors) | **PUT** /sfvb/storefronts/{storefront_oid}/pages/selectors | Replace a page&#39;s selectors
*SfvbApi* | [**putSfvbPageSettings**](docs/Api/SfvbApi.md#putsfvbpagesettings) | **PUT** /sfvb/storefronts/{storefront_oid}/pages/settings | Change a page&#39;s settings
*SfvbApi* | [**putSfvbPageTranslation**](docs/Api/SfvbApi.md#putsfvbpagetranslation) | **PUT** /sfvb/storefronts/{storefront_oid}/pages/translations | Set or remove one hand translation of a page&#39;s title, description or text attribute
*SfvbApi* | [**putSfvbPreviewSession**](docs/Api/SfvbApi.md#putsfvbpreviewsession) | **PUT** /sfvb/storefronts/{storefront_oid}/preview_sessions/{preview_session_id} | Push containers into a preview session
*SfvbApi* | [**putSfvbPreviewTrackingHtml**](docs/Api/SfvbApi.md#putsfvbpreviewtrackinghtml) | **PUT** /sfvb/storefronts/{storefront_oid}/preview_sessions/{preview_session_id}/tracking_html | Stage custom tracking HTML in a preview session
*SfvbApi* | [**putSfvbRecordingSettings**](docs/Api/SfvbApi.md#putsfvbrecordingsettings) | **PUT** /sfvb/storefronts/{storefront_oid}/recording_settings | Turn the storefront&#39;s screen recording on or off
*SfvbApi* | [**putSfvbSiteAttributes**](docs/Api/SfvbApi.md#putsfvbsiteattributes) | **PUT** /sfvb/storefronts/{storefront_oid}/attributes | Change a storefront&#39;s site attributes
*SfvbApi* | [**putSfvbThemeAttributes**](docs/Api/SfvbApi.md#putsfvbthemeattributes) | **PUT** /sfvb/storefronts/{storefront_oid}/themes/{theme_oid}/attributes | Change a theme&#39;s colors, fonts and settings
*SfvbApi* | [**refreshSfvbCommsSendingDomainStatus**](docs/Api/SfvbApi.md#refreshsfvbcommssendingdomainstatus) | **POST** /sfvb/comms/sending_domains/{domain}/status | Check a sending domain&#39;s verification
*SfvbApi* | [**refreshSfvbPage**](docs/Api/SfvbApi.md#refreshsfvbpage) | **POST** /sfvb/storefronts/{storefront_oid}/pages/refresh | Drop one page&#39;s cached copy
*SfvbApi* | [**removeSfvbPageBlogPosts**](docs/Api/SfvbApi.md#removesfvbpageblogposts) | **POST** /sfvb/storefronts/{storefront_oid}/pages/blog_posts/remove | Take blog posts off a page
*SfvbApi* | [**removeSfvbPageItems**](docs/Api/SfvbApi.md#removesfvbpageitems) | **POST** /sfvb/storefronts/{storefront_oid}/pages/items/remove | Take items off a page
*SfvbApi* | [**renderSfvbEmail**](docs/Api/SfvbApi.md#rendersfvbemail) | **POST** /sfvb/storefronts/{storefront_oid}/emails/{email_uuid}/render | Render a flow or campaign email without sending it
*SfvbApi* | [**renderSfvbTrackingHtml**](docs/Api/SfvbApi.md#rendersfvbtrackinghtml) | **POST** /sfvb/storefronts/{storefront_oid}/tracking/html/{slot}/render | Render the Conversion HTML against a test order
*SfvbApi* | [**renderSfvbTransactionalEmail**](docs/Api/SfvbApi.md#rendersfvbtransactionalemail) | **POST** /sfvb/storefronts/{storefront_oid}/transactional_emails/{file_name}/render | Render a transactional email without sending it
*SfvbApi* | [**renderSfvbWidgets**](docs/Api/SfvbApi.md#rendersfvbwidgets) | **POST** /sfvb/storefronts/{storefront_oid}/themes/{theme_oid}/render | Render a CJSON node to HTML
*SfvbApi* | [**reserveSfvbWidgetIds**](docs/Api/SfvbApi.md#reservesfvbwidgetids) | **POST** /sfvb/storefronts/{storefront_oid}/widget_ids | Reserve a block of widget ids
*SfvbApi* | [**resetSfvbI18nMessage**](docs/Api/SfvbApi.md#resetsfvbi18nmessage) | **DELETE** /sfvb/storefronts/{storefront_oid}/i18n/messages/{key} | Reset one built-in message
*SfvbApi* | [**resolveSfvbRedirect**](docs/Api/SfvbApi.md#resolvesfvbredirect) | **GET** /sfvb/storefronts/{storefront_oid}/redirects/resolve | What a shopper gets for a path
*SfvbApi* | [**resolveSfvbRedirectBatch**](docs/Api/SfvbApi.md#resolvesfvbredirectbatch) | **POST** /sfvb/storefronts/{storefront_oid}/redirects/resolve_batch | What a shopper gets for each of many paths
*SfvbApi* | [**resolveSfvbTemplate**](docs/Api/SfvbApi.md#resolvesfvbtemplate) | **GET** /sfvb/storefronts/{storefront_oid}/templates/resolve | Resolve a template name to the file a page renders
*SfvbApi* | [**revertSfvbContainer**](docs/Api/SfvbApi.md#revertsfvbcontainer) | **POST** /sfvb/storefronts/{storefront_oid}/containers/{owner_type}/{owner_object_id}/revert | Revert a container stored outside the file system
*SfvbApi* | [**revertSfvbFile**](docs/Api/SfvbApi.md#revertsfvbfile) | **POST** /sfvb/storefronts/{storefront_oid}/files/revert | Revert a storefront file to an earlier version
*SfvbApi* | [**reviewSfvbEmail**](docs/Api/SfvbApi.md#reviewsfvbemail) | **POST** /sfvb/storefronts/{storefront_oid}/emails/{email_uuid}/review | Request a content review of a flow or campaign email
*SfvbApi* | [**revokeSfvbSecretRequest**](docs/Api/SfvbApi.md#revokesfvbsecretrequest) | **POST** /sfvb/secrets/{request_id}/revoke | Revoke a fulfilled request&#39;s unused handles
*SfvbApi* | [**searchSfvbFiles**](docs/Api/SfvbApi.md#searchsfvbfiles) | **POST** /sfvb/storefronts/{storefront_oid}/files/search | Search storefront files
*SfvbApi* | [**searchSfvbLibrary**](docs/Api/SfvbApi.md#searchsfvblibrary) | **GET** /sfvb/storefronts/{storefront_oid}/library | Search the element library
*SfvbApi* | [**setSfvbLibraryScreenshot**](docs/Api/SfvbApi.md#setsfvblibraryscreenshot) | **PUT** /sfvb/storefronts/{storefront_oid}/library/{library_oid}/screenshot | Set a library entry&#39;s screenshot
*SfvbApi* | [**shareSfvbLibraryEntry**](docs/Api/SfvbApi.md#sharesfvblibraryentry) | **POST** /sfvb/storefronts/{storefront_oid}/library/{library_oid}/shares | Share a published library entry with a linked account
*SfvbApi* | [**startSfvbExperiment**](docs/Api/SfvbApi.md#startsfvbexperiment) | **POST** /sfvb/storefronts/{storefront_oid}/experiments | Start an experiment
*SfvbApi* | [**testSfvbCommsEmail**](docs/Api/SfvbApi.md#testsfvbcommsemail) | **POST** /sfvb/storefronts/{storefront_oid}/comms/sequences/{commseq_uuid}/steps/{step_uuid}/test_email | Send one test of an email step&#39;s email to a user on this account
*SfvbApi* | [**testSfvbCommsPostcard**](docs/Api/SfvbApi.md#testsfvbcommspostcard) | **POST** /sfvb/storefronts/{storefront_oid}/comms/sequences/{commseq_uuid}/steps/{step_uuid}/test_postcard | Print and mail one real test postcard
*SfvbApi* | [**testSfvbCommsSms**](docs/Api/SfvbApi.md#testsfvbcommssms) | **POST** /sfvb/storefronts/{storefront_oid}/comms/sequences/{commseq_uuid}/steps/{step_uuid}/test_sms | Send one test of an SMS step to a user on this account
*SfvbApi* | [**unarchiveSfvbUpsellPath**](docs/Api/SfvbApi.md#unarchivesfvbupsellpath) | **POST** /sfvb/storefronts/{storefront_oid}/upsell_paths/{upsell_path_oid}/unarchive | Unarchive an upsell path
*SfvbApi* | [**unfavoriteSfvbLibraryEntry**](docs/Api/SfvbApi.md#unfavoritesfvblibraryentry) | **DELETE** /sfvb/storefronts/{storefront_oid}/library/{library_oid}/favorite | Remove a library entry from favorites
*SfvbApi* | [**unignoreSfvbNotFoundEntry**](docs/Api/SfvbApi.md#unignoresfvbnotfoundentry) | **DELETE** /sfvb/storefronts/{storefront_oid}/not_found/{not_found_id}/ignore | Stop ignoring a 404 path
*SfvbApi* | [**unpublishSfvbLibraryEntry**](docs/Api/SfvbApi.md#unpublishsfvblibraryentry) | **POST** /sfvb/storefronts/{storefront_oid}/library/{library_oid}/unpublish | Narrow who can see a library entry
*SfvbApi* | [**unshareSfvbLibraryEntry**](docs/Api/SfvbApi.md#unsharesfvblibraryentry) | **DELETE** /sfvb/storefronts/{storefront_oid}/library/{library_oid}/shares/{merchant_id} | Stop sharing a library entry with an account
*SfvbApi* | [**updateSfvbAffiliateNetwork**](docs/Api/SfvbApi.md#updatesfvbaffiliatenetwork) | **PUT** /sfvb/storefronts/{storefront_oid}/tracking/affiliate_networks/{affiliate_network_oid} | Change an affiliate network
*SfvbApi* | [**updateSfvbBlogPost**](docs/Api/SfvbApi.md#updatesfvbblogpost) | **PUT** /sfvb/storefronts/{storefront_oid}/blog_posts/{blog_post_oid} | Change a blog post
*SfvbApi* | [**updateSfvbBlogPostTranslationBatch**](docs/Api/SfvbApi.md#updatesfvbblogposttranslationbatch) | **POST** /sfvb/storefronts/{storefront_oid}/blog_posts/translations/batch | Store hand translations across many blog posts in one call
*SfvbApi* | [**updateSfvbCampaign**](docs/Api/SfvbApi.md#updatesfvbcampaign) | **PUT** /sfvb/storefronts/{storefront_oid}/campaigns/{campaign_uuid} | Change a campaign
*SfvbApi* | [**updateSfvbCommsCampaignFolder**](docs/Api/SfvbApi.md#updatesfvbcommscampaignfolder) | **PUT** /sfvb/storefronts/{storefront_oid}/campaign_folders/{folder_uuid} | Rename a campaign folder
*SfvbApi* | [**updateSfvbCommsFlowFolder**](docs/Api/SfvbApi.md#updatesfvbcommsflowfolder) | **PUT** /sfvb/storefronts/{storefront_oid}/flow_folders/{folder_uuid} | Rename a flow folder
*SfvbApi* | [**updateSfvbCommsFolder**](docs/Api/SfvbApi.md#updatesfvbcommsfolder) | **PUT** /sfvb/storefronts/{storefront_oid}/list_segment_folders/{folder_uuid} | Rename a list and segment folder
*SfvbApi* | [**updateSfvbCommsList**](docs/Api/SfvbApi.md#updatesfvbcommslist) | **PUT** /sfvb/storefronts/{storefront_oid}/lists/{list_uuid} | Change an email list&#39;s name, folder or public settings
*SfvbApi* | [**updateSfvbCommsSegment**](docs/Api/SfvbApi.md#updatesfvbcommssegment) | **PUT** /sfvb/storefronts/{storefront_oid}/segments/{segment_uuid} | Change a segment&#39;s name, rule or folder
*SfvbApi* | [**updateSfvbCommsSendingDomain**](docs/Api/SfvbApi.md#updatesfvbcommssendingdomain) | **PUT** /sfvb/comms/sending_domains/{domain} | Update a sending domain
*SfvbApi* | [**updateSfvbCommsSettings**](docs/Api/SfvbApi.md#updatesfvbcommssettings) | **PUT** /sfvb/storefronts/{storefront_oid}/comms/settings | Change a storefront&#39;s communications settings
*SfvbApi* | [**updateSfvbCommsTwilioAccount**](docs/Api/SfvbApi.md#updatesfvbcommstwilioaccount) | **PUT** /sfvb/comms/twilio_account | Update the Twilio account
*SfvbApi* | [**updateSfvbCoupon**](docs/Api/SfvbApi.md#updatesfvbcoupon) | **PUT** /sfvb/coupons/{coupon_oid} | Change a coupon
*SfvbApi* | [**updateSfvbCouponItemBatch**](docs/Api/SfvbApi.md#updatesfvbcouponitembatch) | **POST** /sfvb/coupons/item_batch | Change items across coupons in one call
*SfvbApi* | [**updateSfvbEmail**](docs/Api/SfvbApi.md#updatesfvbemail) | **PUT** /sfvb/storefronts/{storefront_oid}/emails/{email_uuid} | Change a flow or campaign email&#39;s subject or preview text
*SfvbApi* | [**updateSfvbFlow**](docs/Api/SfvbApi.md#updatesfvbflow) | **PUT** /sfvb/storefronts/{storefront_oid}/flows/{flow_uuid} | Change a flow
*SfvbApi* | [**updateSfvbFlowStatus**](docs/Api/SfvbApi.md#updatesfvbflowstatus) | **PUT** /sfvb/storefronts/{storefront_oid}/flows/{flow_uuid}/status | Turn a flow on or off
*SfvbApi* | [**updateSfvbItemAttributeBatch**](docs/Api/SfvbApi.md#updatesfvbitemattributebatch) | **POST** /sfvb/storefronts/{storefront_oid}/items/attributes/batch | Change attributes across many items in one call
*SfvbApi* | [**updateSfvbItemDefaultPage**](docs/Api/SfvbApi.md#updatesfvbitemdefaultpage) | **POST** /sfvb/storefronts/{storefront_oid}/items/default_page | Move items&#39; default (canonical) pages
*SfvbApi* | [**updateSfvbItemTranslationBatch**](docs/Api/SfvbApi.md#updatesfvbitemtranslationbatch) | **POST** /sfvb/storefronts/{storefront_oid}/items/translations/batch | Store hand translations across many items in one call
*SfvbApi* | [**updateSfvbLibraryEntry**](docs/Api/SfvbApi.md#updatesfvblibraryentry) | **PUT** /sfvb/storefronts/{storefront_oid}/library/{library_oid} | Update a library entry&#39;s draft
*SfvbApi* | [**updateSfvbPageTranslationBatch**](docs/Api/SfvbApi.md#updatesfvbpagetranslationbatch) | **POST** /sfvb/storefronts/{storefront_oid}/pages/translations/batch | Store hand translations across many pages in one call
*SfvbApi* | [**updateSfvbRedirect**](docs/Api/SfvbApi.md#updatesfvbredirect) | **PUT** /sfvb/storefronts/{storefront_oid}/redirects/{redirect_id} | Change a redirect rule
*SfvbApi* | [**updateSfvbSearchFacets**](docs/Api/SfvbApi.md#updatesfvbsearchfacets) | **PUT** /sfvb/storefronts/{storefront_oid}/search/facets | Change the storefront&#39;s faceted search configuration
*SfvbApi* | [**updateSfvbSequenceStep**](docs/Api/SfvbApi.md#updatesfvbsequencestep) | **PUT** /sfvb/storefronts/{storefront_oid}/sequences/{sequence_uuid}/steps/{step_uuid} | Change one step&#39;s settings or audience filter
*SfvbApi* | [**updateSfvbSiteSeo**](docs/Api/SfvbApi.md#updatesfvbsiteseo) | **PUT** /sfvb/storefronts/{storefront_oid}/seo | Change a storefront&#39;s search engine settings
*SfvbApi* | [**updateSfvbSmartAttribution**](docs/Api/SfvbApi.md#updatesfvbsmartattribution) | **PUT** /sfvb/storefronts/{storefront_oid}/smart_attribution | Change a storefront&#39;s Smart Attribution configuration
*SfvbApi* | [**updateSfvbTrackingAdvanced**](docs/Api/SfvbApi.md#updatesfvbtrackingadvanced) | **PUT** /sfvb/storefronts/{storefront_oid}/tracking/advanced | Change a storefront&#39;s advanced conversion settings
*SfvbApi* | [**updateSfvbTrackingHtml**](docs/Api/SfvbApi.md#updatesfvbtrackinghtml) | **PUT** /sfvb/storefronts/{storefront_oid}/tracking/html/{slot} | Write one custom tracking HTML slot
*SfvbApi* | [**updateSfvbTrackingPrivacy**](docs/Api/SfvbApi.md#updatesfvbtrackingprivacy) | **PUT** /sfvb/storefronts/{storefront_oid}/tracking/privacy | Change a storefront&#39;s privacy rules
*SfvbApi* | [**updateSfvbTrackingProvider**](docs/Api/SfvbApi.md#updatesfvbtrackingprovider) | **PUT** /sfvb/storefronts/{storefront_oid}/tracking/providers/{provider} | Change one tracking provider
*SfvbApi* | [**updateSfvbTransactionalEmail**](docs/Api/SfvbApi.md#updatesfvbtransactionalemail) | **PUT** /sfvb/storefronts/{storefront_oid}/transactional_emails/{file_name} | Change a transactional email&#39;s subject, delivery options, sender or text message
*SfvbApi* | [**updateSfvbUpsellOffer**](docs/Api/SfvbApi.md#updatesfvbupselloffer) | **PUT** /sfvb/storefronts/{storefront_oid}/upsell_offers/{upsell_offer_oid} | Update an upsell offer
*SfvbApi* | [**updateSfvbUpsellPath**](docs/Api/SfvbApi.md#updatesfvbupsellpath) | **PUT** /sfvb/storefronts/{storefront_oid}/upsell_paths/{upsell_path_oid} | Update an upsell path
*SfvbApi* | [**updateSfvbUtmShortcode**](docs/Api/SfvbApi.md#updatesfvbutmshortcode) | **PUT** /sfvb/storefronts/{storefront_oid}/utm_shortcodes/{shortcode_oid} | Change a UTM shortcode
*SfvbApi* | [**uploadSfvbFile**](docs/Api/SfvbApi.md#uploadsfvbfile) | **POST** /sfvb/storefronts/{storefront_oid}/files/upload | Store a binary asset that was already uploaded
*SfvbApi* | [**validateSfvbCjson**](docs/Api/SfvbApi.md#validatesfvbcjson) | **POST** /sfvb/cjson/validate | Validate CJSON
*SfvbApi* | [**validateSfvbCommsRuler**](docs/Api/SfvbApi.md#validatesfvbcommsruler) | **POST** /sfvb/storefronts/{storefront_oid}/comms/ruler/validate | Check an Event Ruler pattern for an Is in BigQuery segment rule
*SfvbApi* | [**validateSfvbVelocity**](docs/Api/SfvbApi.md#validatesfvbvelocity) | **POST** /sfvb/storefronts/{storefront_oid}/themes/{theme_oid}/velocity/validate | Validate a Velocity template against a theme
*SsoApi* | [**getSsoSessionUser**](docs/Api/SsoApi.md#getssosessionuser) | **GET** /sso/session/user | Get single sign on session user
*SsoApi* | [**ssoAuthorize**](docs/Api/SsoApi.md#ssoauthorize) | **PUT** /sso/authorize | Authorize a single sign on session
*SsoApi* | [**ssoSessionRevoke**](docs/Api/SsoApi.md#ssosessionrevoke) | **DELETE** /sso/session/revoke | Revoke single sign on session
*SsoApi* | [**ssoToken**](docs/Api/SsoApi.md#ssotoken) | **PUT** /sso/token | Exchange a single sign on code for a simple key token
*StorefrontApi* | [**addToLibrary**](docs/Api/StorefrontApi.md#addtolibrary) | **POST** /storefront/code_library | Add to library
*StorefrontApi* | [**applyToStoreFront**](docs/Api/StorefrontApi.md#applytostorefront) | **POST** /storefront/code_library/apply | Apply library item to storefront.
*StorefrontApi* | [**archiveEmailList**](docs/Api/StorefrontApi.md#archiveemaillist) | **POST** /storefront/{storefront_oid}/email/lists/{email_list_uuid}/archive | Archive email list
*StorefrontApi* | [**archiveEmailSegment**](docs/Api/StorefrontApi.md#archiveemailsegment) | **POST** /storefront/{storefront_oid}/email/segments/{email_segment_uuid}/archive | Archive email segment
*StorefrontApi* | [**backPopulateEmailFlow**](docs/Api/StorefrontApi.md#backpopulateemailflow) | **POST** /storefront/{storefront_oid}/email/flows/{email_flow_uuid}/backfill | Back populate email flow
*StorefrontApi* | [**checkDownloadEmailSegment**](docs/Api/StorefrontApi.md#checkdownloademailsegment) | **POST** /storefront/{storefront_oid}/email/segments/{email_segment_uuid}/downloadPrepare/{email_segment_rebuild_uuid} | Check download of email segment
*StorefrontApi* | [**cloneEmailCampaign**](docs/Api/StorefrontApi.md#cloneemailcampaign) | **POST** /storefront/{storefront_oid}/email/campaigns/{email_campaign_uuid}/clone | Clone email campaign
*StorefrontApi* | [**cloneEmailFlow**](docs/Api/StorefrontApi.md#cloneemailflow) | **POST** /storefront/{storefront_oid}/email/flows/{email_flow_uuid}/clone | Clone email flow
*StorefrontApi* | [**createEmailSendingDomain**](docs/Api/StorefrontApi.md#createemailsendingdomain) | **POST** /storefront/email/sending_domains/{domain}/create | Create email campaign
*StorefrontApi* | [**createEmailSendingDomain2**](docs/Api/StorefrontApi.md#createemailsendingdomain2) | **POST** /storefront/email/sending_domains | Create email sending domain for various providers
*StorefrontApi* | [**createFsDirectory**](docs/Api/StorefrontApi.md#createfsdirectory) | **POST** /storefront/{id}/fs/dir | Create file manager directory
*StorefrontApi* | [**createTwilioAccount**](docs/Api/StorefrontApi.md#createtwilioaccount) | **POST** /storefront/twilio/accounts | Create Twilio account
*StorefrontApi* | [**deleteEmailCampaignFolder**](docs/Api/StorefrontApi.md#deleteemailcampaignfolder) | **DELETE** /storefront/{storefront_oid}/email/campaign_folders/{email_campaign_folder_uuid} | Delete email campaignFolder
*StorefrontApi* | [**deleteEmailCommseqStat**](docs/Api/StorefrontApi.md#deleteemailcommseqstat) | **DELETE** /storefront/{storefront_oid}/email/commseqs/{commseq_uuid}/stat | Delete communication sequence stats
*StorefrontApi* | [**deleteEmailEmail**](docs/Api/StorefrontApi.md#deleteemailemail) | **DELETE** /storefront/{storefront_oid}/email/emails/{commseq_email_uuid} | Delete email email
*StorefrontApi* | [**deleteEmailFlowFolder**](docs/Api/StorefrontApi.md#deleteemailflowfolder) | **DELETE** /storefront/{storefront_oid}/email/flow_folders/{email_flow_folder_uuid} | Delete email flowFolder
*StorefrontApi* | [**deleteEmailListCustomer**](docs/Api/StorefrontApi.md#deleteemaillistcustomer) | **DELETE** /storefront/{storefront_oid}/email/lists/{email_list_uuid}/customers/{email_customer_uuid} | Delete email list customer
*StorefrontApi* | [**deleteEmailListSegmentFolder**](docs/Api/StorefrontApi.md#deleteemaillistsegmentfolder) | **DELETE** /storefront/{storefront_oid}/email/list_segment_folders/{email_list_segment_folder_uuid} | Delete email ListSegmentFolder
*StorefrontApi* | [**deleteEmailPostcard**](docs/Api/StorefrontApi.md#deleteemailpostcard) | **DELETE** /storefront/{storefront_oid}/email/postcards/{commseq_postcard_uuid} | Delete email postcard
*StorefrontApi* | [**deleteEmailSendingDomain**](docs/Api/StorefrontApi.md#deleteemailsendingdomain) | **DELETE** /storefront/email/sending_domains/{domain} | delete email campaign
*StorefrontApi* | [**deleteExperiment**](docs/Api/StorefrontApi.md#deleteexperiment) | **DELETE** /storefront/{storefront_oid}/experiments/{storefront_experiment_oid} | Delete experiment
*StorefrontApi* | [**deleteFsFile**](docs/Api/StorefrontApi.md#deletefsfile) | **DELETE** /storefront/{id}/fs/file | Delete file manager directory
*StorefrontApi* | [**deleteHeatmap**](docs/Api/StorefrontApi.md#deleteheatmap) | **DELETE** /storefront/{storefront_oid}/screen_recordings/heatmap | Delete screen recording heatmap
*StorefrontApi* | [**deleteLibraryItem**](docs/Api/StorefrontApi.md#deletelibraryitem) | **DELETE** /storefront/code_library/{library_item_oid} | Delete library item
*StorefrontApi* | [**deleteLibraryItemPublishedVersions**](docs/Api/StorefrontApi.md#deletelibraryitempublishedversions) | **DELETE** /storefront/code_library/{library_item_oid}/published_versions | Delete all published versions for a library item, including anything in review.
*StorefrontApi* | [**deleteScreenRecordingSegment**](docs/Api/StorefrontApi.md#deletescreenrecordingsegment) | **DELETE** /storefront/{storefront_oid}/screen_recordings/segments/{screen_recording_segment_oid} | Delete screen recording segment
*StorefrontApi* | [**deleteTwilioAccount**](docs/Api/StorefrontApi.md#deletetwilioaccount) | **DELETE** /storefront/twilio/accounts/{esp_twilio_uuid} | delete Twilio account
*StorefrontApi* | [**duplicateLibraryItem**](docs/Api/StorefrontApi.md#duplicatelibraryitem) | **POST** /storefront/code_library/{library_item_oid}/duplicate | Duplicate library item.
*StorefrontApi* | [**enrollCommseqCustomer**](docs/Api/StorefrontApi.md#enrollcommseqcustomer) | **POST** /storefront/{storefront_oid}/email/commseqs/{commseq_uuid}/enroll | Enroll a customer into a communication sequence
*StorefrontApi* | [**favoriteScreenRecording**](docs/Api/StorefrontApi.md#favoritescreenrecording) | **POST** /storefront/{storefront_oid}/screen_recordings/{screen_recording_uuid}/favorite | Update favorite flag on screen recording
*StorefrontApi* | [**geocodeAddress**](docs/Api/StorefrontApi.md#geocodeaddress) | **POST** /storefront/{storefront_oid}/email/geocode | Obtain lat/long for an address
*StorefrontApi* | [**getCountries**](docs/Api/StorefrontApi.md#getcountries) | **GET** /storefront/{storefront_oid}/email/countries | Get countries
*StorefrontApi* | [**getEditorToken**](docs/Api/StorefrontApi.md#geteditortoken) | **GET** /storefront/{storefront_oid}/editor_token | Gets editor token
*StorefrontApi* | [**getEmailBaseTemplates**](docs/Api/StorefrontApi.md#getemailbasetemplates) | **GET** /storefront/{storefront_oid}/email/baseTemplates | Get email communication base templates
*StorefrontApi* | [**getEmailCampaign**](docs/Api/StorefrontApi.md#getemailcampaign) | **GET** /storefront/{storefront_oid}/email/campaigns/{email_campaign_uuid} | Get email campaign
*StorefrontApi* | [**getEmailCampaignFolder**](docs/Api/StorefrontApi.md#getemailcampaignfolder) | **GET** /storefront/{storefront_oid}/email/campaign_folders/{email_campaign_folder_uuid} | Get email campaign folder
*StorefrontApi* | [**getEmailCampaignFolders**](docs/Api/StorefrontApi.md#getemailcampaignfolders) | **GET** /storefront/{storefront_oid}/email/campaign_folders | Get email campaign folders
*StorefrontApi* | [**getEmailCampaignScreenshots**](docs/Api/StorefrontApi.md#getemailcampaignscreenshots) | **GET** /storefront/{storefront_oid}/email/campaigns/{email_campaign_uuid}/screenshots | Get email campaign screenshots
*StorefrontApi* | [**getEmailCampaigns**](docs/Api/StorefrontApi.md#getemailcampaigns) | **GET** /storefront/{storefront_oid}/email/campaigns | Get email campaigns
*StorefrontApi* | [**getEmailCampaignsWithStats**](docs/Api/StorefrontApi.md#getemailcampaignswithstats) | **GET** /storefront/{storefront_oid}/email/campaignsWithStats/{stat_days} | Get email campaigns with stats
*StorefrontApi* | [**getEmailCommseq**](docs/Api/StorefrontApi.md#getemailcommseq) | **GET** /storefront/{storefront_oid}/email/commseqs/{commseq_uuid} | Get email commseq
*StorefrontApi* | [**getEmailCommseqEditorValues**](docs/Api/StorefrontApi.md#getemailcommseqeditorvalues) | **GET** /storefront/{storefront_oid}/email/commseqs/editorValues | Get email merchant specific editor values
*StorefrontApi* | [**getEmailCommseqEmailStats**](docs/Api/StorefrontApi.md#getemailcommseqemailstats) | **POST** /storefront/{storefront_oid}/email/commseqs/{commseq_uuid}/emailStats | Get email communication sequence emails stats
*StorefrontApi* | [**getEmailCommseqPostcardStats**](docs/Api/StorefrontApi.md#getemailcommseqpostcardstats) | **POST** /storefront/{storefront_oid}/email/commseqs/{commseq_uuid}/postcardStats | Get email communication sequence postcard stats
*StorefrontApi* | [**getEmailCommseqPostcardTracking**](docs/Api/StorefrontApi.md#getemailcommseqpostcardtracking) | **GET** /storefront/{storefront_oid}/email/postcards/{commseq_postcard_uuid}/tracking | Get email communication postcard tracking
*StorefrontApi* | [**getEmailCommseqRateLimiters**](docs/Api/StorefrontApi.md#getemailcommseqratelimiters) | **GET** /storefront/{storefront_oid}/email/commseqs/{commseq_uuid}/rate_limiters | Get email commseq rate limiters
*StorefrontApi* | [**getEmailCommseqSmsStats**](docs/Api/StorefrontApi.md#getemailcommseqsmsstats) | **POST** /storefront/{storefront_oid}/email/commseqs/{commseq_uuid}/smsStats | Get email communication sequence sms stats
*StorefrontApi* | [**getEmailCommseqStatOverall**](docs/Api/StorefrontApi.md#getemailcommseqstatoverall) | **GET** /storefront/{storefront_oid}/email/commseqs/{commseq_uuid}/stat | Get communication sequence stats overall
*StorefrontApi* | [**getEmailCommseqStepStats**](docs/Api/StorefrontApi.md#getemailcommseqstepstats) | **POST** /storefront/{storefront_oid}/email/commseqs/{commseq_uuid}/stepStats | Get email communication sequence step stats
*StorefrontApi* | [**getEmailCommseqStepWaiting**](docs/Api/StorefrontApi.md#getemailcommseqstepwaiting) | **POST** /storefront/{storefront_oid}/email/commseqs/{commseq_uuid}/waiting | Get email communication sequence customers waiting at each requested step
*StorefrontApi* | [**getEmailCommseqWebhookEditorValues**](docs/Api/StorefrontApi.md#getemailcommseqwebhookeditorvalues) | **GET** /storefront/{storefront_oid}/email/commseqs/{commseq_uuid}/webhookEditorValues | Get email webhook editor values
*StorefrontApi* | [**getEmailCommseqs**](docs/Api/StorefrontApi.md#getemailcommseqs) | **GET** /storefront/{storefront_oid}/email/commseqs | Get email commseqs
*StorefrontApi* | [**getEmailCustomerDispatchLogs**](docs/Api/StorefrontApi.md#getemailcustomerdispatchlogs) | **GET** /storefront/{storefront_oid}/email/customers/{email_customer_uuid}/dispatch_logs | Get a customer&#39;s dispatch-log journey across all flows/campaigns
*StorefrontApi* | [**getEmailCustomerEditorUrl**](docs/Api/StorefrontApi.md#getemailcustomereditorurl) | **GET** /storefront/{storefront_oid}/email/customers/{email_customer_uuid}/editor_url | Get customers editor URL
*StorefrontApi* | [**getEmailCustomers**](docs/Api/StorefrontApi.md#getemailcustomers) | **GET** /storefront/{storefront_oid}/email/customers | Get email customers
*StorefrontApi* | [**getEmailDashboardActivity**](docs/Api/StorefrontApi.md#getemaildashboardactivity) | **GET** /storefront/{storefront_oid}/email/dashboard_activity | Get email dashboard activity
*StorefrontApi* | [**getEmailDashboardStats**](docs/Api/StorefrontApi.md#getemaildashboardstats) | **GET** /storefront/{storefront_oid}/email/dashboard_stats | Get dashboard stats
*StorefrontApi* | [**getEmailDispatchLogCustomerLookup**](docs/Api/StorefrontApi.md#getemaildispatchlogcustomerlookup) | **GET** /storefront/{storefront_oid}/email/dispatch_logs/customer_lookup | Resolve a customer email to its ESP customer UUID
*StorefrontApi* | [**getEmailDispatchLogs**](docs/Api/StorefrontApi.md#getemaildispatchlogs) | **GET** /storefront/{storefront_oid}/email/commseqs/{commseq_uuid}/steps/{commseq_step_uuid}/logs | Get email dispatch logs
*StorefrontApi* | [**getEmailEmail**](docs/Api/StorefrontApi.md#getemailemail) | **GET** /storefront/{storefront_oid}/email/emails/{commseq_email_uuid} | Get email email
*StorefrontApi* | [**getEmailEmailClicks**](docs/Api/StorefrontApi.md#getemailemailclicks) | **GET** /storefront/{storefront_oid}/email/commseqs/{commseq_uuid}/steps/{commseq_step_uuid}/emails/{commseq_email_uuid}/clicks | Get email email clicks
*StorefrontApi* | [**getEmailEmailCustomerEditorUrl**](docs/Api/StorefrontApi.md#getemailemailcustomereditorurl) | **GET** /storefront/{storefront_oid}/email/emails/{commseq_email_uuid}/orders/{order_id}/editor_url | Get email order customer editor url
*StorefrontApi* | [**getEmailEmailOrders**](docs/Api/StorefrontApi.md#getemailemailorders) | **GET** /storefront/{storefront_oid}/email/commseqs/{commseq_uuid}/steps/{commseq_step_uuid}/emails/{commseq_email_uuid}/orders | Get email email orders
*StorefrontApi* | [**getEmailEmails**](docs/Api/StorefrontApi.md#getemailemails) | **GET** /storefront/{storefront_oid}/email/emails | Get email emails
*StorefrontApi* | [**getEmailEmailsMultiple**](docs/Api/StorefrontApi.md#getemailemailsmultiple) | **POST** /storefront/{storefront_oid}/email/emails/multiple | Get email emails multiple
*StorefrontApi* | [**getEmailFlow**](docs/Api/StorefrontApi.md#getemailflow) | **GET** /storefront/{storefront_oid}/email/flows/{email_flow_uuid} | Get email flow
*StorefrontApi* | [**getEmailFlowFolder**](docs/Api/StorefrontApi.md#getemailflowfolder) | **GET** /storefront/{storefront_oid}/email/flow_folders/{email_flow_folder_uuid} | Get email flow folder
*StorefrontApi* | [**getEmailFlowFolders**](docs/Api/StorefrontApi.md#getemailflowfolders) | **GET** /storefront/{storefront_oid}/email/flow_folders | Get email flow folders
*StorefrontApi* | [**getEmailFlowScreenshots**](docs/Api/StorefrontApi.md#getemailflowscreenshots) | **GET** /storefront/{storefront_oid}/email/flows/{email_flow_uuid}/screenshots | Get email flow screenshots
*StorefrontApi* | [**getEmailFlows**](docs/Api/StorefrontApi.md#getemailflows) | **GET** /storefront/{storefront_oid}/email/flows | Get email flows
*StorefrontApi* | [**getEmailGlobalSettings**](docs/Api/StorefrontApi.md#getemailglobalsettings) | **GET** /storefront/email/global_settings | Get email globalsettings
*StorefrontApi* | [**getEmailList**](docs/Api/StorefrontApi.md#getemaillist) | **GET** /storefront/{storefront_oid}/email/lists/{email_list_uuid} | Get email list
*StorefrontApi* | [**getEmailListCustomerEditorUrl**](docs/Api/StorefrontApi.md#getemaillistcustomereditorurl) | **GET** /storefront/{storefront_oid}/email/lists/{email_list_uuid}/customers/{email_customer_uuid}/editor_url | Get email list customer editor url
*StorefrontApi* | [**getEmailListCustomers**](docs/Api/StorefrontApi.md#getemaillistcustomers) | **GET** /storefront/{storefront_oid}/email/lists/{email_list_uuid}/customers | Get email list customers
*StorefrontApi* | [**getEmailListSegmentFolder**](docs/Api/StorefrontApi.md#getemaillistsegmentfolder) | **GET** /storefront/{storefront_oid}/email/list_segment_folders/{email_list_segment_folder_uuid} | Get email campaign folder
*StorefrontApi* | [**getEmailListSegmentFolders**](docs/Api/StorefrontApi.md#getemaillistsegmentfolders) | **GET** /storefront/{storefront_oid}/email/list_segment_folders | Get email campaign folders
*StorefrontApi* | [**getEmailLists**](docs/Api/StorefrontApi.md#getemaillists) | **GET** /storefront/{storefront_oid}/email/lists | Get email lists
*StorefrontApi* | [**getEmailPerformance**](docs/Api/StorefrontApi.md#getemailperformance) | **GET** /storefront/{storefront_oid}/email/performance | Get email performance
*StorefrontApi* | [**getEmailPlan**](docs/Api/StorefrontApi.md#getemailplan) | **GET** /storefront/{storefront_oid}/email/plan | Get email plan
*StorefrontApi* | [**getEmailPostcard**](docs/Api/StorefrontApi.md#getemailpostcard) | **GET** /storefront/{storefront_oid}/email/postcards/{commseq_postcard_uuid} | Get email postcard
*StorefrontApi* | [**getEmailPostcards**](docs/Api/StorefrontApi.md#getemailpostcards) | **GET** /storefront/{storefront_oid}/email/postcards | Get email postcards
*StorefrontApi* | [**getEmailPostcardsMultiple**](docs/Api/StorefrontApi.md#getemailpostcardsmultiple) | **POST** /storefront/{storefront_oid}/email/postcards/multiple | Get email postcards multiple
*StorefrontApi* | [**getEmailReviewStatus**](docs/Api/StorefrontApi.md#getemailreviewstatus) | **GET** /storefront/{storefront_oid}/email/emails/{commseq_email_uuid}/review_status | Get the review status of an email
*StorefrontApi* | [**getEmailReviewStatusesMultiple**](docs/Api/StorefrontApi.md#getemailreviewstatusesmultiple) | **POST** /storefront/{storefront_oid}/email/emails/review_status/multiple | Get the review status of multiple emails
*StorefrontApi* | [**getEmailSegment**](docs/Api/StorefrontApi.md#getemailsegment) | **GET** /storefront/{storefront_oid}/email/segments/{email_segment_uuid} | Get email segment
*StorefrontApi* | [**getEmailSegmentCustomerEditorUrl**](docs/Api/StorefrontApi.md#getemailsegmentcustomereditorurl) | **GET** /storefront/{storefront_oid}/email/segments/{email_segment_uuid}/customers/{email_customer_uuid}/editor_url | Get email segment customers editor URL
*StorefrontApi* | [**getEmailSegmentCustomers**](docs/Api/StorefrontApi.md#getemailsegmentcustomers) | **GET** /storefront/{storefront_oid}/email/segments/{email_segment_uuid}/customers | Get email segment customers
*StorefrontApi* | [**getEmailSegments**](docs/Api/StorefrontApi.md#getemailsegments) | **GET** /storefront/{storefront_oid}/email/segments | Get email segments
*StorefrontApi* | [**getEmailSendingDomain**](docs/Api/StorefrontApi.md#getemailsendingdomain) | **GET** /storefront/email/sending_domain/{domain} | Get email sending domain
*StorefrontApi* | [**getEmailSendingDomainStatus**](docs/Api/StorefrontApi.md#getemailsendingdomainstatus) | **POST** /storefront/email/sending_domains/{domain}/status | Get email sending domain status
*StorefrontApi* | [**getEmailSendingDomains**](docs/Api/StorefrontApi.md#getemailsendingdomains) | **GET** /storefront/email/sending_domains | Get email sending domains
*StorefrontApi* | [**getEmailSettings**](docs/Api/StorefrontApi.md#getemailsettings) | **GET** /storefront/{storefront_oid}/email/settings | Get email settings
*StorefrontApi* | [**getEmailSmsOrders**](docs/Api/StorefrontApi.md#getemailsmsorders) | **GET** /storefront/{storefront_oid}/email/commseqs/{commseq_uuid}/steps/{commseq_step_uuid}/sms/orders | Get email sms orders
*StorefrontApi* | [**getEmailStepDispatchLogDetail**](docs/Api/StorefrontApi.md#getemailstepdispatchlogdetail) | **GET** /storefront/{storefront_oid}/email/commseqs/{commseq_uuid}/steps/{commseq_step_uuid}/dispatch_logs/detail | Get the full detail of a single dispatch-log record
*StorefrontApi* | [**getEmailStepDispatchLogs**](docs/Api/StorefrontApi.md#getemailstepdispatchlogs) | **GET** /storefront/{storefront_oid}/email/commseqs/{commseq_uuid}/steps/{commseq_step_uuid}/dispatch_logs | Get a paginated, date-boundable dispatch-log feed for a step
*StorefrontApi* | [**getEmailTemplate**](docs/Api/StorefrontApi.md#getemailtemplate) | **GET** /storefront/{storefront_oid}/email/templates/{email_template_oid} | Get email template
*StorefrontApi* | [**getEmailTemplates**](docs/Api/StorefrontApi.md#getemailtemplates) | **GET** /storefront/{storefront_oid}/email/templates | Get email templates
*StorefrontApi* | [**getEmailThirdPartyProviders**](docs/Api/StorefrontApi.md#getemailthirdpartyproviders) | **GET** /storefront/{storefront_oid}/email/third_party_providers | Get a list of third party email providers
*StorefrontApi* | [**getExperiments**](docs/Api/StorefrontApi.md#getexperiments) | **GET** /storefront/{storefront_oid}/experiments | Get experiments
*StorefrontApi* | [**getFsDirectory**](docs/Api/StorefrontApi.md#getfsdirectory) | **GET** /storefront/{id}/fs/dir | Get file manager directory
*StorefrontApi* | [**getHeatmap**](docs/Api/StorefrontApi.md#getheatmap) | **POST** /storefront/{storefront_oid}/screen_recordings/heatmap | Get screen recording heatmap
*StorefrontApi* | [**getHeatmapIndex**](docs/Api/StorefrontApi.md#getheatmapindex) | **POST** /storefront/{storefront_oid}/screen_recordings/heatmap/index | Get screen recording heatmap index
*StorefrontApi* | [**getHistogramPropertyNames**](docs/Api/StorefrontApi.md#gethistogrampropertynames) | **GET** /storefront/{storefront_oid}/email/histogram/property_names | Get histogram property names
*StorefrontApi* | [**getHistogramPropertyValues**](docs/Api/StorefrontApi.md#gethistogrampropertyvalues) | **GET** /storefront/{storefront_oid}/email/histogram/property_values | Get histogram property values
*StorefrontApi* | [**getLibraryFilterValues**](docs/Api/StorefrontApi.md#getlibraryfiltervalues) | **GET** /storefront/code_library/filter_values | Get library values used to populate drop down boxes for filtering.
*StorefrontApi* | [**getLibraryItem**](docs/Api/StorefrontApi.md#getlibraryitem) | **GET** /storefront/code_library/{library_item_oid} | Get library item.
*StorefrontApi* | [**getLibraryItemPublishedVersions**](docs/Api/StorefrontApi.md#getlibraryitempublishedversions) | **GET** /storefront/code_library/{library_item_oid}/published_versions | Get all published versions for a library item.
*StorefrontApi* | [**getScreenRecording**](docs/Api/StorefrontApi.md#getscreenrecording) | **GET** /storefront/{storefront_oid}/screen_recordings/{screen_recording_uuid} | Get screen recording
*StorefrontApi* | [**getScreenRecordingPageViewData**](docs/Api/StorefrontApi.md#getscreenrecordingpageviewdata) | **GET** /storefront/{storefront_oid}/screen_recordings/{screen_recording_uuid}/page_view_data/{screen_recording_page_view_uuid} | Get screen recording page view data
*StorefrontApi* | [**getScreenRecordingSegment**](docs/Api/StorefrontApi.md#getscreenrecordingsegment) | **GET** /storefront/{storefront_oid}/screen_recordings/segments/{screen_recording_segment_oid} | Get screen recording segment
*StorefrontApi* | [**getScreenRecordingSegments**](docs/Api/StorefrontApi.md#getscreenrecordingsegments) | **GET** /storefront/{storefront_oid}/screen_recordings/segments | Get screen recording segments
*StorefrontApi* | [**getScreenRecordingSettings**](docs/Api/StorefrontApi.md#getscreenrecordingsettings) | **GET** /storefront/{storefront_oid}/screen_recordings/settings | Get screen recording settings
*StorefrontApi* | [**getScreenRecordingTags**](docs/Api/StorefrontApi.md#getscreenrecordingtags) | **POST** /storefront/{storefront_oid}/screen_recordings/tags | Get tags used by screen recording
*StorefrontApi* | [**getScreenRecordingsByQuery**](docs/Api/StorefrontApi.md#getscreenrecordingsbyquery) | **POST** /storefront/{storefront_oid}/screen_recordings/query | Query screen recordings
*StorefrontApi* | [**getScreenRecordingsBySegment**](docs/Api/StorefrontApi.md#getscreenrecordingsbysegment) | **POST** /storefront/{storefront_oid}/screen_recordings/segments/{screen_recording_segment_oid}/query | Get screen recordings by segment
*StorefrontApi* | [**getStoreFrontPricingTiers**](docs/Api/StorefrontApi.md#getstorefrontpricingtiers) | **GET** /storefront/pricing_tiers | Retrieve pricing tiers
*StorefrontApi* | [**getStoreFronts**](docs/Api/StorefrontApi.md#getstorefronts) | **GET** /storefront | Get storefronts (internal use only for security reasons)
*StorefrontApi* | [**getThumbnailParameters**](docs/Api/StorefrontApi.md#getthumbnailparameters) | **POST** /storefront/thumbnailParameters | Get thumbnail parameters
*StorefrontApi* | [**getTransactionEmail**](docs/Api/StorefrontApi.md#gettransactionemail) | **GET** /storefront/{storefront_oid}/transaction_email/list/{email_id} | Gets a transaction email object
*StorefrontApi* | [**getTransactionEmailList**](docs/Api/StorefrontApi.md#gettransactionemaillist) | **GET** /storefront/{storefront_oid}/transaction_email/list | Gets a list of transaction email names
*StorefrontApi* | [**getTransactionEmailScreenshots**](docs/Api/StorefrontApi.md#gettransactionemailscreenshots) | **GET** /storefront/{storefront_oid}/transaction_email/list/{email_id}/screenshots | Get transactional email screenshots
*StorefrontApi* | [**getTwilioAccount**](docs/Api/StorefrontApi.md#gettwilioaccount) | **GET** /storefront/twilio/accounts/{esp_twilio_uuid} | Get Twilio account
*StorefrontApi* | [**getTwilioAccounts**](docs/Api/StorefrontApi.md#gettwilioaccounts) | **GET** /storefront/twilio/accounts | Get all Twilio accounts
*StorefrontApi* | [**getUploadFsFileUrl**](docs/Api/StorefrontApi.md#getuploadfsfileurl) | **GET** /storefront/{id}/fs/upload_url/{extension} | Retrieves a S3 url where a file may be uploaded. Once uploaded, use uploadFsFile to trigger the server into reading the S3 bucket and retrieving the file.
*StorefrontApi* | [**globalUnsubscribe**](docs/Api/StorefrontApi.md#globalunsubscribe) | **POST** /storefront/{storefront_oid}/email/globalUnsubscribe | Globally unsubscribe a customer
*StorefrontApi* | [**importEmailThirdPartyProviderList**](docs/Api/StorefrontApi.md#importemailthirdpartyproviderlist) | **POST** /storefront/{storefront_oid}/email/third_party_providers/import | Import a third party provider list
*StorefrontApi* | [**insertEmailCampaign**](docs/Api/StorefrontApi.md#insertemailcampaign) | **POST** /storefront/{storefront_oid}/email/campaigns | Insert email campaign
*StorefrontApi* | [**insertEmailCampaignFolder**](docs/Api/StorefrontApi.md#insertemailcampaignfolder) | **POST** /storefront/{storefront_oid}/email/campaign_folders | Insert email campaign folder
*StorefrontApi* | [**insertEmailCommseq**](docs/Api/StorefrontApi.md#insertemailcommseq) | **POST** /storefront/{storefront_oid}/email/commseqs | Insert email commseq
*StorefrontApi* | [**insertEmailEmail**](docs/Api/StorefrontApi.md#insertemailemail) | **POST** /storefront/{storefront_oid}/email/emails | Insert email email
*StorefrontApi* | [**insertEmailFlow**](docs/Api/StorefrontApi.md#insertemailflow) | **POST** /storefront/{storefront_oid}/email/flows | Insert email flow
*StorefrontApi* | [**insertEmailFlowFolder**](docs/Api/StorefrontApi.md#insertemailflowfolder) | **POST** /storefront/{storefront_oid}/email/flow_folders | Insert email flow folder
*StorefrontApi* | [**insertEmailList**](docs/Api/StorefrontApi.md#insertemaillist) | **POST** /storefront/{storefront_oid}/email/lists | Insert email list
*StorefrontApi* | [**insertEmailListSegmentFolder**](docs/Api/StorefrontApi.md#insertemaillistsegmentfolder) | **POST** /storefront/{storefront_oid}/email/list_segment_folders | Insert email campaign folder
*StorefrontApi* | [**insertEmailPostcard**](docs/Api/StorefrontApi.md#insertemailpostcard) | **POST** /storefront/{storefront_oid}/email/postcards | Insert email postcard
*StorefrontApi* | [**insertEmailSegment**](docs/Api/StorefrontApi.md#insertemailsegment) | **POST** /storefront/{storefront_oid}/email/segments | Insert email segment
*StorefrontApi* | [**insertScreenRecordingSegment**](docs/Api/StorefrontApi.md#insertscreenrecordingsegment) | **POST** /storefront/{storefront_oid}/screen_recordings/segments | Insert screen recording segment
*StorefrontApi* | [**insertUpdatePageContentAttribute**](docs/Api/StorefrontApi.md#insertupdatepagecontentattribute) | **POST** /storefront/{storefront_oid}/pages/{page_oid}/content/attributes | Upsert a page content attribute
*StorefrontApi* | [**prepareDownloadEmailSegment**](docs/Api/StorefrontApi.md#preparedownloademailsegment) | **POST** /storefront/{storefront_oid}/email/segments/{email_segment_uuid}/downloadPrepare | Prepare download of email segment
*StorefrontApi* | [**publishLibraryItem**](docs/Api/StorefrontApi.md#publishlibraryitem) | **POST** /storefront/code_library/{library_item_oid}/publish | Publish library item.
*StorefrontApi* | [**purchaseLibraryItem**](docs/Api/StorefrontApi.md#purchaselibraryitem) | **POST** /storefront/code_library/{library_item_oid}/purchase | Purchase public library item, which creates a copy of the item in your personal code library
*StorefrontApi* | [**releaseEmailCommseqStepWaiting**](docs/Api/StorefrontApi.md#releaseemailcommseqstepwaiting) | **POST** /storefront/{storefront_oid}/email/commseqs/{commseq_uuid}/waiting/{commseq_step_uuid} | Release email communication sequence customers waiting at the specified step
*StorefrontApi* | [**resetEmailCommseqRateLimiters**](docs/Api/StorefrontApi.md#resetemailcommseqratelimiters) | **DELETE** /storefront/{storefront_oid}/email/commseqs/{commseq_uuid}/rate_limiters | Reset email commseq rate limiters (only callable by UltraCart Support)
*StorefrontApi* | [**review**](docs/Api/StorefrontApi.md#review) | **POST** /storefront/{storefront_oid}/email/emails/{commseq_email_uuid}/review | Request a review of an email
*StorefrontApi* | [**search**](docs/Api/StorefrontApi.md#search) | **GET** /storefront/search | Searches for all matching values
*StorefrontApi* | [**search2**](docs/Api/StorefrontApi.md#search2) | **POST** /storefront/search | Searches for all matching values (using POST)
*StorefrontApi* | [**searchEmailListCustomers**](docs/Api/StorefrontApi.md#searchemaillistcustomers) | **GET** /storefront/{storefront_oid}/email/lists/{email_list_uuid}/search | Search email list customers
*StorefrontApi* | [**searchEmailSegmentCustomers**](docs/Api/StorefrontApi.md#searchemailsegmentcustomers) | **GET** /storefront/{storefront_oid}/email/segments/{email_segment_uuid}/search | Search email segment customers
*StorefrontApi* | [**searchLibraryItems**](docs/Api/StorefrontApi.md#searchlibraryitems) | **POST** /storefront/code_library/search | Retrieve library items
*StorefrontApi* | [**searchPublishedItems**](docs/Api/StorefrontApi.md#searchpublisheditems) | **POST** /storefront/code_library/search_published | Retrieve library items
*StorefrontApi* | [**searchReviewItems**](docs/Api/StorefrontApi.md#searchreviewitems) | **POST** /storefront/code_library/search_review | Retrieve library items needing review or rejected
*StorefrontApi* | [**searchSharedItems**](docs/Api/StorefrontApi.md#searchshareditems) | **POST** /storefront/code_library/search_shared | Retrieve library items
*StorefrontApi* | [**sendEmailTest**](docs/Api/StorefrontApi.md#sendemailtest) | **POST** /storefront/{storefront_oid}/email/emails/{commseq_email_uuid}/test | Send email test
*StorefrontApi* | [**sendPostcardTest**](docs/Api/StorefrontApi.md#sendpostcardtest) | **POST** /storefront/{storefront_oid}/email/postcards/{commseq_postcard_uuid}/test | Send postcard test
*StorefrontApi* | [**sendSmsTest**](docs/Api/StorefrontApi.md#sendsmstest) | **POST** /storefront/{storefront_oid}/email/sms/{commseq_uuid}/{commseq_step_uuid}/test | Send SMS test
*StorefrontApi* | [**sendWebhookTest**](docs/Api/StorefrontApi.md#sendwebhooktest) | **POST** /storefront/{storefront_oid}/email/webhooks/test | Send webhook test
*StorefrontApi* | [**sequenceTest**](docs/Api/StorefrontApi.md#sequencetest) | **POST** /storefront/{storefront_oid}/email/commseqs/{commseq_uuid}/test | Sequence test
*StorefrontApi* | [**startEmailCampaign**](docs/Api/StorefrontApi.md#startemailcampaign) | **PUT** /storefront/{storefront_oid}/email/campaigns/{email_campaign_uuid}/start | Start email campaign
*StorefrontApi* | [**subscribeToEmailList**](docs/Api/StorefrontApi.md#subscribetoemaillist) | **POST** /storefront/{storefront_oid}/email/lists/{email_list_uuid}/subscribe | Subscribe customers to email list
*StorefrontApi* | [**sunsetEmailSegment**](docs/Api/StorefrontApi.md#sunsetemailsegment) | **PUT** /storefront/{storefront_oid}/email/segments/{email_segment_uuid}/sunset | Sunset email segment
*StorefrontApi* | [**unfavoriteScreenRecording**](docs/Api/StorefrontApi.md#unfavoritescreenrecording) | **DELETE** /storefront/{storefront_oid}/screen_recordings/{screen_recording_uuid}/favorite | Remove favorite flag on screen recording
*StorefrontApi* | [**updateEmailCampaign**](docs/Api/StorefrontApi.md#updateemailcampaign) | **PUT** /storefront/{storefront_oid}/email/campaigns/{email_campaign_uuid} | Update email campaign
*StorefrontApi* | [**updateEmailCampaignFolder**](docs/Api/StorefrontApi.md#updateemailcampaignfolder) | **PUT** /storefront/{storefront_oid}/email/campaign_folders/{email_campaign_folder_uuid} | Update email campaign folder
*StorefrontApi* | [**updateEmailCommseq**](docs/Api/StorefrontApi.md#updateemailcommseq) | **PUT** /storefront/{storefront_oid}/email/commseqs/{commseq_uuid} | Update email commseq
*StorefrontApi* | [**updateEmailCustomer**](docs/Api/StorefrontApi.md#updateemailcustomer) | **PUT** /storefront/{storefront_oid}/email/customers/{email_customer_uuid} | Update email customer
*StorefrontApi* | [**updateEmailEmail**](docs/Api/StorefrontApi.md#updateemailemail) | **PUT** /storefront/{storefront_oid}/email/emails/{commseq_email_uuid} | Update email email
*StorefrontApi* | [**updateEmailFlow**](docs/Api/StorefrontApi.md#updateemailflow) | **PUT** /storefront/{storefront_oid}/email/flows/{email_flow_uuid} | Update email flow
*StorefrontApi* | [**updateEmailFlowFolder**](docs/Api/StorefrontApi.md#updateemailflowfolder) | **PUT** /storefront/{storefront_oid}/email/flow_folders/{email_flow_folder_uuid} | Update email flow folder
*StorefrontApi* | [**updateEmailGlobalSettings**](docs/Api/StorefrontApi.md#updateemailglobalsettings) | **POST** /storefront/email/global_settings | Update email global settings
*StorefrontApi* | [**updateEmailList**](docs/Api/StorefrontApi.md#updateemaillist) | **PUT** /storefront/{storefront_oid}/email/lists/{email_list_uuid} | Update email list
*StorefrontApi* | [**updateEmailListSegmentFolder**](docs/Api/StorefrontApi.md#updateemaillistsegmentfolder) | **PUT** /storefront/{storefront_oid}/email/list_segment_folders/{email_list_segment_folder_uuid} | Update email campaign folder
*StorefrontApi* | [**updateEmailPlan**](docs/Api/StorefrontApi.md#updateemailplan) | **POST** /storefront/{storefront_oid}/email/plan | Update email plan
*StorefrontApi* | [**updateEmailPostcard**](docs/Api/StorefrontApi.md#updateemailpostcard) | **PUT** /storefront/{storefront_oid}/email/postcards/{commseq_postcard_uuid} | Update email postcard
*StorefrontApi* | [**updateEmailSegment**](docs/Api/StorefrontApi.md#updateemailsegment) | **PUT** /storefront/{storefront_oid}/email/segments/{email_segment_uuid} | Update email segment
*StorefrontApi* | [**updateEmailSendingDomain**](docs/Api/StorefrontApi.md#updateemailsendingdomain) | **PUT** /storefront/email/sending_domains/{domain} | Update email sending domain
*StorefrontApi* | [**updateEmailSettings**](docs/Api/StorefrontApi.md#updateemailsettings) | **POST** /storefront/{storefront_oid}/email/settings | Update email settings
*StorefrontApi* | [**updateExperiment**](docs/Api/StorefrontApi.md#updateexperiment) | **PUT** /storefront/{storefront_oid}/experiments/{storefront_experiment_oid} | Update experiment
*StorefrontApi* | [**updateLibraryItem**](docs/Api/StorefrontApi.md#updatelibraryitem) | **PUT** /storefront/code_library/{library_item_oid} | Update library item. Note that only certain fields may be updated via this method.
*StorefrontApi* | [**updateScreenRecordingMerchantNotes**](docs/Api/StorefrontApi.md#updatescreenrecordingmerchantnotes) | **POST** /storefront/{storefront_oid}/screen_recordings/{screen_recording_uuid}/merchant_notes | Update merchant notes on a screen recording
*StorefrontApi* | [**updateScreenRecordingSegment**](docs/Api/StorefrontApi.md#updatescreenrecordingsegment) | **POST** /storefront/{storefront_oid}/screen_recordings/segments/{screen_recording_segment_oid} | Update screen recording segment
*StorefrontApi* | [**updateScreenRecordingSettings**](docs/Api/StorefrontApi.md#updatescreenrecordingsettings) | **POST** /storefront/{storefront_oid}/screen_recordings/settings | Update screen recording settings
*StorefrontApi* | [**updateScreenRecordingTags**](docs/Api/StorefrontApi.md#updatescreenrecordingtags) | **POST** /storefront/{storefront_oid}/screen_recordings/{screen_recording_uuid}/tags | Update tags on a screen recording
*StorefrontApi* | [**updateTransactionEmail**](docs/Api/StorefrontApi.md#updatetransactionemail) | **PUT** /storefront/{storefront_oid}/transaction_email/list/{email_id} | Updates a transaction email object
*StorefrontApi* | [**updateTwilioAccount**](docs/Api/StorefrontApi.md#updatetwilioaccount) | **PUT** /storefront/twilio/accounts/{esp_twilio_uuid} | Update Twilio account
*StorefrontApi* | [**uploadFsFile**](docs/Api/StorefrontApi.md#uploadfsfile) | **POST** /storefront/{id}/fs/upload | This is the last step in uploading a file after 1) calling getUploadFsFileUrl and 2) uploading a file to the provided url, then finally 3) calling this method and providing the key to trigger the server into reading the S3 bucket and retrieving the file.
*StorefrontApi* | [**validateRuler**](docs/Api/StorefrontApi.md#validateruler) | **POST** /storefront/ruler/validate | Validate AWS Event Ruler
*TaxApi* | [**deleteTaxProviderSelfCity**](docs/Api/TaxApi.md#deletetaxproviderselfcity) | **DELETE** /tax/providers/self/city/{city} | Deletes a Self tax provider city
*TaxApi* | [**deleteTaxProviderSelfCountry**](docs/Api/TaxApi.md#deletetaxproviderselfcountry) | **DELETE** /tax/providers/self/country/{countryCode} | Deletes a Self tax provider country
*TaxApi* | [**deleteTaxProviderSelfCounty**](docs/Api/TaxApi.md#deletetaxproviderselfcounty) | **DELETE** /tax/providers/self/county/{county} | Deletes a Self tax provider county
*TaxApi* | [**deleteTaxProviderSelfPostalCode**](docs/Api/TaxApi.md#deletetaxproviderselfpostalcode) | **DELETE** /tax/providers/self/postalCode/{postal_code} | Deletes a Self tax provider postalCode
*TaxApi* | [**deleteTaxProviderSelfState**](docs/Api/TaxApi.md#deletetaxproviderselfstate) | **DELETE** /tax/providers/self/state/{stateCode} | Deletes a Self tax provider state
*TaxApi* | [**getTaxProviderAnrok**](docs/Api/TaxApi.md#gettaxprovideranrok) | **GET** /tax/providers/anrok | Retrieve the Anrok tax provider
*TaxApi* | [**getTaxProviderAnrokTest**](docs/Api/TaxApi.md#gettaxprovideranroktest) | **GET** /tax/providers/anrok/test | Attempts to connect to Anrok and returns back the response
*TaxApi* | [**getTaxProviderAvalara**](docs/Api/TaxApi.md#gettaxprovideravalara) | **GET** /tax/providers/avalara | Retrieve the Avalara tax provider
*TaxApi* | [**getTaxProviderAvalaraCompanies**](docs/Api/TaxApi.md#gettaxprovideravalaracompanies) | **POST** /tax/providers/avalara/companies | Returns Avalara Tax companies configured by the merchant
*TaxApi* | [**getTaxProviderAvalaraTest**](docs/Api/TaxApi.md#gettaxprovideravalaratest) | **GET** /tax/providers/avalara/test | Attempts to connect to Avalara and returns back the response
*TaxApi* | [**getTaxProviderSelf**](docs/Api/TaxApi.md#gettaxproviderself) | **GET** /tax/providers/self | Retrieve the Self tax provider
*TaxApi* | [**getTaxProviderSelfCountries**](docs/Api/TaxApi.md#gettaxproviderselfcountries) | **GET** /tax/providers/self/countries | Retrieve the Self tax provider countries
*TaxApi* | [**getTaxProviderSelfRegionsByCountryCode**](docs/Api/TaxApi.md#gettaxproviderselfregionsbycountrycode) | **GET** /tax/providers/self/regions/{countryCode} | Retrieve the Self tax provider regions for a given country code
*TaxApi* | [**getTaxProviderSovos**](docs/Api/TaxApi.md#gettaxprovidersovos) | **GET** /tax/providers/sovos | Retrieve the Sovos tax provider
*TaxApi* | [**getTaxProviderSovosTest**](docs/Api/TaxApi.md#gettaxprovidersovostest) | **GET** /tax/providers/sovos/test | Attempts to connect to Sovos and returns back the response
*TaxApi* | [**getTaxProviderTaxCloud**](docs/Api/TaxApi.md#gettaxprovidertaxcloud) | **GET** /tax/providers/taxcloud | Retrieve the TaxCloud tax provider
*TaxApi* | [**getTaxProviderTaxCloudTest**](docs/Api/TaxApi.md#gettaxprovidertaxcloudtest) | **GET** /tax/providers/taxcloud/test | Attempts to connect to TaxCloud and returns back the response
*TaxApi* | [**getTaxProviderTaxJar**](docs/Api/TaxApi.md#gettaxprovidertaxjar) | **GET** /tax/providers/taxjar | Retrieve the TaxJar tax provider
*TaxApi* | [**getTaxProviderTaxJarTest**](docs/Api/TaxApi.md#gettaxprovidertaxjartest) | **GET** /tax/providers/taxjar/test | Attempts to connect to TaxJar and returns back the response
*TaxApi* | [**getTaxProviderUltraCart**](docs/Api/TaxApi.md#gettaxproviderultracart) | **GET** /tax/providers/ultracart | Retrieve the UltraCart tax provider
*TaxApi* | [**getTaxProviders**](docs/Api/TaxApi.md#gettaxproviders) | **GET** /tax/providers | Retrieve tax methods
*TaxApi* | [**setActiveTaxProvider**](docs/Api/TaxApi.md#setactivetaxprovider) | **POST** /tax/providers/setActive/{providerName} | Toggle a tax provider to active
*TaxApi* | [**updateTaxProviderAnrok**](docs/Api/TaxApi.md#updatetaxprovideranrok) | **POST** /tax/providers/anrok | Update the Anrok tax provider
*TaxApi* | [**updateTaxProviderAvalara**](docs/Api/TaxApi.md#updatetaxprovideravalara) | **POST** /tax/providers/avalara | Update the Avalara tax provider
*TaxApi* | [**updateTaxProviderSelf**](docs/Api/TaxApi.md#updatetaxproviderself) | **POST** /tax/providers/self | Update the Self tax provider
*TaxApi* | [**updateTaxProviderSelfCity**](docs/Api/TaxApi.md#updatetaxproviderselfcity) | **POST** /tax/providers/self/city/{city} | Updates a Self tax provider city
*TaxApi* | [**updateTaxProviderSelfCountry**](docs/Api/TaxApi.md#updatetaxproviderselfcountry) | **POST** /tax/providers/self/country/{countryCode} | Updates a Self tax provider country
*TaxApi* | [**updateTaxProviderSelfCounty**](docs/Api/TaxApi.md#updatetaxproviderselfcounty) | **POST** /tax/providers/self/county/{county} | Updates a Self tax provider county
*TaxApi* | [**updateTaxProviderSelfPostalCode**](docs/Api/TaxApi.md#updatetaxproviderselfpostalcode) | **POST** /tax/providers/self/postalCode/{postal_code} | Updates a Self tax provider postalCode
*TaxApi* | [**updateTaxProviderSelfState**](docs/Api/TaxApi.md#updatetaxproviderselfstate) | **POST** /tax/providers/self/state/{stateCode} | Updates a Self tax provider state
*TaxApi* | [**updateTaxProviderSovos**](docs/Api/TaxApi.md#updatetaxprovidersovos) | **POST** /tax/providers/sovos | Update the Sovos tax provider
*TaxApi* | [**updateTaxProviderTaxCloud**](docs/Api/TaxApi.md#updatetaxprovidertaxcloud) | **POST** /tax/providers/taxcloud | Update the TaxCloud tax provider
*TaxApi* | [**updateTaxProviderTaxJar**](docs/Api/TaxApi.md#updatetaxprovidertaxjar) | **POST** /tax/providers/taxjar | Update the TaxJar tax provider
*TaxApi* | [**updateTaxProviderUltraCart**](docs/Api/TaxApi.md#updatetaxproviderultracart) | **POST** /tax/providers/ultracart | Update the UltraCart tax provider
*UserApi* | [**deleteGroup**](docs/Api/UserApi.md#deletegroup) | **DELETE** /user/groups/{group_oid} | Delete a group
*UserApi* | [**deleteUser**](docs/Api/UserApi.md#deleteuser) | **DELETE** /user/users/{user_id} | Delete a user
*UserApi* | [**getGroup**](docs/Api/UserApi.md#getgroup) | **GET** /user/groups/{group_oid} | Retrieve a group
*UserApi* | [**getGroups**](docs/Api/UserApi.md#getgroups) | **GET** /user/groups | Get groups
*UserApi* | [**getUser**](docs/Api/UserApi.md#getuser) | **GET** /user/users/{user_id} | Retrieve a user
*UserApi* | [**getUserLogins**](docs/Api/UserApi.md#getuserlogins) | **GET** /user/users/{user_id}/logins | Retrieve a user&#39;s login history
*UserApi* | [**getUsers**](docs/Api/UserApi.md#getusers) | **GET** /user/users | Get users
*UserApi* | [**insertGroup**](docs/Api/UserApi.md#insertgroup) | **POST** /user/groups | Insert a group
*UserApi* | [**insertUser**](docs/Api/UserApi.md#insertuser) | **POST** /user/users | Insert a user
*UserApi* | [**updateGroup**](docs/Api/UserApi.md#updategroup) | **PUT** /user/groups/{group_oid} | Update a group
*UserApi* | [**updateUser**](docs/Api/UserApi.md#updateuser) | **PUT** /user/users/{user_id} | Update a user
*WebhookApi* | [**deleteWebhook**](docs/Api/WebhookApi.md#deletewebhook) | **DELETE** /webhook/webhooks/{webhookOid} | Delete a webhook
*WebhookApi* | [**deleteWebhookByUrl**](docs/Api/WebhookApi.md#deletewebhookbyurl) | **DELETE** /webhook/webhooks | Delete a webhook by URL
*WebhookApi* | [**getWebhookEventCategories**](docs/Api/WebhookApi.md#getwebhookeventcategories) | **GET** /webhook/webhook_event_categories | Retrieve webhook event categories
*WebhookApi* | [**getWebhookLog**](docs/Api/WebhookApi.md#getwebhooklog) | **GET** /webhook/webhooks/{webhookOid}/logs/{requestId} | Retrieve an individual log
*WebhookApi* | [**getWebhookLogSummaries**](docs/Api/WebhookApi.md#getwebhooklogsummaries) | **GET** /webhook/webhooks/{webhookOid}/logs | Retrieve the log summaries
*WebhookApi* | [**getWebhooks**](docs/Api/WebhookApi.md#getwebhooks) | **GET** /webhook/webhooks | Retrieve webhooks
*WebhookApi* | [**insertWebhook**](docs/Api/WebhookApi.md#insertwebhook) | **POST** /webhook/webhooks | Add a webhook
*WebhookApi* | [**resendEvent**](docs/Api/WebhookApi.md#resendevent) | **POST** /webhook/webhooks/{webhookOid}/reflow/{eventName} | Resend events to the webhook endpoint.
*WebhookApi* | [**updateWebhook**](docs/Api/WebhookApi.md#updatewebhook) | **PUT** /webhook/webhooks/{webhookOid} | Update a webhook
*WorkflowApi* | [**getWorkflowAgentWebsocketAuthorization**](docs/Api/WorkflowApi.md#getworkflowagentwebsocketauthorization) | **PUT** /workflow/agent/auth | Get agent websocket authorization
*WorkflowApi* | [**getWorkflowAssignmentGroups**](docs/Api/WorkflowApi.md#getworkflowassignmentgroups) | **GET** /workflow/assignment_groups | Retrieve a list of groups that workflow tasks can be assigned to
*WorkflowApi* | [**getWorkflowAssignmentUsers**](docs/Api/WorkflowApi.md#getworkflowassignmentusers) | **GET** /workflow/assignment_users | Retrieve a list of users that workflow tasks can be assigned to
*WorkflowApi* | [**getWorkflowMe**](docs/Api/WorkflowApi.md#getworkflowme) | **GET** /workflow/me | Retrieve a user object for myself
*WorkflowApi* | [**getWorkflowTask**](docs/Api/WorkflowApi.md#getworkflowtask) | **GET** /workflow/tasks/{task_uuid} | Retrieve a workflow task
*WorkflowApi* | [**getWorkflowTaskAttachmentUploadUrl**](docs/Api/WorkflowApi.md#getworkflowtaskattachmentuploadurl) | **GET** /workflow/tasks/attachments/{extension} | Get a presigned workflow task attachment upload URL
*WorkflowApi* | [**getWorkflowTaskByObjectType**](docs/Api/WorkflowApi.md#getworkflowtaskbyobjecttype) | **GET** /workflow/tasks/by/{object_type}/{object_id} | Retrieve a workflow task by object type and id
*WorkflowApi* | [**getWorkflowTaskOpenCount**](docs/Api/WorkflowApi.md#getworkflowtaskopencount) | **GET** /workflow/tasks/open_count | Retrieve workflow task open count
*WorkflowApi* | [**getWorkflowTaskTags**](docs/Api/WorkflowApi.md#getworkflowtasktags) | **GET** /workflow/tasks/tags | Get a list of existing workflow task tags
*WorkflowApi* | [**getWorkflowTasks**](docs/Api/WorkflowApi.md#getworkflowtasks) | **POST** /workflow/tasks/search | Search workflow tasks
*WorkflowApi* | [**insertWorkflowTask**](docs/Api/WorkflowApi.md#insertworkflowtask) | **POST** /workflow/tasks | Insert a workflow task
*WorkflowApi* | [**updateWorkflowTask**](docs/Api/WorkflowApi.md#updateworkflowtask) | **PUT** /workflow/tasks/{task_uuid} | Update a workflow task

## Models

- [AccountsReceivableRetryConfig](docs/Model/AccountsReceivableRetryConfig.md)
- [AccountsReceivableRetryConfigResponse](docs/Model/AccountsReceivableRetryConfigResponse.md)
- [AccountsReceivableRetryDayActivity](docs/Model/AccountsReceivableRetryDayActivity.md)
- [AccountsReceivableRetryStatAccount](docs/Model/AccountsReceivableRetryStatAccount.md)
- [AccountsReceivableRetryStatMetrics](docs/Model/AccountsReceivableRetryStatMetrics.md)
- [AccountsReceivableRetryStatRevenue](docs/Model/AccountsReceivableRetryStatRevenue.md)
- [AccountsReceivableRetryStatsResponse](docs/Model/AccountsReceivableRetryStatsResponse.md)
- [AccountsReceivableRetryTransactionReject](docs/Model/AccountsReceivableRetryTransactionReject.md)
- [Activity](docs/Model/Activity.md)
- [AddLibraryItemRequest](docs/Model/AddLibraryItemRequest.md)
- [AdjustInternalCertificateRequest](docs/Model/AdjustInternalCertificateRequest.md)
- [AdjustInternalCertificateResponse](docs/Model/AdjustInternalCertificateResponse.md)
- [AdjustLoyaltyPointsRequest](docs/Model/AdjustLoyaltyPointsRequest.md)
- [AdjustLoyaltyPointsResponse](docs/Model/AdjustLoyaltyPointsResponse.md)
- [Affiliate](docs/Model/Affiliate.md)
- [AffiliateAttribute](docs/Model/AffiliateAttribute.md)
- [AffiliateClick](docs/Model/AffiliateClick.md)
- [AffiliateClickQuery](docs/Model/AffiliateClickQuery.md)
- [AffiliateClicksResponse](docs/Model/AffiliateClicksResponse.md)
- [AffiliateLedger](docs/Model/AffiliateLedger.md)
- [AffiliateLedgerQuery](docs/Model/AffiliateLedgerQuery.md)
- [AffiliateLedgersResponse](docs/Model/AffiliateLedgersResponse.md)
- [AffiliateLink](docs/Model/AffiliateLink.md)
- [AffiliateMarketingStrategy](docs/Model/AffiliateMarketingStrategy.md)
- [AffiliateQuery](docs/Model/AffiliateQuery.md)
- [AffiliateResponse](docs/Model/AffiliateResponse.md)
- [AffiliateTierRelationship](docs/Model/AffiliateTierRelationship.md)
- [AffiliatesResponse](docs/Model/AffiliatesResponse.md)
- [AgentSummary](docs/Model/AgentSummary.md)
- [AnrokConfig](docs/Model/AnrokConfig.md)
- [ApiUserApplicationProfile](docs/Model/ApiUserApplicationProfile.md)
- [ApplyLibraryItemRequest](docs/Model/ApplyLibraryItemRequest.md)
- [ApplyLibraryItemResponse](docs/Model/ApplyLibraryItemResponse.md)
- [AutoOrder](docs/Model/AutoOrder.md)
- [AutoOrderAddonItem](docs/Model/AutoOrderAddonItem.md)
- [AutoOrderAddonItemOption](docs/Model/AutoOrderAddonItemOption.md)
- [AutoOrderAddonItemsUpdateRequest](docs/Model/AutoOrderAddonItemsUpdateRequest.md)
- [AutoOrderCancelReason](docs/Model/AutoOrderCancelReason.md)
- [AutoOrderCancelReasonsResponse](docs/Model/AutoOrderCancelReasonsResponse.md)
- [AutoOrderConsolidate](docs/Model/AutoOrderConsolidate.md)
- [AutoOrderEmail](docs/Model/AutoOrderEmail.md)
- [AutoOrderEmailsResponse](docs/Model/AutoOrderEmailsResponse.md)
- [AutoOrderItem](docs/Model/AutoOrderItem.md)
- [AutoOrderItemCancelRequest](docs/Model/AutoOrderItemCancelRequest.md)
- [AutoOrderItemFrequencyUpdateRequest](docs/Model/AutoOrderItemFrequencyUpdateRequest.md)
- [AutoOrderItemFutureSchedule](docs/Model/AutoOrderItemFutureSchedule.md)
- [AutoOrderItemOption](docs/Model/AutoOrderItemOption.md)
- [AutoOrderItemSimpleSchedule](docs/Model/AutoOrderItemSimpleSchedule.md)
- [AutoOrderLog](docs/Model/AutoOrderLog.md)
- [AutoOrderManagement](docs/Model/AutoOrderManagement.md)
- [AutoOrderPaymentUpdateRequest](docs/Model/AutoOrderPaymentUpdateRequest.md)
- [AutoOrderPropertiesUpdateRequest](docs/Model/AutoOrderPropertiesUpdateRequest.md)
- [AutoOrderProperty](docs/Model/AutoOrderProperty.md)
- [AutoOrderQuery](docs/Model/AutoOrderQuery.md)
- [AutoOrderQueryBatch](docs/Model/AutoOrderQueryBatch.md)
- [AutoOrderRebillResponse](docs/Model/AutoOrderRebillResponse.md)
- [AutoOrderResponse](docs/Model/AutoOrderResponse.md)
- [AutoOrdersRequest](docs/Model/AutoOrdersRequest.md)
- [AutoOrdersResponse](docs/Model/AutoOrdersResponse.md)
- [AvalaraConfig](docs/Model/AvalaraConfig.md)
- [BaseResponse](docs/Model/BaseResponse.md)
- [Browser](docs/Model/Browser.md)
- [BrowserDevice](docs/Model/BrowserDevice.md)
- [BrowserOS](docs/Model/BrowserOS.md)
- [BrowserUserAgent](docs/Model/BrowserUserAgent.md)
- [BulkJob](docs/Model/BulkJob.md)
- [BulkJobRequest](docs/Model/BulkJobRequest.md)
- [BulkJobResponse](docs/Model/BulkJobResponse.md)
- [BulkJobsResponse](docs/Model/BulkJobsResponse.md)
- [BulkRecord](docs/Model/BulkRecord.md)
- [BulkRecordsResponse](docs/Model/BulkRecordsResponse.md)
- [BulkUploadUrlResponse](docs/Model/BulkUploadUrlResponse.md)
- [Cart](docs/Model/Cart.md)
- [CartAffiliate](docs/Model/CartAffiliate.md)
- [CartAffirmCheckoutResponse](docs/Model/CartAffirmCheckoutResponse.md)
- [CartBilling](docs/Model/CartBilling.md)
- [CartBuysafe](docs/Model/CartBuysafe.md)
- [CartCheckout](docs/Model/CartCheckout.md)
- [CartCoupon](docs/Model/CartCoupon.md)
- [CartCurrencyConversion](docs/Model/CartCurrencyConversion.md)
- [CartCustomerProfile](docs/Model/CartCustomerProfile.md)
- [CartCustomerProfileAddress](docs/Model/CartCustomerProfileAddress.md)
- [CartCustomerProfileCreditCard](docs/Model/CartCustomerProfileCreditCard.md)
- [CartFinalizeOrderRequest](docs/Model/CartFinalizeOrderRequest.md)
- [CartFinalizeOrderRequestOptions](docs/Model/CartFinalizeOrderRequestOptions.md)
- [CartFinalizeOrderResponse](docs/Model/CartFinalizeOrderResponse.md)
- [CartGift](docs/Model/CartGift.md)
- [CartGiftCertificate](docs/Model/CartGiftCertificate.md)
- [CartItem](docs/Model/CartItem.md)
- [CartItemAttribute](docs/Model/CartItemAttribute.md)
- [CartItemMultimedia](docs/Model/CartItemMultimedia.md)
- [CartItemMultimediaThumbnail](docs/Model/CartItemMultimediaThumbnail.md)
- [CartItemOption](docs/Model/CartItemOption.md)
- [CartItemOptionValue](docs/Model/CartItemOptionValue.md)
- [CartItemPhysical](docs/Model/CartItemPhysical.md)
- [CartItemProperty](docs/Model/CartItemProperty.md)
- [CartItemVariationSelection](docs/Model/CartItemVariationSelection.md)
- [CartKitComponentOption](docs/Model/CartKitComponentOption.md)
- [CartMarketing](docs/Model/CartMarketing.md)
- [CartPayment](docs/Model/CartPayment.md)
- [CartPaymentAffirm](docs/Model/CartPaymentAffirm.md)
- [CartPaymentAmazon](docs/Model/CartPaymentAmazon.md)
- [CartPaymentCheck](docs/Model/CartPaymentCheck.md)
- [CartPaymentCreditCard](docs/Model/CartPaymentCreditCard.md)
- [CartPaymentHealthBenefitCard](docs/Model/CartPaymentHealthBenefitCard.md)
- [CartPaymentPurchaseOrder](docs/Model/CartPaymentPurchaseOrder.md)
- [CartProfileLoginRequest](docs/Model/CartProfileLoginRequest.md)
- [CartProfileLoginResponse](docs/Model/CartProfileLoginResponse.md)
- [CartProfileRegisterRequest](docs/Model/CartProfileRegisterRequest.md)
- [CartProfileRegisterResponse](docs/Model/CartProfileRegisterResponse.md)
- [CartProperty](docs/Model/CartProperty.md)
- [CartResponse](docs/Model/CartResponse.md)
- [CartSettings](docs/Model/CartSettings.md)
- [CartSettingsBilling](docs/Model/CartSettingsBilling.md)
- [CartSettingsGift](docs/Model/CartSettingsGift.md)
- [CartSettingsGiftWrap](docs/Model/CartSettingsGiftWrap.md)
- [CartSettingsPayment](docs/Model/CartSettingsPayment.md)
- [CartSettingsPaymentAmazon](docs/Model/CartSettingsPaymentAmazon.md)
- [CartSettingsPaymentCreditCard](docs/Model/CartSettingsPaymentCreditCard.md)
- [CartSettingsPaymentPayPal](docs/Model/CartSettingsPaymentPayPal.md)
- [CartSettingsProvince](docs/Model/CartSettingsProvince.md)
- [CartSettingsShipping](docs/Model/CartSettingsShipping.md)
- [CartSettingsShippingCalendar](docs/Model/CartSettingsShippingCalendar.md)
- [CartSettingsShippingEstimate](docs/Model/CartSettingsShippingEstimate.md)
- [CartSettingsTaxes](docs/Model/CartSettingsTaxes.md)
- [CartSettingsTerms](docs/Model/CartSettingsTerms.md)
- [CartShipping](docs/Model/CartShipping.md)
- [CartSummary](docs/Model/CartSummary.md)
- [CartTaxes](docs/Model/CartTaxes.md)
- [CartUpsellAfter](docs/Model/CartUpsellAfter.md)
- [CartUtm](docs/Model/CartUtm.md)
- [CartValidationRequest](docs/Model/CartValidationRequest.md)
- [CartValidationResponse](docs/Model/CartValidationResponse.md)
- [ChanelPartnerReasonCodesResponse](docs/Model/ChanelPartnerReasonCodesResponse.md)
- [ChannelPartner](docs/Model/ChannelPartner.md)
- [ChannelPartnerCancelResponse](docs/Model/ChannelPartnerCancelResponse.md)
- [ChannelPartnerEstimateShippingResponse](docs/Model/ChannelPartnerEstimateShippingResponse.md)
- [ChannelPartnerEstimateTaxResponse](docs/Model/ChannelPartnerEstimateTaxResponse.md)
- [ChannelPartnerImportResponse](docs/Model/ChannelPartnerImportResponse.md)
- [ChannelPartnerOrder](docs/Model/ChannelPartnerOrder.md)
- [ChannelPartnerOrderItem](docs/Model/ChannelPartnerOrderItem.md)
- [ChannelPartnerOrderItemOption](docs/Model/ChannelPartnerOrderItemOption.md)
- [ChannelPartnerOrderItemProperty](docs/Model/ChannelPartnerOrderItemProperty.md)
- [ChannelPartnerOrderTransaction](docs/Model/ChannelPartnerOrderTransaction.md)
- [ChannelPartnerOrderTransactionDetail](docs/Model/ChannelPartnerOrderTransactionDetail.md)
- [ChannelPartnerShipToPreference](docs/Model/ChannelPartnerShipToPreference.md)
- [ChannelPartnerShipToPreferenceResponse](docs/Model/ChannelPartnerShipToPreferenceResponse.md)
- [ChannelPartnerShipToPreferencesResponse](docs/Model/ChannelPartnerShipToPreferencesResponse.md)
- [ChannelPartnerShippingEstimate](docs/Model/ChannelPartnerShippingEstimate.md)
- [ChannelPartnersResponse](docs/Model/ChannelPartnersResponse.md)
- [CheckoutAllowedCountriesResponse](docs/Model/CheckoutAllowedCountriesResponse.md)
- [CheckoutHandoffRequest](docs/Model/CheckoutHandoffRequest.md)
- [CheckoutHandoffResponse](docs/Model/CheckoutHandoffResponse.md)
- [CheckoutSetupBrowserKeyRequest](docs/Model/CheckoutSetupBrowserKeyRequest.md)
- [CheckoutSetupBrowserKeyResponse](docs/Model/CheckoutSetupBrowserKeyResponse.md)
- [CheckoutStateProvinceResponse](docs/Model/CheckoutStateProvinceResponse.md)
- [CityStateZip](docs/Model/CityStateZip.md)
- [Conversation](docs/Model/Conversation.md)
- [ConversationAgentAuth](docs/Model/ConversationAgentAuth.md)
- [ConversationAgentAuthMerchant](docs/Model/ConversationAgentAuthMerchant.md)
- [ConversationAgentAuthResponse](docs/Model/ConversationAgentAuthResponse.md)
- [ConversationAgentCallEvent](docs/Model/ConversationAgentCallEvent.md)
- [ConversationAgentChatEvent](docs/Model/ConversationAgentChatEvent.md)
- [ConversationAgentProfile](docs/Model/ConversationAgentProfile.md)
- [ConversationAgentProfileResponse](docs/Model/ConversationAgentProfileResponse.md)
- [ConversationAgentProfilesResponse](docs/Model/ConversationAgentProfilesResponse.md)
- [ConversationAgentStatusConfig](docs/Model/ConversationAgentStatusConfig.md)
- [ConversationAgentStatusConfigResponse](docs/Model/ConversationAgentStatusConfigResponse.md)
- [ConversationAgentStatusConfigsResponse](docs/Model/ConversationAgentStatusConfigsResponse.md)
- [ConversationAgentStatusEvent](docs/Model/ConversationAgentStatusEvent.md)
- [ConversationAgentStatusHeatmapRequest](docs/Model/ConversationAgentStatusHeatmapRequest.md)
- [ConversationAgentStatusHeatmapResponse](docs/Model/ConversationAgentStatusHeatmapResponse.md)
- [ConversationAgentStatusHistorySearchRequest](docs/Model/ConversationAgentStatusHistorySearchRequest.md)
- [ConversationAgentStatusHistorySearchResponse](docs/Model/ConversationAgentStatusHistorySearchResponse.md)
- [ConversationAgentStatusRollup](docs/Model/ConversationAgentStatusRollup.md)
- [ConversationAgentStatusRollupSearchRequest](docs/Model/ConversationAgentStatusRollupSearchRequest.md)
- [ConversationAgentStatusRollupSearchResponse](docs/Model/ConversationAgentStatusRollupSearchResponse.md)
- [ConversationAgentStatusSummaryResponse](docs/Model/ConversationAgentStatusSummaryResponse.md)
- [ConversationAgentStatusTimelineResponse](docs/Model/ConversationAgentStatusTimelineResponse.md)
- [ConversationAgentTestSessionJoinRequest](docs/Model/ConversationAgentTestSessionJoinRequest.md)
- [ConversationAgentTestSessionRequest](docs/Model/ConversationAgentTestSessionRequest.md)
- [ConversationAgentTestSessionResponse](docs/Model/ConversationAgentTestSessionResponse.md)
- [ConversationAutocompleteRequest](docs/Model/ConversationAutocompleteRequest.md)
- [ConversationAutocompleteResponse](docs/Model/ConversationAutocompleteResponse.md)
- [ConversationAutocompleteValue](docs/Model/ConversationAutocompleteValue.md)
- [ConversationCannedMessage](docs/Model/ConversationCannedMessage.md)
- [ConversationCannedMessageResponse](docs/Model/ConversationCannedMessageResponse.md)
- [ConversationCannedMessagesResponse](docs/Model/ConversationCannedMessagesResponse.md)
- [ConversationCannedMessagesSearch](docs/Model/ConversationCannedMessagesSearch.md)
- [ConversationCustomerAuth](docs/Model/ConversationCustomerAuth.md)
- [ConversationDeleteKnowledgeBaseDocumentResponse](docs/Model/ConversationDeleteKnowledgeBaseDocumentResponse.md)
- [ConversationDepartment](docs/Model/ConversationDepartment.md)
- [ConversationDepartmentMember](docs/Model/ConversationDepartmentMember.md)
- [ConversationDepartmentMembersResponse](docs/Model/ConversationDepartmentMembersResponse.md)
- [ConversationDepartmentResponse](docs/Model/ConversationDepartmentResponse.md)
- [ConversationDepartmentsResponse](docs/Model/ConversationDepartmentsResponse.md)
- [ConversationEmbedPbxAuthResponse](docs/Model/ConversationEmbedPbxAuthResponse.md)
- [ConversationEngagement](docs/Model/ConversationEngagement.md)
- [ConversationEngagementEquation](docs/Model/ConversationEngagementEquation.md)
- [ConversationEngagementEquationFunction](docs/Model/ConversationEngagementEquationFunction.md)
- [ConversationEngagementEquationGroup](docs/Model/ConversationEngagementEquationGroup.md)
- [ConversationEngagementResponse](docs/Model/ConversationEngagementResponse.md)
- [ConversationEngagementsResponse](docs/Model/ConversationEngagementsResponse.md)
- [ConversationEventAddCoupon](docs/Model/ConversationEventAddCoupon.md)
- [ConversationEventAddItem](docs/Model/ConversationEventAddItem.md)
- [ConversationEventQueuePosition](docs/Model/ConversationEventQueuePosition.md)
- [ConversationEventRRWeb](docs/Model/ConversationEventRRWeb.md)
- [ConversationEventReadMessage](docs/Model/ConversationEventReadMessage.md)
- [ConversationEventTyping](docs/Model/ConversationEventTyping.md)
- [ConversationEventWebchatContext](docs/Model/ConversationEventWebchatContext.md)
- [ConversationInsertKnowledgeBaseDocumentRequest](docs/Model/ConversationInsertKnowledgeBaseDocumentRequest.md)
- [ConversationInsertKnowledgeBaseDocumentResponse](docs/Model/ConversationInsertKnowledgeBaseDocumentResponse.md)
- [ConversationJoinRequest](docs/Model/ConversationJoinRequest.md)
- [ConversationKnowledgeBaseDocument](docs/Model/ConversationKnowledgeBaseDocument.md)
- [ConversationKnowledgeBaseDocumentUploadUrl](docs/Model/ConversationKnowledgeBaseDocumentUploadUrl.md)
- [ConversationKnowledgeBaseDocumentUploadUrlResponse](docs/Model/ConversationKnowledgeBaseDocumentUploadUrlResponse.md)
- [ConversationKnowledgeBaseDocumentsResponse](docs/Model/ConversationKnowledgeBaseDocumentsResponse.md)
- [ConversationLocationCountry](docs/Model/ConversationLocationCountry.md)
- [ConversationLocationStateProvince](docs/Model/ConversationLocationStateProvince.md)
- [ConversationLocationsResponse](docs/Model/ConversationLocationsResponse.md)
- [ConversationMcpServer](docs/Model/ConversationMcpServer.md)
- [ConversationMcpServerResponse](docs/Model/ConversationMcpServerResponse.md)
- [ConversationMcpServerToolsResponse](docs/Model/ConversationMcpServerToolsResponse.md)
- [ConversationMcpServersResponse](docs/Model/ConversationMcpServersResponse.md)
- [ConversationMessage](docs/Model/ConversationMessage.md)
- [ConversationMessageTranslation](docs/Model/ConversationMessageTranslation.md)
- [ConversationMessageTransportStatus](docs/Model/ConversationMessageTransportStatus.md)
- [ConversationMessagesResponse](docs/Model/ConversationMessagesResponse.md)
- [ConversationMultimediaUploadUrl](docs/Model/ConversationMultimediaUploadUrl.md)
- [ConversationMultimediaUploadUrlResponse](docs/Model/ConversationMultimediaUploadUrlResponse.md)
- [ConversationParticipant](docs/Model/ConversationParticipant.md)
- [ConversationPbxAddress](docs/Model/ConversationPbxAddress.md)
- [ConversationPbxAddressResponse](docs/Model/ConversationPbxAddressResponse.md)
- [ConversationPbxAddressesResponse](docs/Model/ConversationPbxAddressesResponse.md)
- [ConversationPbxAgent](docs/Model/ConversationPbxAgent.md)
- [ConversationPbxAgentResponse](docs/Model/ConversationPbxAgentResponse.md)
- [ConversationPbxAgentsResponse](docs/Model/ConversationPbxAgentsResponse.md)
- [ConversationPbxAudio](docs/Model/ConversationPbxAudio.md)
- [ConversationPbxAudioResponse](docs/Model/ConversationPbxAudioResponse.md)
- [ConversationPbxAudioUploadUrl](docs/Model/ConversationPbxAudioUploadUrl.md)
- [ConversationPbxAudioUploadUrlResponse](docs/Model/ConversationPbxAudioUploadUrlResponse.md)
- [ConversationPbxAudioUsageResponse](docs/Model/ConversationPbxAudioUsageResponse.md)
- [ConversationPbxAudiosResponse](docs/Model/ConversationPbxAudiosResponse.md)
- [ConversationPbxAvailablePhoneNumber](docs/Model/ConversationPbxAvailablePhoneNumber.md)
- [ConversationPbxAvailablePhoneNumbersResponse](docs/Model/ConversationPbxAvailablePhoneNumbersResponse.md)
- [ConversationPbxCall](docs/Model/ConversationPbxCall.md)
- [ConversationPbxCallAgent](docs/Model/ConversationPbxCallAgent.md)
- [ConversationPbxCallAiCost](docs/Model/ConversationPbxCallAiCost.md)
- [ConversationPbxCallAiEngagement](docs/Model/ConversationPbxCallAiEngagement.md)
- [ConversationPbxCallAiSummary](docs/Model/ConversationPbxCallAiSummary.md)
- [ConversationPbxCallAiToolCall](docs/Model/ConversationPbxCallAiToolCall.md)
- [ConversationPbxCallAiWhisper](docs/Model/ConversationPbxCallAiWhisper.md)
- [ConversationPbxCallCaller](docs/Model/ConversationPbxCallCaller.md)
- [ConversationPbxCallFinancial](docs/Model/ConversationPbxCallFinancial.md)
- [ConversationPbxCallHold](docs/Model/ConversationPbxCallHold.md)
- [ConversationPbxCallQueue](docs/Model/ConversationPbxCallQueue.md)
- [ConversationPbxCallRecording](docs/Model/ConversationPbxCallRecording.md)
- [ConversationPbxCallResponse](docs/Model/ConversationPbxCallResponse.md)
- [ConversationPbxCallRouting](docs/Model/ConversationPbxCallRouting.md)
- [ConversationPbxCallSearchRequest](docs/Model/ConversationPbxCallSearchRequest.md)
- [ConversationPbxCallSearchResponse](docs/Model/ConversationPbxCallSearchResponse.md)
- [ConversationPbxCallTimeline](docs/Model/ConversationPbxCallTimeline.md)
- [ConversationPbxCallTranscript](docs/Model/ConversationPbxCallTranscript.md)
- [ConversationPbxCallTranscriptSegment](docs/Model/ConversationPbxCallTranscriptSegment.md)
- [ConversationPbxCallTransfer](docs/Model/ConversationPbxCallTransfer.md)
- [ConversationPbxCallUpdateRequest](docs/Model/ConversationPbxCallUpdateRequest.md)
- [ConversationPbxClassOfService](docs/Model/ConversationPbxClassOfService.md)
- [ConversationPbxClassOfServiceResponse](docs/Model/ConversationPbxClassOfServiceResponse.md)
- [ConversationPbxClassOfServicesResponse](docs/Model/ConversationPbxClassOfServicesResponse.md)
- [ConversationPbxCosAuditLog](docs/Model/ConversationPbxCosAuditLog.md)
- [ConversationPbxCosAuditLogsResponse](docs/Model/ConversationPbxCosAuditLogsResponse.md)
- [ConversationPbxCustomerSnapshotRequest](docs/Model/ConversationPbxCustomerSnapshotRequest.md)
- [ConversationPbxCustomerSnapshotResponse](docs/Model/ConversationPbxCustomerSnapshotResponse.md)
- [ConversationPbxDefaultTimezoneResponse](docs/Model/ConversationPbxDefaultTimezoneResponse.md)
- [ConversationPbxDefaultTimezoneUpdateRequest](docs/Model/ConversationPbxDefaultTimezoneUpdateRequest.md)
- [ConversationPbxHardwarePhone](docs/Model/ConversationPbxHardwarePhone.md)
- [ConversationPbxHardwarePhoneResponse](docs/Model/ConversationPbxHardwarePhoneResponse.md)
- [ConversationPbxHardwarePhonesResponse](docs/Model/ConversationPbxHardwarePhonesResponse.md)
- [ConversationPbxMenu](docs/Model/ConversationPbxMenu.md)
- [ConversationPbxMenuMapping](docs/Model/ConversationPbxMenuMapping.md)
- [ConversationPbxMenuResponse](docs/Model/ConversationPbxMenuResponse.md)
- [ConversationPbxMenusResponse](docs/Model/ConversationPbxMenusResponse.md)
- [ConversationPbxPayConnector](docs/Model/ConversationPbxPayConnector.md)
- [ConversationPbxPayConnectorsResponse](docs/Model/ConversationPbxPayConnectorsResponse.md)
- [ConversationPbxPhoneManufacturer](docs/Model/ConversationPbxPhoneManufacturer.md)
- [ConversationPbxPhoneManufacturersResponse](docs/Model/ConversationPbxPhoneManufacturersResponse.md)
- [ConversationPbxPhoneModel](docs/Model/ConversationPbxPhoneModel.md)
- [ConversationPbxPhoneNumber](docs/Model/ConversationPbxPhoneNumber.md)
- [ConversationPbxPhoneNumberPurchaseRequest](docs/Model/ConversationPbxPhoneNumberPurchaseRequest.md)
- [ConversationPbxPhoneNumberResponse](docs/Model/ConversationPbxPhoneNumberResponse.md)
- [ConversationPbxPhoneNumbersResponse](docs/Model/ConversationPbxPhoneNumbersResponse.md)
- [ConversationPbxQueue](docs/Model/ConversationPbxQueue.md)
- [ConversationPbxQueueMembers](docs/Model/ConversationPbxQueueMembers.md)
- [ConversationPbxQueueResponse](docs/Model/ConversationPbxQueueResponse.md)
- [ConversationPbxQueuesResponse](docs/Model/ConversationPbxQueuesResponse.md)
- [ConversationPbxTimeBased](docs/Model/ConversationPbxTimeBased.md)
- [ConversationPbxTimeBasedMapping](docs/Model/ConversationPbxTimeBasedMapping.md)
- [ConversationPbxTimeBasedMappingConfig](docs/Model/ConversationPbxTimeBasedMappingConfig.md)
- [ConversationPbxTimeBasedResponse](docs/Model/ConversationPbxTimeBasedResponse.md)
- [ConversationPbxTimeBasedsResponse](docs/Model/ConversationPbxTimeBasedsResponse.md)
- [ConversationPbxTimeRange](docs/Model/ConversationPbxTimeRange.md)
- [ConversationPbxTimeRangeConfig](docs/Model/ConversationPbxTimeRangeConfig.md)
- [ConversationPbxTimeRangeResponse](docs/Model/ConversationPbxTimeRangeResponse.md)
- [ConversationPbxTimeRangesResponse](docs/Model/ConversationPbxTimeRangesResponse.md)
- [ConversationPbxVoicemailCapabilitiesResponse](docs/Model/ConversationPbxVoicemailCapabilitiesResponse.md)
- [ConversationPbxVoicemailMailbox](docs/Model/ConversationPbxVoicemailMailbox.md)
- [ConversationPbxVoicemailMailboxResponse](docs/Model/ConversationPbxVoicemailMailboxResponse.md)
- [ConversationPbxVoicemailMailboxesResponse](docs/Model/ConversationPbxVoicemailMailboxesResponse.md)
- [ConversationPbxVoicemailMessage](docs/Model/ConversationPbxVoicemailMessage.md)
- [ConversationPbxVoicemailMessageResponse](docs/Model/ConversationPbxVoicemailMessageResponse.md)
- [ConversationPbxVoicemailMessageSummariesResponse](docs/Model/ConversationPbxVoicemailMessageSummariesResponse.md)
- [ConversationPbxVoicemailMessageSummary](docs/Model/ConversationPbxVoicemailMessageSummary.md)
- [ConversationPermissions](docs/Model/ConversationPermissions.md)
- [ConversationPermissionsResponse](docs/Model/ConversationPermissionsResponse.md)
- [ConversationResponse](docs/Model/ConversationResponse.md)
- [ConversationSearchRequest](docs/Model/ConversationSearchRequest.md)
- [ConversationSearchResponse](docs/Model/ConversationSearchResponse.md)
- [ConversationSentiment](docs/Model/ConversationSentiment.md)
- [ConversationStartRequest](docs/Model/ConversationStartRequest.md)
- [ConversationStartResponse](docs/Model/ConversationStartResponse.md)
- [ConversationSummary](docs/Model/ConversationSummary.md)
- [ConversationTwilioAccount](docs/Model/ConversationTwilioAccount.md)
- [ConversationVirtualAgentBudget](docs/Model/ConversationVirtualAgentBudget.md)
- [ConversationVirtualAgentBudgetResponse](docs/Model/ConversationVirtualAgentBudgetResponse.md)
- [ConversationVirtualAgentCapabilities](docs/Model/ConversationVirtualAgentCapabilities.md)
- [ConversationVirtualAgentCapabilitiesResponse](docs/Model/ConversationVirtualAgentCapabilitiesResponse.md)
- [ConversationVirtualAgentCapabilityCustomCollection](docs/Model/ConversationVirtualAgentCapabilityCustomCollection.md)
- [ConversationVirtualAgentCapabilityZohoDeskDepartment](docs/Model/ConversationVirtualAgentCapabilityZohoDeskDepartment.md)
- [ConversationWebchatContext](docs/Model/ConversationWebchatContext.md)
- [ConversationWebchatQueueStatus](docs/Model/ConversationWebchatQueueStatus.md)
- [ConversationWebchatQueueStatusAgent](docs/Model/ConversationWebchatQueueStatusAgent.md)
- [ConversationWebchatQueueStatusQueueEntry](docs/Model/ConversationWebchatQueueStatusQueueEntry.md)
- [ConversationWebchatQueueStatusUpdateRequest](docs/Model/ConversationWebchatQueueStatusUpdateRequest.md)
- [ConversationWebchatQueueStatusesResponse](docs/Model/ConversationWebchatQueueStatusesResponse.md)
- [ConversationWebsocketMessage](docs/Model/ConversationWebsocketMessage.md)
- [ConversationsResponse](docs/Model/ConversationsResponse.md)
- [CountriesResponse](docs/Model/CountriesResponse.md)
- [Country](docs/Model/Country.md)
- [Coupon](docs/Model/Coupon.md)
- [CouponAmountOffItems](docs/Model/CouponAmountOffItems.md)
- [CouponAmountOffItemsAndFreeShipping](docs/Model/CouponAmountOffItemsAndFreeShipping.md)
- [CouponAmountOffShipping](docs/Model/CouponAmountOffShipping.md)
- [CouponAmountOffShippingWithItemsPurchase](docs/Model/CouponAmountOffShippingWithItemsPurchase.md)
- [CouponAmountOffSubtotal](docs/Model/CouponAmountOffSubtotal.md)
- [CouponAmountOffSubtotalAndShipping](docs/Model/CouponAmountOffSubtotalAndShipping.md)
- [CouponAmountOffSubtotalFreeShippingWithPurchase](docs/Model/CouponAmountOffSubtotalFreeShippingWithPurchase.md)
- [CouponAmountOffSubtotalWithBlockPurchase](docs/Model/CouponAmountOffSubtotalWithBlockPurchase.md)
- [CouponAmountOffSubtotalWithItemsPurchase](docs/Model/CouponAmountOffSubtotalWithItemsPurchase.md)
- [CouponAmountOffSubtotalWithPurchase](docs/Model/CouponAmountOffSubtotalWithPurchase.md)
- [CouponAmountShippingWithSubtotal](docs/Model/CouponAmountShippingWithSubtotal.md)
- [CouponAutoApplyCondition](docs/Model/CouponAutoApplyCondition.md)
- [CouponAutoApplyConditions](docs/Model/CouponAutoApplyConditions.md)
- [CouponAutomaticallyApplyCouponCodes](docs/Model/CouponAutomaticallyApplyCouponCodes.md)
- [CouponBuyOneGetOneLimit](docs/Model/CouponBuyOneGetOneLimit.md)
- [CouponCodesRequest](docs/Model/CouponCodesRequest.md)
- [CouponCodesResponse](docs/Model/CouponCodesResponse.md)
- [CouponDeletesRequest](docs/Model/CouponDeletesRequest.md)
- [CouponDiscountItemWithItemPurchase](docs/Model/CouponDiscountItemWithItemPurchase.md)
- [CouponDiscountItems](docs/Model/CouponDiscountItems.md)
- [CouponEditorValues](docs/Model/CouponEditorValues.md)
- [CouponExistsResponse](docs/Model/CouponExistsResponse.md)
- [CouponFreeItemAndShippingWithSubtotal](docs/Model/CouponFreeItemAndShippingWithSubtotal.md)
- [CouponFreeItemWithItemPurchase](docs/Model/CouponFreeItemWithItemPurchase.md)
- [CouponFreeItemWithItemPurchaseAndFreeShipping](docs/Model/CouponFreeItemWithItemPurchaseAndFreeShipping.md)
- [CouponFreeItemWithSubtotal](docs/Model/CouponFreeItemWithSubtotal.md)
- [CouponFreeItemsWithItemPurchase](docs/Model/CouponFreeItemsWithItemPurchase.md)
- [CouponFreeItemsWithMixMatchPurchase](docs/Model/CouponFreeItemsWithMixMatchPurchase.md)
- [CouponFreeShipping](docs/Model/CouponFreeShipping.md)
- [CouponFreeShippingSpecificItems](docs/Model/CouponFreeShippingSpecificItems.md)
- [CouponFreeShippingWithItemsPurchase](docs/Model/CouponFreeShippingWithItemsPurchase.md)
- [CouponFreeShippingWithSubtotal](docs/Model/CouponFreeShippingWithSubtotal.md)
- [CouponItemSearchResult](docs/Model/CouponItemSearchResult.md)
- [CouponItemSearchResultsResponse](docs/Model/CouponItemSearchResultsResponse.md)
- [CouponMoreLoyaltyCashback](docs/Model/CouponMoreLoyaltyCashback.md)
- [CouponMoreLoyaltyPoints](docs/Model/CouponMoreLoyaltyPoints.md)
- [CouponMultipleAmountsOffItems](docs/Model/CouponMultipleAmountsOffItems.md)
- [CouponNoDiscount](docs/Model/CouponNoDiscount.md)
- [CouponPercentMoreLoyaltyCashback](docs/Model/CouponPercentMoreLoyaltyCashback.md)
- [CouponPercentMoreLoyaltyPoints](docs/Model/CouponPercentMoreLoyaltyPoints.md)
- [CouponPercentOffItemWithItemsQuantityPurchase](docs/Model/CouponPercentOffItemWithItemsQuantityPurchase.md)
- [CouponPercentOffItems](docs/Model/CouponPercentOffItems.md)
- [CouponPercentOffItemsAndFreeShipping](docs/Model/CouponPercentOffItemsAndFreeShipping.md)
- [CouponPercentOffItemsWithItemsPurchase](docs/Model/CouponPercentOffItemsWithItemsPurchase.md)
- [CouponPercentOffItemsWithMinimumItemAmount](docs/Model/CouponPercentOffItemsWithMinimumItemAmount.md)
- [CouponPercentOffMsrpItems](docs/Model/CouponPercentOffMsrpItems.md)
- [CouponPercentOffRetailPriceItems](docs/Model/CouponPercentOffRetailPriceItems.md)
- [CouponPercentOffShipping](docs/Model/CouponPercentOffShipping.md)
- [CouponPercentOffSubtotal](docs/Model/CouponPercentOffSubtotal.md)
- [CouponPercentOffSubtotalAndFreeShipping](docs/Model/CouponPercentOffSubtotalAndFreeShipping.md)
- [CouponPercentOffSubtotalLimit](docs/Model/CouponPercentOffSubtotalLimit.md)
- [CouponPercentOffSubtotalWithItemsPurchase](docs/Model/CouponPercentOffSubtotalWithItemsPurchase.md)
- [CouponPercentOffSubtotalWithSubtotal](docs/Model/CouponPercentOffSubtotalWithSubtotal.md)
- [CouponQuery](docs/Model/CouponQuery.md)
- [CouponResponse](docs/Model/CouponResponse.md)
- [CouponRestriction](docs/Model/CouponRestriction.md)
- [CouponTierAmount](docs/Model/CouponTierAmount.md)
- [CouponTierItemDiscount](docs/Model/CouponTierItemDiscount.md)
- [CouponTierPercent](docs/Model/CouponTierPercent.md)
- [CouponTierQuantityAmount](docs/Model/CouponTierQuantityAmount.md)
- [CouponTierQuantityPercent](docs/Model/CouponTierQuantityPercent.md)
- [CouponTieredAmountOffItems](docs/Model/CouponTieredAmountOffItems.md)
- [CouponTieredAmountOffSubtotal](docs/Model/CouponTieredAmountOffSubtotal.md)
- [CouponTieredPercentOffItems](docs/Model/CouponTieredPercentOffItems.md)
- [CouponTieredPercentOffShipping](docs/Model/CouponTieredPercentOffShipping.md)
- [CouponTieredPercentOffSubtotal](docs/Model/CouponTieredPercentOffSubtotal.md)
- [CouponTieredPercentOffSubtotalBasedOnMSRP](docs/Model/CouponTieredPercentOffSubtotalBasedOnMSRP.md)
- [CouponType](docs/Model/CouponType.md)
- [CouponsRequest](docs/Model/CouponsRequest.md)
- [CouponsResponse](docs/Model/CouponsResponse.md)
- [Currency](docs/Model/Currency.md)
- [CustomDashboard](docs/Model/CustomDashboard.md)
- [CustomDashboardExecutionParameter](docs/Model/CustomDashboardExecutionParameter.md)
- [CustomDashboardPage](docs/Model/CustomDashboardPage.md)
- [CustomDashboardPageReport](docs/Model/CustomDashboardPageReport.md)
- [CustomDashboardResponse](docs/Model/CustomDashboardResponse.md)
- [CustomDashboardSchedule](docs/Model/CustomDashboardSchedule.md)
- [CustomDashboardScheduleResponse](docs/Model/CustomDashboardScheduleResponse.md)
- [CustomDashboardSchedulesResponse](docs/Model/CustomDashboardSchedulesResponse.md)
- [CustomDashboardsResponse](docs/Model/CustomDashboardsResponse.md)
- [CustomReport](docs/Model/CustomReport.md)
- [CustomReportAccountConfig](docs/Model/CustomReportAccountConfig.md)
- [CustomReportAccountConfigResponse](docs/Model/CustomReportAccountConfigResponse.md)
- [CustomReportAnalysisRequest](docs/Model/CustomReportAnalysisRequest.md)
- [CustomReportAnalysisResponse](docs/Model/CustomReportAnalysisResponse.md)
- [CustomReportChartPngUploadResponse](docs/Model/CustomReportChartPngUploadResponse.md)
- [CustomReportExecutionParameter](docs/Model/CustomReportExecutionParameter.md)
- [CustomReportExecutionRequest](docs/Model/CustomReportExecutionRequest.md)
- [CustomReportExecutionResponse](docs/Model/CustomReportExecutionResponse.md)
- [CustomReportParameter](docs/Model/CustomReportParameter.md)
- [CustomReportParameterOption](docs/Model/CustomReportParameterOption.md)
- [CustomReportQuery](docs/Model/CustomReportQuery.md)
- [CustomReportResponse](docs/Model/CustomReportResponse.md)
- [CustomReportTooltip](docs/Model/CustomReportTooltip.md)
- [CustomReportUsageBreakdown](docs/Model/CustomReportUsageBreakdown.md)
- [CustomReportsExecutionReportData](docs/Model/CustomReportsExecutionReportData.md)
- [CustomReportsExecutionRequest](docs/Model/CustomReportsExecutionRequest.md)
- [CustomReportsExecutionResponse](docs/Model/CustomReportsExecutionResponse.md)
- [CustomReportsResponse](docs/Model/CustomReportsResponse.md)
- [Customer](docs/Model/Customer.md)
- [CustomerActivity](docs/Model/CustomerActivity.md)
- [CustomerAffiliate](docs/Model/CustomerAffiliate.md)
- [CustomerAttachment](docs/Model/CustomerAttachment.md)
- [CustomerBilling](docs/Model/CustomerBilling.md)
- [CustomerCard](docs/Model/CustomerCard.md)
- [CustomerEDI](docs/Model/CustomerEDI.md)
- [CustomerEditorValues](docs/Model/CustomerEditorValues.md)
- [CustomerEmail](docs/Model/CustomerEmail.md)
- [CustomerEmailListChanges](docs/Model/CustomerEmailListChanges.md)
- [CustomerEmailSuppressionRequest](docs/Model/CustomerEmailSuppressionRequest.md)
- [CustomerEmailSuppressionResponse](docs/Model/CustomerEmailSuppressionResponse.md)
- [CustomerEmailSuppressionResult](docs/Model/CustomerEmailSuppressionResult.md)
- [CustomerLoyalty](docs/Model/CustomerLoyalty.md)
- [CustomerLoyaltyLedger](docs/Model/CustomerLoyaltyLedger.md)
- [CustomerLoyaltyRedemption](docs/Model/CustomerLoyaltyRedemption.md)
- [CustomerLoyaltyResponse](docs/Model/CustomerLoyaltyResponse.md)
- [CustomerMagicLinkResponse](docs/Model/CustomerMagicLinkResponse.md)
- [CustomerMergeRequest](docs/Model/CustomerMergeRequest.md)
- [CustomerOrdersSummary](docs/Model/CustomerOrdersSummary.md)
- [CustomerPricingTier](docs/Model/CustomerPricingTier.md)
- [CustomerPrivacy](docs/Model/CustomerPrivacy.md)
- [CustomerProperty](docs/Model/CustomerProperty.md)
- [CustomerQuery](docs/Model/CustomerQuery.md)
- [CustomerQuotesSummary](docs/Model/CustomerQuotesSummary.md)
- [CustomerResponse](docs/Model/CustomerResponse.md)
- [CustomerReviewer](docs/Model/CustomerReviewer.md)
- [CustomerShipping](docs/Model/CustomerShipping.md)
- [CustomerSoftwareEntitlement](docs/Model/CustomerSoftwareEntitlement.md)
- [CustomerStoreCredit](docs/Model/CustomerStoreCredit.md)
- [CustomerStoreCreditAddRequest](docs/Model/CustomerStoreCreditAddRequest.md)
- [CustomerStoreCreditLedgerEntry](docs/Model/CustomerStoreCreditLedgerEntry.md)
- [CustomerStoreCreditResponse](docs/Model/CustomerStoreCreditResponse.md)
- [CustomerTag](docs/Model/CustomerTag.md)
- [CustomerTaxCodes](docs/Model/CustomerTaxCodes.md)
- [CustomerWishListItem](docs/Model/CustomerWishListItem.md)
- [CustomerWishListItemResponse](docs/Model/CustomerWishListItemResponse.md)
- [CustomerWishListItemsResponse](docs/Model/CustomerWishListItemsResponse.md)
- [CustomersResponse](docs/Model/CustomersResponse.md)
- [DataTablesServerSideResponse](docs/Model/DataTablesServerSideResponse.md)
- [Distance](docs/Model/Distance.md)
- [DistributionCenter](docs/Model/DistributionCenter.md)
- [DistributionCentersResponse](docs/Model/DistributionCentersResponse.md)
- [EmailBaseTemplateListResponse](docs/Model/EmailBaseTemplateListResponse.md)
- [EmailCampaign](docs/Model/EmailCampaign.md)
- [EmailCampaignFolder](docs/Model/EmailCampaignFolder.md)
- [EmailCampaignFolderResponse](docs/Model/EmailCampaignFolderResponse.md)
- [EmailCampaignFoldersResponse](docs/Model/EmailCampaignFoldersResponse.md)
- [EmailCampaignResponse](docs/Model/EmailCampaignResponse.md)
- [EmailCampaignsResponse](docs/Model/EmailCampaignsResponse.md)
- [EmailClick](docs/Model/EmailClick.md)
- [EmailClicksResponse](docs/Model/EmailClicksResponse.md)
- [EmailCommseq](docs/Model/EmailCommseq.md)
- [EmailCommseqEmail](docs/Model/EmailCommseqEmail.md)
- [EmailCommseqEmailResponse](docs/Model/EmailCommseqEmailResponse.md)
- [EmailCommseqEmailReviewStatus](docs/Model/EmailCommseqEmailReviewStatus.md)
- [EmailCommseqEmailReviewStatusResponse](docs/Model/EmailCommseqEmailReviewStatusResponse.md)
- [EmailCommseqEmailReviewStatusesRequest](docs/Model/EmailCommseqEmailReviewStatusesRequest.md)
- [EmailCommseqEmailReviewStatusesResponse](docs/Model/EmailCommseqEmailReviewStatusesResponse.md)
- [EmailCommseqEmailSendTestRequest](docs/Model/EmailCommseqEmailSendTestRequest.md)
- [EmailCommseqEmailSendTestResponse](docs/Model/EmailCommseqEmailSendTestResponse.md)
- [EmailCommseqEmailsRequest](docs/Model/EmailCommseqEmailsRequest.md)
- [EmailCommseqEmailsResponse](docs/Model/EmailCommseqEmailsResponse.md)
- [EmailCommseqEnrollmentRequest](docs/Model/EmailCommseqEnrollmentRequest.md)
- [EmailCommseqEnrollmentResponse](docs/Model/EmailCommseqEnrollmentResponse.md)
- [EmailCommseqPostcard](docs/Model/EmailCommseqPostcard.md)
- [EmailCommseqPostcardResponse](docs/Model/EmailCommseqPostcardResponse.md)
- [EmailCommseqPostcardSendTestRequest](docs/Model/EmailCommseqPostcardSendTestRequest.md)
- [EmailCommseqPostcardSendTestResponse](docs/Model/EmailCommseqPostcardSendTestResponse.md)
- [EmailCommseqPostcardsRequest](docs/Model/EmailCommseqPostcardsRequest.md)
- [EmailCommseqPostcardsResponse](docs/Model/EmailCommseqPostcardsResponse.md)
- [EmailCommseqResponse](docs/Model/EmailCommseqResponse.md)
- [EmailCommseqSequenceTestRequest](docs/Model/EmailCommseqSequenceTestRequest.md)
- [EmailCommseqSequenceTestResponse](docs/Model/EmailCommseqSequenceTestResponse.md)
- [EmailCommseqSmsSendTestRequest](docs/Model/EmailCommseqSmsSendTestRequest.md)
- [EmailCommseqSmsSendTestResponse](docs/Model/EmailCommseqSmsSendTestResponse.md)
- [EmailCommseqStat](docs/Model/EmailCommseqStat.md)
- [EmailCommseqStatResponse](docs/Model/EmailCommseqStatResponse.md)
- [EmailCommseqStep](docs/Model/EmailCommseqStep.md)
- [EmailCommseqStepLog](docs/Model/EmailCommseqStepLog.md)
- [EmailCommseqStepLogsResponse](docs/Model/EmailCommseqStepLogsResponse.md)
- [EmailCommseqWebhookSendTestRequest](docs/Model/EmailCommseqWebhookSendTestRequest.md)
- [EmailCommseqWebhookSendTestResponse](docs/Model/EmailCommseqWebhookSendTestResponse.md)
- [EmailCommseqsResponse](docs/Model/EmailCommseqsResponse.md)
- [EmailCustomer](docs/Model/EmailCustomer.md)
- [EmailCustomerEditorUrlResponse](docs/Model/EmailCustomerEditorUrlResponse.md)
- [EmailCustomerLookupResponse](docs/Model/EmailCustomerLookupResponse.md)
- [EmailCustomersResponse](docs/Model/EmailCustomersResponse.md)
- [EmailDashboardActivity](docs/Model/EmailDashboardActivity.md)
- [EmailDashboardActivityResponse](docs/Model/EmailDashboardActivityResponse.md)
- [EmailDashboardStatsResponse](docs/Model/EmailDashboardStatsResponse.md)
- [EmailDispatchLog](docs/Model/EmailDispatchLog.md)
- [EmailDispatchLogDetail](docs/Model/EmailDispatchLogDetail.md)
- [EmailDispatchLogDetailResponse](docs/Model/EmailDispatchLogDetailResponse.md)
- [EmailDispatchLogsResponse](docs/Model/EmailDispatchLogsResponse.md)
- [EmailDomain](docs/Model/EmailDomain.md)
- [EmailEditorTokenResponse](docs/Model/EmailEditorTokenResponse.md)
- [EmailEditorValuesResponse](docs/Model/EmailEditorValuesResponse.md)
- [EmailFlow](docs/Model/EmailFlow.md)
- [EmailFlowBackPopulateRequest](docs/Model/EmailFlowBackPopulateRequest.md)
- [EmailFlowBackPopulateResponse](docs/Model/EmailFlowBackPopulateResponse.md)
- [EmailFlowFolder](docs/Model/EmailFlowFolder.md)
- [EmailFlowFolderResponse](docs/Model/EmailFlowFolderResponse.md)
- [EmailFlowFoldersResponse](docs/Model/EmailFlowFoldersResponse.md)
- [EmailFlowResponse](docs/Model/EmailFlowResponse.md)
- [EmailFlowsResponse](docs/Model/EmailFlowsResponse.md)
- [EmailGlobalSettings](docs/Model/EmailGlobalSettings.md)
- [EmailGlobalSettingsResponse](docs/Model/EmailGlobalSettingsResponse.md)
- [EmailGlobalUnsubscribeRequest](docs/Model/EmailGlobalUnsubscribeRequest.md)
- [EmailGlobalUnsubscribeResponse](docs/Model/EmailGlobalUnsubscribeResponse.md)
- [EmailHistogramPropertyNamesResponse](docs/Model/EmailHistogramPropertyNamesResponse.md)
- [EmailHistogramPropertyValuesResponse](docs/Model/EmailHistogramPropertyValuesResponse.md)
- [EmailList](docs/Model/EmailList.md)
- [EmailListArchiveResponse](docs/Model/EmailListArchiveResponse.md)
- [EmailListCustomer](docs/Model/EmailListCustomer.md)
- [EmailListCustomersResponse](docs/Model/EmailListCustomersResponse.md)
- [EmailListResponse](docs/Model/EmailListResponse.md)
- [EmailListSegmentFolder](docs/Model/EmailListSegmentFolder.md)
- [EmailListSegmentFolderResponse](docs/Model/EmailListSegmentFolderResponse.md)
- [EmailListSegmentFoldersResponse](docs/Model/EmailListSegmentFoldersResponse.md)
- [EmailListSegmentMembership](docs/Model/EmailListSegmentMembership.md)
- [EmailListSegmentUsedBy](docs/Model/EmailListSegmentUsedBy.md)
- [EmailListSubscribeResponse](docs/Model/EmailListSubscribeResponse.md)
- [EmailListsResponse](docs/Model/EmailListsResponse.md)
- [EmailOrder](docs/Model/EmailOrder.md)
- [EmailOrdersResponse](docs/Model/EmailOrdersResponse.md)
- [EmailPerformance](docs/Model/EmailPerformance.md)
- [EmailPerformanceCustomerHistogram](docs/Model/EmailPerformanceCustomerHistogram.md)
- [EmailPerformanceCustomerHistogramPeriod](docs/Model/EmailPerformanceCustomerHistogramPeriod.md)
- [EmailPerformanceDaily](docs/Model/EmailPerformanceDaily.md)
- [EmailPerformanceResponse](docs/Model/EmailPerformanceResponse.md)
- [EmailPlan](docs/Model/EmailPlan.md)
- [EmailPlanAdditional](docs/Model/EmailPlanAdditional.md)
- [EmailPlanResponse](docs/Model/EmailPlanResponse.md)
- [EmailPostcardStat](docs/Model/EmailPostcardStat.md)
- [EmailPostcardTracking](docs/Model/EmailPostcardTracking.md)
- [EmailPostcardTrackingResponse](docs/Model/EmailPostcardTrackingResponse.md)
- [EmailRateLimiter](docs/Model/EmailRateLimiter.md)
- [EmailRateLimitersResponse](docs/Model/EmailRateLimitersResponse.md)
- [EmailSegment](docs/Model/EmailSegment.md)
- [EmailSegmentArchiveResponse](docs/Model/EmailSegmentArchiveResponse.md)
- [EmailSegmentCustomer](docs/Model/EmailSegmentCustomer.md)
- [EmailSegmentCustomersResponse](docs/Model/EmailSegmentCustomersResponse.md)
- [EmailSegmentDownloadPrepareResponse](docs/Model/EmailSegmentDownloadPrepareResponse.md)
- [EmailSegmentResponse](docs/Model/EmailSegmentResponse.md)
- [EmailSegmentsResponse](docs/Model/EmailSegmentsResponse.md)
- [EmailSendingDomainResponse](docs/Model/EmailSendingDomainResponse.md)
- [EmailSendingDomainsResponse](docs/Model/EmailSendingDomainsResponse.md)
- [EmailSettings](docs/Model/EmailSettings.md)
- [EmailSettingsResponse](docs/Model/EmailSettingsResponse.md)
- [EmailSmsOrder](docs/Model/EmailSmsOrder.md)
- [EmailSmsOrdersResponse](docs/Model/EmailSmsOrdersResponse.md)
- [EmailSmsStat](docs/Model/EmailSmsStat.md)
- [EmailStat](docs/Model/EmailStat.md)
- [EmailStatPostcardSummaryRequest](docs/Model/EmailStatPostcardSummaryRequest.md)
- [EmailStatPostcardSummaryResponse](docs/Model/EmailStatPostcardSummaryResponse.md)
- [EmailStatSmsSummaryRequest](docs/Model/EmailStatSmsSummaryRequest.md)
- [EmailStatSmsSummaryResponse](docs/Model/EmailStatSmsSummaryResponse.md)
- [EmailStatSummaryRequest](docs/Model/EmailStatSummaryRequest.md)
- [EmailStatSummaryResponse](docs/Model/EmailStatSummaryResponse.md)
- [EmailStepStat](docs/Model/EmailStepStat.md)
- [EmailStepStatRequest](docs/Model/EmailStepStatRequest.md)
- [EmailStepStatResponse](docs/Model/EmailStepStatResponse.md)
- [EmailStepWaitingRequest](docs/Model/EmailStepWaitingRequest.md)
- [EmailStepWaitingResponse](docs/Model/EmailStepWaitingResponse.md)
- [EmailSuppressionSurfaces](docs/Model/EmailSuppressionSurfaces.md)
- [EmailTemplate](docs/Model/EmailTemplate.md)
- [EmailTemplatesResponse](docs/Model/EmailTemplatesResponse.md)
- [EmailThirdPartyList](docs/Model/EmailThirdPartyList.md)
- [EmailThirdPartyListImportRequest](docs/Model/EmailThirdPartyListImportRequest.md)
- [EmailThirdPartyProvider](docs/Model/EmailThirdPartyProvider.md)
- [EmailThirdPartyProvidersResponse](docs/Model/EmailThirdPartyProvidersResponse.md)
- [EmailThirdPartyTag](docs/Model/EmailThirdPartyTag.md)
- [EmailVerifyTokenRequest](docs/Model/EmailVerifyTokenRequest.md)
- [EmailVerifyTokenResponse](docs/Model/EmailVerifyTokenResponse.md)
- [EmailVerifyTokenValidateRequest](docs/Model/EmailVerifyTokenValidateRequest.md)
- [EmailVerifyTokenValidateResponse](docs/Model/EmailVerifyTokenValidateResponse.md)
- [EmailWebhookEditorValuesResponse](docs/Model/EmailWebhookEditorValuesResponse.md)
- [Error](docs/Model/Error.md)
- [ErrorResponse](docs/Model/ErrorResponse.md)
- [Experiment](docs/Model/Experiment.md)
- [ExperimentResponse](docs/Model/ExperimentResponse.md)
- [ExperimentVariation](docs/Model/ExperimentVariation.md)
- [ExperimentVariationStat](docs/Model/ExperimentVariationStat.md)
- [ExperimentsResponse](docs/Model/ExperimentsResponse.md)
- [FileManagerDirectory](docs/Model/FileManagerDirectory.md)
- [FileManagerFile](docs/Model/FileManagerFile.md)
- [FileManagerPage](docs/Model/FileManagerPage.md)
- [FileManagerPageResponse](docs/Model/FileManagerPageResponse.md)
- [FileManagerUploadRequest](docs/Model/FileManagerUploadRequest.md)
- [FileManagerUploadUrlResponse](docs/Model/FileManagerUploadUrlResponse.md)
- [FraudDeclineEmailRequest](docs/Model/FraudDeclineEmailRequest.md)
- [FraudLookupAffiliate](docs/Model/FraudLookupAffiliate.md)
- [FraudLookupGateway](docs/Model/FraudLookupGateway.md)
- [FraudLookupTheme](docs/Model/FraudLookupTheme.md)
- [FraudLookupValues](docs/Model/FraudLookupValues.md)
- [FraudLookupValuesResponse](docs/Model/FraudLookupValuesResponse.md)
- [FraudRuleFromOrderRequest](docs/Model/FraudRuleFromOrderRequest.md)
- [FraudRuleInsertRequest](docs/Model/FraudRuleInsertRequest.md)
- [FraudRuleItemFilter](docs/Model/FraudRuleItemFilter.md)
- [FraudRulePublic](docs/Model/FraudRulePublic.md)
- [FraudRuleResponse](docs/Model/FraudRuleResponse.md)
- [FraudRuleRotatingTransactionGatewayFilter](docs/Model/FraudRuleRotatingTransactionGatewayFilter.md)
- [FraudRuleSearchRequest](docs/Model/FraudRuleSearchRequest.md)
- [FraudRuleStorefrontFilter](docs/Model/FraudRuleStorefrontFilter.md)
- [FraudRulesResponse](docs/Model/FraudRulesResponse.md)
- [FulfillmentInventory](docs/Model/FulfillmentInventory.md)
- [FulfillmentShipment](docs/Model/FulfillmentShipment.md)
- [GeoPoint](docs/Model/GeoPoint.md)
- [GeocodeRequest](docs/Model/GeocodeRequest.md)
- [GeocodeResponse](docs/Model/GeocodeResponse.md)
- [GiftCertificate](docs/Model/GiftCertificate.md)
- [GiftCertificateCreateRequest](docs/Model/GiftCertificateCreateRequest.md)
- [GiftCertificateLedgerEntry](docs/Model/GiftCertificateLedgerEntry.md)
- [GiftCertificateQuery](docs/Model/GiftCertificateQuery.md)
- [GiftCertificateResponse](docs/Model/GiftCertificateResponse.md)
- [GiftCertificatesResponse](docs/Model/GiftCertificatesResponse.md)
- [Group](docs/Model/Group.md)
- [GroupResponse](docs/Model/GroupResponse.md)
- [GroupUserMembership](docs/Model/GroupUserMembership.md)
- [GroupsResponse](docs/Model/GroupsResponse.md)
- [HTTPHeader](docs/Model/HTTPHeader.md)
- [HitPageView](docs/Model/HitPageView.md)
- [HitPageViewMetaData](docs/Model/HitPageViewMetaData.md)
- [HitSessionStart](docs/Model/HitSessionStart.md)
- [HitSessionUtm](docs/Model/HitSessionUtm.md)
- [IntegrationLog](docs/Model/IntegrationLog.md)
- [IntegrationLogFile](docs/Model/IntegrationLogFile.md)
- [IntegrationLogLog](docs/Model/IntegrationLogLog.md)
- [IntegrationLogQueryFilterValues](docs/Model/IntegrationLogQueryFilterValues.md)
- [IntegrationLogQueryRequest](docs/Model/IntegrationLogQueryRequest.md)
- [IntegrationLogQueryResponse](docs/Model/IntegrationLogQueryResponse.md)
- [IntegrationLogResponse](docs/Model/IntegrationLogResponse.md)
- [IntegrationLogSummary](docs/Model/IntegrationLogSummary.md)
- [IntegrationLogSummaryQueryRequest](docs/Model/IntegrationLogSummaryQueryRequest.md)
- [IntegrationLogSummaryQueryResponse](docs/Model/IntegrationLogSummaryQueryResponse.md)
- [Item](docs/Model/Item.md)
- [ItemAccounting](docs/Model/ItemAccounting.md)
- [ItemAmember](docs/Model/ItemAmember.md)
- [ItemAutoOrder](docs/Model/ItemAutoOrder.md)
- [ItemAutoOrderStep](docs/Model/ItemAutoOrderStep.md)
- [ItemAutoOrderStepArbitraryUnitCostSchedule](docs/Model/ItemAutoOrderStepArbitraryUnitCostSchedule.md)
- [ItemAutoOrderStepGrandfatherPricing](docs/Model/ItemAutoOrderStepGrandfatherPricing.md)
- [ItemCCBill](docs/Model/ItemCCBill.md)
- [ItemChannelPartnerMapping](docs/Model/ItemChannelPartnerMapping.md)
- [ItemChargeback](docs/Model/ItemChargeback.md)
- [ItemChargebackAddendum](docs/Model/ItemChargebackAddendum.md)
- [ItemChargebackAdjustmentRequest](docs/Model/ItemChargebackAdjustmentRequest.md)
- [ItemCheckout](docs/Model/ItemCheckout.md)
- [ItemContent](docs/Model/ItemContent.md)
- [ItemContentAssignment](docs/Model/ItemContentAssignment.md)
- [ItemContentAttribute](docs/Model/ItemContentAttribute.md)
- [ItemContentMultimedia](docs/Model/ItemContentMultimedia.md)
- [ItemContentMultimediaThumbnail](docs/Model/ItemContentMultimediaThumbnail.md)
- [ItemDigitalDelivery](docs/Model/ItemDigitalDelivery.md)
- [ItemDigitalItem](docs/Model/ItemDigitalItem.md)
- [ItemDigitalItemPdfMeta](docs/Model/ItemDigitalItemPdfMeta.md)
- [ItemDigitalItemResponse](docs/Model/ItemDigitalItemResponse.md)
- [ItemDigitalItemsResponse](docs/Model/ItemDigitalItemsResponse.md)
- [ItemEbay](docs/Model/ItemEbay.md)
- [ItemEbayCategorySpecific](docs/Model/ItemEbayCategorySpecific.md)
- [ItemEbayMarketListing](docs/Model/ItemEbayMarketListing.md)
- [ItemEbayMarketPlaceAnalysis](docs/Model/ItemEbayMarketPlaceAnalysis.md)
- [ItemEmailNotifications](docs/Model/ItemEmailNotifications.md)
- [ItemEnrollment123](docs/Model/ItemEnrollment123.md)
- [ItemFulfillmentAddon](docs/Model/ItemFulfillmentAddon.md)
- [ItemGatedCode](docs/Model/ItemGatedCode.md)
- [ItemGatedCodeResponse](docs/Model/ItemGatedCodeResponse.md)
- [ItemGatedCodesRequest](docs/Model/ItemGatedCodesRequest.md)
- [ItemGatedCodesResponse](docs/Model/ItemGatedCodesResponse.md)
- [ItemGenerateGatedCodesRequest](docs/Model/ItemGenerateGatedCodesRequest.md)
- [ItemGiftCertificate](docs/Model/ItemGiftCertificate.md)
- [ItemGoogleProductSearch](docs/Model/ItemGoogleProductSearch.md)
- [ItemIdentifiers](docs/Model/ItemIdentifiers.md)
- [ItemInstantPaymentNotification](docs/Model/ItemInstantPaymentNotification.md)
- [ItemInstantPaymentNotifications](docs/Model/ItemInstantPaymentNotifications.md)
- [ItemInternal](docs/Model/ItemInternal.md)
- [ItemInventorySnapshot](docs/Model/ItemInventorySnapshot.md)
- [ItemInventorySnapshotDistributionCenter](docs/Model/ItemInventorySnapshotDistributionCenter.md)
- [ItemInventorySnapshotResponse](docs/Model/ItemInventorySnapshotResponse.md)
- [ItemKitComponent](docs/Model/ItemKitComponent.md)
- [ItemKitDefinition](docs/Model/ItemKitDefinition.md)
- [ItemOption](docs/Model/ItemOption.md)
- [ItemOptionValue](docs/Model/ItemOptionValue.md)
- [ItemOptionValueAdditionalItem](docs/Model/ItemOptionValueAdditionalItem.md)
- [ItemOptionValueDigitalItem](docs/Model/ItemOptionValueDigitalItem.md)
- [ItemPaymentProcessing](docs/Model/ItemPaymentProcessing.md)
- [ItemPhysical](docs/Model/ItemPhysical.md)
- [ItemPricing](docs/Model/ItemPricing.md)
- [ItemPricingTier](docs/Model/ItemPricingTier.md)
- [ItemPricingTierDiscount](docs/Model/ItemPricingTierDiscount.md)
- [ItemPricingTierLimit](docs/Model/ItemPricingTierLimit.md)
- [ItemProperty](docs/Model/ItemProperty.md)
- [ItemRealtimePricing](docs/Model/ItemRealtimePricing.md)
- [ItemRelated](docs/Model/ItemRelated.md)
- [ItemRelatedItem](docs/Model/ItemRelatedItem.md)
- [ItemReporting](docs/Model/ItemReporting.md)
- [ItemResponse](docs/Model/ItemResponse.md)
- [ItemRestriction](docs/Model/ItemRestriction.md)
- [ItemRestrictionItem](docs/Model/ItemRestrictionItem.md)
- [ItemRevguard](docs/Model/ItemRevguard.md)
- [ItemReview](docs/Model/ItemReview.md)
- [ItemReviewResponse](docs/Model/ItemReviewResponse.md)
- [ItemReviews](docs/Model/ItemReviews.md)
- [ItemReviewsResponse](docs/Model/ItemReviewsResponse.md)
- [ItemSalesforce](docs/Model/ItemSalesforce.md)
- [ItemShipping](docs/Model/ItemShipping.md)
- [ItemShippingCase](docs/Model/ItemShippingCase.md)
- [ItemShippingDestinationMarkup](docs/Model/ItemShippingDestinationMarkup.md)
- [ItemShippingDestinationRestriction](docs/Model/ItemShippingDestinationRestriction.md)
- [ItemShippingDistributionCenter](docs/Model/ItemShippingDistributionCenter.md)
- [ItemShippingMethod](docs/Model/ItemShippingMethod.md)
- [ItemShippingPackageRequirement](docs/Model/ItemShippingPackageRequirement.md)
- [ItemTag](docs/Model/ItemTag.md)
- [ItemTags](docs/Model/ItemTags.md)
- [ItemTax](docs/Model/ItemTax.md)
- [ItemTaxExemption](docs/Model/ItemTaxExemption.md)
- [ItemThirdPartyEmailMarketing](docs/Model/ItemThirdPartyEmailMarketing.md)
- [ItemVariantItem](docs/Model/ItemVariantItem.md)
- [ItemVariation](docs/Model/ItemVariation.md)
- [ItemVariationOption](docs/Model/ItemVariationOption.md)
- [ItemWishlistMember](docs/Model/ItemWishlistMember.md)
- [ItemsRequest](docs/Model/ItemsRequest.md)
- [ItemsResponse](docs/Model/ItemsResponse.md)
- [KeyValue](docs/Model/KeyValue.md)
- [LibraryFilterValues](docs/Model/LibraryFilterValues.md)
- [LibraryFilterValuesResponse](docs/Model/LibraryFilterValuesResponse.md)
- [LibraryItem](docs/Model/LibraryItem.md)
- [LibraryItemAccount](docs/Model/LibraryItemAccount.md)
- [LibraryItemAsset](docs/Model/LibraryItemAsset.md)
- [LibraryItemAttribute](docs/Model/LibraryItemAttribute.md)
- [LibraryItemEmail](docs/Model/LibraryItemEmail.md)
- [LibraryItemPublishedMeta](docs/Model/LibraryItemPublishedMeta.md)
- [LibraryItemPurchasedMeta](docs/Model/LibraryItemPurchasedMeta.md)
- [LibraryItemQuery](docs/Model/LibraryItemQuery.md)
- [LibraryItemResponse](docs/Model/LibraryItemResponse.md)
- [LibraryItemScreenshot](docs/Model/LibraryItemScreenshot.md)
- [LibraryItemsResponse](docs/Model/LibraryItemsResponse.md)
- [LinkedAccount](docs/Model/LinkedAccount.md)
- [ListSegmentMembership](docs/Model/ListSegmentMembership.md)
- [LookupRequest](docs/Model/LookupRequest.md)
- [LookupResponse](docs/Model/LookupResponse.md)
- [Mailgun](docs/Model/Mailgun.md)
- [Metric](docs/Model/Metric.md)
- [Notification](docs/Model/Notification.md)
- [OauthDeviceAuthorizationResponse](docs/Model/OauthDeviceAuthorizationResponse.md)
- [OauthMeResponse](docs/Model/OauthMeResponse.md)
- [OauthRevokeSuccessResponse](docs/Model/OauthRevokeSuccessResponse.md)
- [OauthTokenResponse](docs/Model/OauthTokenResponse.md)
- [Order](docs/Model/Order.md)
- [OrderAddItemsAndReleaseRequest](docs/Model/OrderAddItemsAndReleaseRequest.md)
- [OrderAffiliate](docs/Model/OrderAffiliate.md)
- [OrderAffiliateLedger](docs/Model/OrderAffiliateLedger.md)
- [OrderAssignRmaRequest](docs/Model/OrderAssignRmaRequest.md)
- [OrderAssignToAffiliateRequest](docs/Model/OrderAssignToAffiliateRequest.md)
- [OrderAutoOrder](docs/Model/OrderAutoOrder.md)
- [OrderAutoOrderUpdateBillingUrlResponse](docs/Model/OrderAutoOrderUpdateBillingUrlResponse.md)
- [OrderBilling](docs/Model/OrderBilling.md)
- [OrderBuysafe](docs/Model/OrderBuysafe.md)
- [OrderByTokenQuery](docs/Model/OrderByTokenQuery.md)
- [OrderCancelRequest](docs/Model/OrderCancelRequest.md)
- [OrderChannelPartner](docs/Model/OrderChannelPartner.md)
- [OrderCheckout](docs/Model/OrderCheckout.md)
- [OrderCoupon](docs/Model/OrderCoupon.md)
- [OrderCurrentStageHistory](docs/Model/OrderCurrentStageHistory.md)
- [OrderCustomerActivityResponse](docs/Model/OrderCustomerActivityResponse.md)
- [OrderDigitalItem](docs/Model/OrderDigitalItem.md)
- [OrderDigitalOrder](docs/Model/OrderDigitalOrder.md)
- [OrderEdi](docs/Model/OrderEdi.md)
- [OrderEdiDocument](docs/Model/OrderEdiDocument.md)
- [OrderEdiDocumentsResponse](docs/Model/OrderEdiDocumentsResponse.md)
- [OrderEmail](docs/Model/OrderEmail.md)
- [OrderEmailsResponse](docs/Model/OrderEmailsResponse.md)
- [OrderFormat](docs/Model/OrderFormat.md)
- [OrderFormatResponse](docs/Model/OrderFormatResponse.md)
- [OrderFraudScore](docs/Model/OrderFraudScore.md)
- [OrderGift](docs/Model/OrderGift.md)
- [OrderGiftCertificate](docs/Model/OrderGiftCertificate.md)
- [OrderInternal](docs/Model/OrderInternal.md)
- [OrderInvoiceResponse](docs/Model/OrderInvoiceResponse.md)
- [OrderItem](docs/Model/OrderItem.md)
- [OrderItemEdi](docs/Model/OrderItemEdi.md)
- [OrderItemEdiIdentification](docs/Model/OrderItemEdiIdentification.md)
- [OrderItemEdiLot](docs/Model/OrderItemEdiLot.md)
- [OrderItemOption](docs/Model/OrderItemOption.md)
- [OrderItemOptionFileAttachment](docs/Model/OrderItemOptionFileAttachment.md)
- [OrderItemProperty](docs/Model/OrderItemProperty.md)
- [OrderItemTag](docs/Model/OrderItemTag.md)
- [OrderLinkedShipment](docs/Model/OrderLinkedShipment.md)
- [OrderMarketing](docs/Model/OrderMarketing.md)
- [OrderPackingSlipResponse](docs/Model/OrderPackingSlipResponse.md)
- [OrderPageView](docs/Model/OrderPageView.md)
- [OrderPageViewHistoryResponse](docs/Model/OrderPageViewHistoryResponse.md)
- [OrderPageViewMetaData](docs/Model/OrderPageViewMetaData.md)
- [OrderPageViewParam](docs/Model/OrderPageViewParam.md)
- [OrderPayment](docs/Model/OrderPayment.md)
- [OrderPaymentCheck](docs/Model/OrderPaymentCheck.md)
- [OrderPaymentCreditCard](docs/Model/OrderPaymentCreditCard.md)
- [OrderPaymentCreditCardDualVaulted](docs/Model/OrderPaymentCreditCardDualVaulted.md)
- [OrderPaymentCreditCardDualVaultedProperty](docs/Model/OrderPaymentCreditCardDualVaultedProperty.md)
- [OrderPaymentECheck](docs/Model/OrderPaymentECheck.md)
- [OrderPaymentHealthBenefitCard](docs/Model/OrderPaymentHealthBenefitCard.md)
- [OrderPaymentInsurance](docs/Model/OrderPaymentInsurance.md)
- [OrderPaymentPayPal](docs/Model/OrderPaymentPayPal.md)
- [OrderPaymentPurchaseOrder](docs/Model/OrderPaymentPurchaseOrder.md)
- [OrderPaymentTransaction](docs/Model/OrderPaymentTransaction.md)
- [OrderPaymentTransactionDetail](docs/Model/OrderPaymentTransactionDetail.md)
- [OrderPointOfSale](docs/Model/OrderPointOfSale.md)
- [OrderProcessPaymentRequest](docs/Model/OrderProcessPaymentRequest.md)
- [OrderProcessPaymentResponse](docs/Model/OrderProcessPaymentResponse.md)
- [OrderProperty](docs/Model/OrderProperty.md)
- [OrderQuery](docs/Model/OrderQuery.md)
- [OrderQueryBatch](docs/Model/OrderQueryBatch.md)
- [OrderQueryPaymentTransactionFilter](docs/Model/OrderQueryPaymentTransactionFilter.md)
- [OrderQuote](docs/Model/OrderQuote.md)
- [OrderReason](docs/Model/OrderReason.md)
- [OrderRefundableResponse](docs/Model/OrderRefundableResponse.md)
- [OrderReplacement](docs/Model/OrderReplacement.md)
- [OrderReplacementItem](docs/Model/OrderReplacementItem.md)
- [OrderReplacementResponse](docs/Model/OrderReplacementResponse.md)
- [OrderResponse](docs/Model/OrderResponse.md)
- [OrderSalesforce](docs/Model/OrderSalesforce.md)
- [OrderShipping](docs/Model/OrderShipping.md)
- [OrderSummary](docs/Model/OrderSummary.md)
- [OrderTag](docs/Model/OrderTag.md)
- [OrderTaxes](docs/Model/OrderTaxes.md)
- [OrderTokenResponse](docs/Model/OrderTokenResponse.md)
- [OrderTrackingNumberDetail](docs/Model/OrderTrackingNumberDetail.md)
- [OrderTrackingNumberDetails](docs/Model/OrderTrackingNumberDetails.md)
- [OrderTransactionalMerchantNote](docs/Model/OrderTransactionalMerchantNote.md)
- [OrderUpsellCartRequest](docs/Model/OrderUpsellCartRequest.md)
- [OrderUtm](docs/Model/OrderUtm.md)
- [OrderValidationRequest](docs/Model/OrderValidationRequest.md)
- [OrderValidationResponse](docs/Model/OrderValidationResponse.md)
- [OrderWorkflowTags](docs/Model/OrderWorkflowTags.md)
- [OrdersResponse](docs/Model/OrdersResponse.md)
- [Permission](docs/Model/Permission.md)
- [PointOfSaleLocation](docs/Model/PointOfSaleLocation.md)
- [PointOfSaleReader](docs/Model/PointOfSaleReader.md)
- [PointOfSaleRegister](docs/Model/PointOfSaleRegister.md)
- [PricingTier](docs/Model/PricingTier.md)
- [PricingTierNotification](docs/Model/PricingTierNotification.md)
- [PricingTiersResponse](docs/Model/PricingTiersResponse.md)
- [Property](docs/Model/Property.md)
- [PublishLibraryItemRequest](docs/Model/PublishLibraryItemRequest.md)
- [QuickBooksOnlineCustomer](docs/Model/QuickBooksOnlineCustomer.md)
- [QuickBooksOnlineCustomersResponse](docs/Model/QuickBooksOnlineCustomersResponse.md)
- [RegisterAffiliateClickRequest](docs/Model/RegisterAffiliateClickRequest.md)
- [RegisterAffiliateClickResponse](docs/Model/RegisterAffiliateClickResponse.md)
- [ReplaceOrderItemIdRequest](docs/Model/ReplaceOrderItemIdRequest.md)
- [Report](docs/Model/Report.md)
- [ReportAuth](docs/Model/ReportAuth.md)
- [ReportAuthResponse](docs/Model/ReportAuthResponse.md)
- [ReportDataSet](docs/Model/ReportDataSet.md)
- [ReportDataSetColumn](docs/Model/ReportDataSetColumn.md)
- [ReportDataSetPage](docs/Model/ReportDataSetPage.md)
- [ReportDataSetPageResponse](docs/Model/ReportDataSetPageResponse.md)
- [ReportDataSetQuery](docs/Model/ReportDataSetQuery.md)
- [ReportDataSetQueryOrderByColumn](docs/Model/ReportDataSetQueryOrderByColumn.md)
- [ReportDataSetResponse](docs/Model/ReportDataSetResponse.md)
- [ReportDataSetRow](docs/Model/ReportDataSetRow.md)
- [ReportDataSetSchema](docs/Model/ReportDataSetSchema.md)
- [ReportDataSource](docs/Model/ReportDataSource.md)
- [ReportDataSourceSchema](docs/Model/ReportDataSourceSchema.md)
- [ReportDryRunQueriesRequest](docs/Model/ReportDryRunQueriesRequest.md)
- [ReportDryRunQueriesResponse](docs/Model/ReportDryRunQueriesResponse.md)
- [ReportDryRunQueryResult](docs/Model/ReportDryRunQueryResult.md)
- [ReportExecuteQueriesRequest](docs/Model/ReportExecuteQueriesRequest.md)
- [ReportFilter](docs/Model/ReportFilter.md)
- [ReportFilterConnection](docs/Model/ReportFilterConnection.md)
- [ReportPage](docs/Model/ReportPage.md)
- [ReportPageFilter](docs/Model/ReportPageFilter.md)
- [ReportPageVisualization](docs/Model/ReportPageVisualization.md)
- [ReportPageVisualizationDimension](docs/Model/ReportPageVisualizationDimension.md)
- [ReportPageVisualizationMetric](docs/Model/ReportPageVisualizationMetric.md)
- [ReportResponse](docs/Model/ReportResponse.md)
- [ReportWebsocketEvent](docs/Model/ReportWebsocketEvent.md)
- [ReportsResponse](docs/Model/ReportsResponse.md)
- [ResponseMetadata](docs/Model/ResponseMetadata.md)
- [ResultSet](docs/Model/ResultSet.md)
- [RulerValidationRequest](docs/Model/RulerValidationRequest.md)
- [RulerValidationResponse](docs/Model/RulerValidationResponse.md)
- [ScreenRecording](docs/Model/ScreenRecording.md)
- [ScreenRecordingAdPlatform](docs/Model/ScreenRecordingAdPlatform.md)
- [ScreenRecordingFilter](docs/Model/ScreenRecordingFilter.md)
- [ScreenRecordingFilterGeoDistance](docs/Model/ScreenRecordingFilterGeoDistance.md)
- [ScreenRecordingFilterIpSearch](docs/Model/ScreenRecordingFilterIpSearch.md)
- [ScreenRecordingFilterPageView](docs/Model/ScreenRecordingFilterPageView.md)
- [ScreenRecordingFilterPageViewEvent](docs/Model/ScreenRecordingFilterPageViewEvent.md)
- [ScreenRecordingFilterPageViewEventParam](docs/Model/ScreenRecordingFilterPageViewEventParam.md)
- [ScreenRecordingFilterPageViewParam](docs/Model/ScreenRecordingFilterPageViewParam.md)
- [ScreenRecordingFilterPageViewReferrerParam](docs/Model/ScreenRecordingFilterPageViewReferrerParam.md)
- [ScreenRecordingFilterRangeBigDecimal](docs/Model/ScreenRecordingFilterRangeBigDecimal.md)
- [ScreenRecordingFilterRangeDate](docs/Model/ScreenRecordingFilterRangeDate.md)
- [ScreenRecordingFilterRangeInteger](docs/Model/ScreenRecordingFilterRangeInteger.md)
- [ScreenRecordingFilterStringSearch](docs/Model/ScreenRecordingFilterStringSearch.md)
- [ScreenRecordingFilterValues](docs/Model/ScreenRecordingFilterValues.md)
- [ScreenRecordingFilterValuesEvent](docs/Model/ScreenRecordingFilterValuesEvent.md)
- [ScreenRecordingFilterValuesEventParams](docs/Model/ScreenRecordingFilterValuesEventParams.md)
- [ScreenRecordingFilterValuesPageParam](docs/Model/ScreenRecordingFilterValuesPageParam.md)
- [ScreenRecordingFilterValuesPageView](docs/Model/ScreenRecordingFilterValuesPageView.md)
- [ScreenRecordingHeatmap](docs/Model/ScreenRecordingHeatmap.md)
- [ScreenRecordingHeatmapIndexRequest](docs/Model/ScreenRecordingHeatmapIndexRequest.md)
- [ScreenRecordingHeatmapIndexResponse](docs/Model/ScreenRecordingHeatmapIndexResponse.md)
- [ScreenRecordingHeatmapRequest](docs/Model/ScreenRecordingHeatmapRequest.md)
- [ScreenRecordingHeatmapReset](docs/Model/ScreenRecordingHeatmapReset.md)
- [ScreenRecordingHeatmapResponse](docs/Model/ScreenRecordingHeatmapResponse.md)
- [ScreenRecordingHeatmapUrl](docs/Model/ScreenRecordingHeatmapUrl.md)
- [ScreenRecordingMerchantNotesRequest](docs/Model/ScreenRecordingMerchantNotesRequest.md)
- [ScreenRecordingMultifield](docs/Model/ScreenRecordingMultifield.md)
- [ScreenRecordingPageView](docs/Model/ScreenRecordingPageView.md)
- [ScreenRecordingPageViewDataResponse](docs/Model/ScreenRecordingPageViewDataResponse.md)
- [ScreenRecordingPageViewEvent](docs/Model/ScreenRecordingPageViewEvent.md)
- [ScreenRecordingPageViewEventParameter](docs/Model/ScreenRecordingPageViewEventParameter.md)
- [ScreenRecordingPageViewParameter](docs/Model/ScreenRecordingPageViewParameter.md)
- [ScreenRecordingQueryRequest](docs/Model/ScreenRecordingQueryRequest.md)
- [ScreenRecordingQueryResponse](docs/Model/ScreenRecordingQueryResponse.md)
- [ScreenRecordingResponse](docs/Model/ScreenRecordingResponse.md)
- [ScreenRecordingSegment](docs/Model/ScreenRecordingSegment.md)
- [ScreenRecordingSegmentResponse](docs/Model/ScreenRecordingSegmentResponse.md)
- [ScreenRecordingSegmentsResponse](docs/Model/ScreenRecordingSegmentsResponse.md)
- [ScreenRecordingSettings](docs/Model/ScreenRecordingSettings.md)
- [ScreenRecordingSettingsResponse](docs/Model/ScreenRecordingSettingsResponse.md)
- [ScreenRecordingStoreFront](docs/Model/ScreenRecordingStoreFront.md)
- [ScreenRecordingTagsRequest](docs/Model/ScreenRecordingTagsRequest.md)
- [ScreenRecordingTagsResponse](docs/Model/ScreenRecordingTagsResponse.md)
- [ScreenRecordingUserAgent](docs/Model/ScreenRecordingUserAgent.md)
- [ScreenRecordingUserAgentDevice](docs/Model/ScreenRecordingUserAgentDevice.md)
- [ScreenRecordingUserAgentOS](docs/Model/ScreenRecordingUserAgentOS.md)
- [ScreenRecordingUserProperty](docs/Model/ScreenRecordingUserProperty.md)
- [ScreenshotsResponse](docs/Model/ScreenshotsResponse.md)
- [SelfConfig](docs/Model/SelfConfig.md)
- [SfvbAffiliateNetwork](docs/Model/SfvbAffiliateNetwork.md)
- [SfvbAffiliateNetworkRequest](docs/Model/SfvbAffiliateNetworkRequest.md)
- [SfvbAffiliateNetworksResponse](docs/Model/SfvbAffiliateNetworksResponse.md)
- [SfvbApproval](docs/Model/SfvbApproval.md)
- [SfvbApprovalCreateRequest](docs/Model/SfvbApprovalCreateRequest.md)
- [SfvbApprovalParams](docs/Model/SfvbApprovalParams.md)
- [SfvbApprovalReview](docs/Model/SfvbApprovalReview.md)
- [SfvbApprovalReviewFinding](docs/Model/SfvbApprovalReviewFinding.md)
- [SfvbApprovalsResponse](docs/Model/SfvbApprovalsResponse.md)
- [SfvbArchiveRequest](docs/Model/SfvbArchiveRequest.md)
- [SfvbBlogPost](docs/Model/SfvbBlogPost.md)
- [SfvbBlogPostDetail](docs/Model/SfvbBlogPostDetail.md)
- [SfvbBlogPostImage](docs/Model/SfvbBlogPostImage.md)
- [SfvbBlogPostImageRequest](docs/Model/SfvbBlogPostImageRequest.md)
- [SfvbBlogPostRequest](docs/Model/SfvbBlogPostRequest.md)
- [SfvbBlogPostsResponse](docs/Model/SfvbBlogPostsResponse.md)
- [SfvbCampaign](docs/Model/SfvbCampaign.md)
- [SfvbCampaignMembership](docs/Model/SfvbCampaignMembership.md)
- [SfvbCampaignWriteRequest](docs/Model/SfvbCampaignWriteRequest.md)
- [SfvbCampaignsResponse](docs/Model/SfvbCampaignsResponse.md)
- [SfvbCliAccess](docs/Model/SfvbCliAccess.md)
- [SfvbCliLocation](docs/Model/SfvbCliLocation.md)
- [SfvbCliVersion](docs/Model/SfvbCliVersion.md)
- [SfvbCodeLibraryEmail](docs/Model/SfvbCodeLibraryEmail.md)
- [SfvbCodeLibraryEmailCreateRequest](docs/Model/SfvbCodeLibraryEmailCreateRequest.md)
- [SfvbCodeLibraryEmailDetail](docs/Model/SfvbCodeLibraryEmailDetail.md)
- [SfvbCodeLibraryEmailResponse](docs/Model/SfvbCodeLibraryEmailResponse.md)
- [SfvbCodeLibraryEmailsResponse](docs/Model/SfvbCodeLibraryEmailsResponse.md)
- [SfvbCodeLibraryFile](docs/Model/SfvbCodeLibraryFile.md)
- [SfvbCodeLibraryFileSkipped](docs/Model/SfvbCodeLibraryFileSkipped.md)
- [SfvbCommsBranchStat](docs/Model/SfvbCommsBranchStat.md)
- [SfvbCommsChange](docs/Model/SfvbCommsChange.md)
- [SfvbCommsClick](docs/Model/SfvbCommsClick.md)
- [SfvbCommsClicksResponse](docs/Model/SfvbCommsClicksResponse.md)
- [SfvbCommsDailyStat](docs/Model/SfvbCommsDailyStat.md)
- [SfvbCommsDashboardResponse](docs/Model/SfvbCommsDashboardResponse.md)
- [SfvbCommsDashboardRow](docs/Model/SfvbCommsDashboardRow.md)
- [SfvbCommsDnsRecord](docs/Model/SfvbCommsDnsRecord.md)
- [SfvbCommsEmail](docs/Model/SfvbCommsEmail.md)
- [SfvbCommsFolder](docs/Model/SfvbCommsFolder.md)
- [SfvbCommsFolderItem](docs/Model/SfvbCommsFolderItem.md)
- [SfvbCommsFolderResponse](docs/Model/SfvbCommsFolderResponse.md)
- [SfvbCommsFolderWriteRequest](docs/Model/SfvbCommsFolderWriteRequest.md)
- [SfvbCommsFoldersResponse](docs/Model/SfvbCommsFoldersResponse.md)
- [SfvbCommsList](docs/Model/SfvbCommsList.md)
- [SfvbCommsListDetail](docs/Model/SfvbCommsListDetail.md)
- [SfvbCommsListResponse](docs/Model/SfvbCommsListResponse.md)
- [SfvbCommsListWriteRequest](docs/Model/SfvbCommsListWriteRequest.md)
- [SfvbCommsListsResponse](docs/Model/SfvbCommsListsResponse.md)
- [SfvbCommsLookupOwner](docs/Model/SfvbCommsLookupOwner.md)
- [SfvbCommsLookupResponse](docs/Model/SfvbCommsLookupResponse.md)
- [SfvbCommsMember](docs/Model/SfvbCommsMember.md)
- [SfvbCommsMembersResponse](docs/Model/SfvbCommsMembersResponse.md)
- [SfvbCommsPlan](docs/Model/SfvbCommsPlan.md)
- [SfvbCommsPlanResponse](docs/Model/SfvbCommsPlanResponse.md)
- [SfvbCommsPostcard](docs/Model/SfvbCommsPostcard.md)
- [SfvbCommsProvider](docs/Model/SfvbCommsProvider.md)
- [SfvbCommsProviderImportRequest](docs/Model/SfvbCommsProviderImportRequest.md)
- [SfvbCommsProviderImportResponse](docs/Model/SfvbCommsProviderImportResponse.md)
- [SfvbCommsProviderList](docs/Model/SfvbCommsProviderList.md)
- [SfvbCommsProvidersResponse](docs/Model/SfvbCommsProvidersResponse.md)
- [SfvbCommsRulerValidateRequest](docs/Model/SfvbCommsRulerValidateRequest.md)
- [SfvbCommsRulerValidateResponse](docs/Model/SfvbCommsRulerValidateResponse.md)
- [SfvbCommsSegment](docs/Model/SfvbCommsSegment.md)
- [SfvbCommsSegmentDetail](docs/Model/SfvbCommsSegmentDetail.md)
- [SfvbCommsSegmentResponse](docs/Model/SfvbCommsSegmentResponse.md)
- [SfvbCommsSegmentUsedBy](docs/Model/SfvbCommsSegmentUsedBy.md)
- [SfvbCommsSegmentWriteRequest](docs/Model/SfvbCommsSegmentWriteRequest.md)
- [SfvbCommsSegmentsResponse](docs/Model/SfvbCommsSegmentsResponse.md)
- [SfvbCommsSender](docs/Model/SfvbCommsSender.md)
- [SfvbCommsSenderUpdate](docs/Model/SfvbCommsSenderUpdate.md)
- [SfvbCommsSendingDomain](docs/Model/SfvbCommsSendingDomain.md)
- [SfvbCommsSendingDomainsResponse](docs/Model/SfvbCommsSendingDomainsResponse.md)
- [SfvbCommsSequenceFolder](docs/Model/SfvbCommsSequenceFolder.md)
- [SfvbCommsSequenceFolderResponse](docs/Model/SfvbCommsSequenceFolderResponse.md)
- [SfvbCommsSequenceFoldersResponse](docs/Model/SfvbCommsSequenceFoldersResponse.md)
- [SfvbCommsSequenceStatsResponse](docs/Model/SfvbCommsSequenceStatsResponse.md)
- [SfvbCommsSettings](docs/Model/SfvbCommsSettings.md)
- [SfvbCommsSettingsResponse](docs/Model/SfvbCommsSettingsResponse.md)
- [SfvbCommsSettingsUpdateRequest](docs/Model/SfvbCommsSettingsUpdateRequest.md)
- [SfvbCommsStat](docs/Model/SfvbCommsStat.md)
- [SfvbCommsStepStat](docs/Model/SfvbCommsStepStat.md)
- [SfvbCommsTemplate](docs/Model/SfvbCommsTemplate.md)
- [SfvbCommsTemplateResponse](docs/Model/SfvbCommsTemplateResponse.md)
- [SfvbCommsTemplatesResponse](docs/Model/SfvbCommsTemplatesResponse.md)
- [SfvbCommsTestEmailRequest](docs/Model/SfvbCommsTestEmailRequest.md)
- [SfvbCommsTestPostcardRequest](docs/Model/SfvbCommsTestPostcardRequest.md)
- [SfvbCommsTestSendResponse](docs/Model/SfvbCommsTestSendResponse.md)
- [SfvbCommsTestSmsRequest](docs/Model/SfvbCommsTestSmsRequest.md)
- [SfvbCommsTwilioAccount](docs/Model/SfvbCommsTwilioAccount.md)
- [SfvbCommsTwilioAccountResponse](docs/Model/SfvbCommsTwilioAccountResponse.md)
- [SfvbCommsUnreferencedEmail](docs/Model/SfvbCommsUnreferencedEmail.md)
- [SfvbCommsUnreferencedPostcard](docs/Model/SfvbCommsUnreferencedPostcard.md)
- [SfvbCommsUnreferencedResponse](docs/Model/SfvbCommsUnreferencedResponse.md)
- [SfvbCompileRequest](docs/Model/SfvbCompileRequest.md)
- [SfvbCompileResponse](docs/Model/SfvbCompileResponse.md)
- [SfvbContainerResponse](docs/Model/SfvbContainerResponse.md)
- [SfvbContainerRevertRequest](docs/Model/SfvbContainerRevertRequest.md)
- [SfvbContainerVersion](docs/Model/SfvbContainerVersion.md)
- [SfvbContainerVersionsResponse](docs/Model/SfvbContainerVersionsResponse.md)
- [SfvbContainerWriteRequest](docs/Model/SfvbContainerWriteRequest.md)
- [SfvbContentTranslation](docs/Model/SfvbContentTranslation.md)
- [SfvbContentTranslationBatchRequest](docs/Model/SfvbContentTranslationBatchRequest.md)
- [SfvbContentTranslationBatchResponse](docs/Model/SfvbContentTranslationBatchResponse.md)
- [SfvbContentTranslationBatchRow](docs/Model/SfvbContentTranslationBatchRow.md)
- [SfvbContentTranslationBatchRowResult](docs/Model/SfvbContentTranslationBatchRowResult.md)
- [SfvbContentTranslationField](docs/Model/SfvbContentTranslationField.md)
- [SfvbContentTranslationWriteRequest](docs/Model/SfvbContentTranslationWriteRequest.md)
- [SfvbContentTranslationsResponse](docs/Model/SfvbContentTranslationsResponse.md)
- [SfvbCoupon](docs/Model/SfvbCoupon.md)
- [SfvbCouponHistoryEntry](docs/Model/SfvbCouponHistoryEntry.md)
- [SfvbCouponHistoryResponse](docs/Model/SfvbCouponHistoryResponse.md)
- [SfvbCouponItemBatchCouponResult](docs/Model/SfvbCouponItemBatchCouponResult.md)
- [SfvbCouponItemBatchOperation](docs/Model/SfvbCouponItemBatchOperation.md)
- [SfvbCouponItemBatchRequest](docs/Model/SfvbCouponItemBatchRequest.md)
- [SfvbCouponItemBatchResponse](docs/Model/SfvbCouponItemBatchResponse.md)
- [SfvbCouponItemBatchRow](docs/Model/SfvbCouponItemBatchRow.md)
- [SfvbCouponItemCheck](docs/Model/SfvbCouponItemCheck.md)
- [SfvbCouponItemGroup](docs/Model/SfvbCouponItemGroup.md)
- [SfvbCouponResponse](docs/Model/SfvbCouponResponse.md)
- [SfvbCouponWrite](docs/Model/SfvbCouponWrite.md)
- [SfvbCouponsResponse](docs/Model/SfvbCouponsResponse.md)
- [SfvbDocsGap](docs/Model/SfvbDocsGap.md)
- [SfvbDocsGapReport](docs/Model/SfvbDocsGapReport.md)
- [SfvbDocsGapReportGap](docs/Model/SfvbDocsGapReportGap.md)
- [SfvbElement](docs/Model/SfvbElement.md)
- [SfvbElementSchemaResponse](docs/Model/SfvbElementSchemaResponse.md)
- [SfvbElementsResponse](docs/Model/SfvbElementsResponse.md)
- [SfvbEmail](docs/Model/SfvbEmail.md)
- [SfvbEmailRenderRequest](docs/Model/SfvbEmailRenderRequest.md)
- [SfvbEmailRenderResponse](docs/Model/SfvbEmailRenderResponse.md)
- [SfvbEmailRenderSms](docs/Model/SfvbEmailRenderSms.md)
- [SfvbEmailReviewRequest](docs/Model/SfvbEmailReviewRequest.md)
- [SfvbEmailUpdateRequest](docs/Model/SfvbEmailUpdateRequest.md)
- [SfvbErrorDetail](docs/Model/SfvbErrorDetail.md)
- [SfvbEvent](docs/Model/SfvbEvent.md)
- [SfvbEventsAuthRequest](docs/Model/SfvbEventsAuthRequest.md)
- [SfvbEventsAuthResponse](docs/Model/SfvbEventsAuthResponse.md)
- [SfvbEventsResponse](docs/Model/SfvbEventsResponse.md)
- [SfvbExperiment](docs/Model/SfvbExperiment.md)
- [SfvbExperimentEndRequest](docs/Model/SfvbExperimentEndRequest.md)
- [SfvbExperimentObjective](docs/Model/SfvbExperimentObjective.md)
- [SfvbExperimentObjectivesResponse](docs/Model/SfvbExperimentObjectivesResponse.md)
- [SfvbExperimentStartRequest](docs/Model/SfvbExperimentStartRequest.md)
- [SfvbExperimentStartVariation](docs/Model/SfvbExperimentStartVariation.md)
- [SfvbExperimentVariationUpdateRequest](docs/Model/SfvbExperimentVariationUpdateRequest.md)
- [SfvbExperimentsResponse](docs/Model/SfvbExperimentsResponse.md)
- [SfvbFileContentResponse](docs/Model/SfvbFileContentResponse.md)
- [SfvbFileContentResult](docs/Model/SfvbFileContentResult.md)
- [SfvbFileEntry](docs/Model/SfvbFileEntry.md)
- [SfvbFileRevertRequest](docs/Model/SfvbFileRevertRequest.md)
- [SfvbFileSearchRequest](docs/Model/SfvbFileSearchRequest.md)
- [SfvbFileSearchResponse](docs/Model/SfvbFileSearchResponse.md)
- [SfvbFileUploadRequest](docs/Model/SfvbFileUploadRequest.md)
- [SfvbFileUploadUrlResponse](docs/Model/SfvbFileUploadUrlResponse.md)
- [SfvbFileVersion](docs/Model/SfvbFileVersion.md)
- [SfvbFileVersionsResponse](docs/Model/SfvbFileVersionsResponse.md)
- [SfvbFileWriteRequest](docs/Model/SfvbFileWriteRequest.md)
- [SfvbFileWriteResponse](docs/Model/SfvbFileWriteResponse.md)
- [SfvbFilesContentRequest](docs/Model/SfvbFilesContentRequest.md)
- [SfvbFilesContentResponse](docs/Model/SfvbFilesContentResponse.md)
- [SfvbFilesResponse](docs/Model/SfvbFilesResponse.md)
- [SfvbFlow](docs/Model/SfvbFlow.md)
- [SfvbFlowBackfillRequest](docs/Model/SfvbFlowBackfillRequest.md)
- [SfvbFlowBackfillResponse](docs/Model/SfvbFlowBackfillResponse.md)
- [SfvbFlowStatusRequest](docs/Model/SfvbFlowStatusRequest.md)
- [SfvbFlowWriteRequest](docs/Model/SfvbFlowWriteRequest.md)
- [SfvbFlowsResponse](docs/Model/SfvbFlowsResponse.md)
- [SfvbI18nGlossary](docs/Model/SfvbI18nGlossary.md)
- [SfvbI18nGlossaryRequest](docs/Model/SfvbI18nGlossaryRequest.md)
- [SfvbI18nLanguage](docs/Model/SfvbI18nLanguage.md)
- [SfvbI18nLanguageEnableRequest](docs/Model/SfvbI18nLanguageEnableRequest.md)
- [SfvbI18nLanguagesResponse](docs/Model/SfvbI18nLanguagesResponse.md)
- [SfvbI18nMachineTranslationsResponse](docs/Model/SfvbI18nMachineTranslationsResponse.md)
- [SfvbI18nMessage](docs/Model/SfvbI18nMessage.md)
- [SfvbI18nMessageValue](docs/Model/SfvbI18nMessageValue.md)
- [SfvbI18nMessageWriteRequest](docs/Model/SfvbI18nMessageWriteRequest.md)
- [SfvbI18nMessagesResponse](docs/Model/SfvbI18nMessagesResponse.md)
- [SfvbI18nResetResponse](docs/Model/SfvbI18nResetResponse.md)
- [SfvbI18nTranslation](docs/Model/SfvbI18nTranslation.md)
- [SfvbItemAttribute](docs/Model/SfvbItemAttribute.md)
- [SfvbItemAttributeBatchRequest](docs/Model/SfvbItemAttributeBatchRequest.md)
- [SfvbItemAttributeBatchResponse](docs/Model/SfvbItemAttributeBatchResponse.md)
- [SfvbItemAttributeBatchRow](docs/Model/SfvbItemAttributeBatchRow.md)
- [SfvbItemAttributeBatchRowResult](docs/Model/SfvbItemAttributeBatchRowResult.md)
- [SfvbItemAttributeUpdate](docs/Model/SfvbItemAttributeUpdate.md)
- [SfvbItemAttributeUpdateRequest](docs/Model/SfvbItemAttributeUpdateRequest.md)
- [SfvbItemChildCreateRequest](docs/Model/SfvbItemChildCreateRequest.md)
- [SfvbItemChildCreateResponse](docs/Model/SfvbItemChildCreateResponse.md)
- [SfvbItemContainer](docs/Model/SfvbItemContainer.md)
- [SfvbItemContainersResponse](docs/Model/SfvbItemContainersResponse.md)
- [SfvbItemContentRequest](docs/Model/SfvbItemContentRequest.md)
- [SfvbItemDefaultPageRequest](docs/Model/SfvbItemDefaultPageRequest.md)
- [SfvbItemDefaultPageResponse](docs/Model/SfvbItemDefaultPageResponse.md)
- [SfvbItemDefaultPageResult](docs/Model/SfvbItemDefaultPageResult.md)
- [SfvbItemDefaultPageRow](docs/Model/SfvbItemDefaultPageRow.md)
- [SfvbItemMultimedia](docs/Model/SfvbItemMultimedia.md)
- [SfvbItemMultimediaDescriptionRequest](docs/Model/SfvbItemMultimediaDescriptionRequest.md)
- [SfvbItemMultimediaRequest](docs/Model/SfvbItemMultimediaRequest.md)
- [SfvbItemPageAssignment](docs/Model/SfvbItemPageAssignment.md)
- [SfvbItemPages](docs/Model/SfvbItemPages.md)
- [SfvbItemPreorder](docs/Model/SfvbItemPreorder.md)
- [SfvbItemPreorderChange](docs/Model/SfvbItemPreorderChange.md)
- [SfvbItemPreorderChildRow](docs/Model/SfvbItemPreorderChildRow.md)
- [SfvbItemPreorderChildrenRequest](docs/Model/SfvbItemPreorderChildrenRequest.md)
- [SfvbItemPreorderListResponse](docs/Model/SfvbItemPreorderListResponse.md)
- [SfvbItemPreorderOption](docs/Model/SfvbItemPreorderOption.md)
- [SfvbItemPreorderRequest](docs/Model/SfvbItemPreorderRequest.md)
- [SfvbItemPricing](docs/Model/SfvbItemPricing.md)
- [SfvbItemPricingRequest](docs/Model/SfvbItemPricingRequest.md)
- [SfvbItemRelated](docs/Model/SfvbItemRelated.md)
- [SfvbItemRelatedItem](docs/Model/SfvbItemRelatedItem.md)
- [SfvbItemRelatedRequest](docs/Model/SfvbItemRelatedRequest.md)
- [SfvbItemResponse](docs/Model/SfvbItemResponse.md)
- [SfvbItemSeo](docs/Model/SfvbItemSeo.md)
- [SfvbItemSeoRequest](docs/Model/SfvbItemSeoRequest.md)
- [SfvbItemTags](docs/Model/SfvbItemTags.md)
- [SfvbItemTranslation](docs/Model/SfvbItemTranslation.md)
- [SfvbItemTranslationBatchRequest](docs/Model/SfvbItemTranslationBatchRequest.md)
- [SfvbItemTranslationBatchResponse](docs/Model/SfvbItemTranslationBatchResponse.md)
- [SfvbItemTranslationBatchRow](docs/Model/SfvbItemTranslationBatchRow.md)
- [SfvbItemTranslationBatchRowResult](docs/Model/SfvbItemTranslationBatchRowResult.md)
- [SfvbItemTranslationField](docs/Model/SfvbItemTranslationField.md)
- [SfvbItemTranslationWriteRequest](docs/Model/SfvbItemTranslationWriteRequest.md)
- [SfvbItemTranslationsResponse](docs/Model/SfvbItemTranslationsResponse.md)
- [SfvbItemVariationAxis](docs/Model/SfvbItemVariationAxis.md)
- [SfvbItemVariationChange](docs/Model/SfvbItemVariationChange.md)
- [SfvbItemVariationChangeResult](docs/Model/SfvbItemVariationChangeResult.md)
- [SfvbItemVariationChild](docs/Model/SfvbItemVariationChild.md)
- [SfvbItemVariationCombination](docs/Model/SfvbItemVariationCombination.md)
- [SfvbItemVariationOption](docs/Model/SfvbItemVariationOption.md)
- [SfvbItemVariationValue](docs/Model/SfvbItemVariationValue.md)
- [SfvbItemVariations](docs/Model/SfvbItemVariations.md)
- [SfvbItemVariationsRequest](docs/Model/SfvbItemVariationsRequest.md)
- [SfvbItemVariationsResponse](docs/Model/SfvbItemVariationsResponse.md)
- [SfvbItemVolumeDiscount](docs/Model/SfvbItemVolumeDiscount.md)
- [SfvbLibraryAiReview](docs/Model/SfvbLibraryAiReview.md)
- [SfvbLibraryContentManifest](docs/Model/SfvbLibraryContentManifest.md)
- [SfvbLibraryDeleteResult](docs/Model/SfvbLibraryDeleteResult.md)
- [SfvbLibraryEntry](docs/Model/SfvbLibraryEntry.md)
- [SfvbLibraryEntryRequest](docs/Model/SfvbLibraryEntryRequest.md)
- [SfvbLibraryFacet](docs/Model/SfvbLibraryFacet.md)
- [SfvbLibraryHistoryEntry](docs/Model/SfvbLibraryHistoryEntry.md)
- [SfvbLibraryHistoryResponse](docs/Model/SfvbLibraryHistoryResponse.md)
- [SfvbLibraryInstallConflict](docs/Model/SfvbLibraryInstallConflict.md)
- [SfvbLibraryInstallReceipt](docs/Model/SfvbLibraryInstallReceipt.md)
- [SfvbLibraryInstallRecord](docs/Model/SfvbLibraryInstallRecord.md)
- [SfvbLibraryInstallRequest](docs/Model/SfvbLibraryInstallRequest.md)
- [SfvbLibraryInstallsResponse](docs/Model/SfvbLibraryInstallsResponse.md)
- [SfvbLibraryManifestFinding](docs/Model/SfvbLibraryManifestFinding.md)
- [SfvbLibraryParameter](docs/Model/SfvbLibraryParameter.md)
- [SfvbLibraryPublishRequest](docs/Model/SfvbLibraryPublishRequest.md)
- [SfvbLibraryResponse](docs/Model/SfvbLibraryResponse.md)
- [SfvbLibraryScreenshotRequest](docs/Model/SfvbLibraryScreenshotRequest.md)
- [SfvbLibraryShareRequest](docs/Model/SfvbLibraryShareRequest.md)
- [SfvbLibraryShareTarget](docs/Model/SfvbLibraryShareTarget.md)
- [SfvbLibraryShareTargetsResponse](docs/Model/SfvbLibraryShareTargetsResponse.md)
- [SfvbLibraryTaxonomy](docs/Model/SfvbLibraryTaxonomy.md)
- [SfvbLibraryTaxonomyCatalog](docs/Model/SfvbLibraryTaxonomyCatalog.md)
- [SfvbLibraryTaxonomyDimension](docs/Model/SfvbLibraryTaxonomyDimension.md)
- [SfvbLibraryTaxonomyTag](docs/Model/SfvbLibraryTaxonomyTag.md)
- [SfvbLibraryUnshareResult](docs/Model/SfvbLibraryUnshareResult.md)
- [SfvbMenu](docs/Model/SfvbMenu.md)
- [SfvbMenuItem](docs/Model/SfvbMenuItem.md)
- [SfvbMenuWriteRequest](docs/Model/SfvbMenuWriteRequest.md)
- [SfvbMenusResponse](docs/Model/SfvbMenusResponse.md)
- [SfvbNotFoundEntry](docs/Model/SfvbNotFoundEntry.md)
- [SfvbNotFoundEntryResponse](docs/Model/SfvbNotFoundEntryResponse.md)
- [SfvbNotFoundHit](docs/Model/SfvbNotFoundHit.md)
- [SfvbNotFoundPage](docs/Model/SfvbNotFoundPage.md)
- [SfvbNotFoundResponse](docs/Model/SfvbNotFoundResponse.md)
- [SfvbNotFoundSummary](docs/Model/SfvbNotFoundSummary.md)
- [SfvbOrderAnalyticsEvent](docs/Model/SfvbOrderAnalyticsEvent.md)
- [SfvbOrderIdentityCheck](docs/Model/SfvbOrderIdentityCheck.md)
- [SfvbOrderPageView](docs/Model/SfvbOrderPageView.md)
- [SfvbOrderPageViewHistoryResponse](docs/Model/SfvbOrderPageViewHistoryResponse.md)
- [SfvbOrderPageViewHistorySummary](docs/Model/SfvbOrderPageViewHistorySummary.md)
- [SfvbOrderPageViewParam](docs/Model/SfvbOrderPageViewParam.md)
- [SfvbPageAttribute](docs/Model/SfvbPageAttribute.md)
- [SfvbPageAttributeUpdate](docs/Model/SfvbPageAttributeUpdate.md)
- [SfvbPageAttributeUpdateRequest](docs/Model/SfvbPageAttributeUpdateRequest.md)
- [SfvbPageBlogPostSelector](docs/Model/SfvbPageBlogPostSelector.md)
- [SfvbPageBlogPostsRequest](docs/Model/SfvbPageBlogPostsRequest.md)
- [SfvbPageBlogPostsResponse](docs/Model/SfvbPageBlogPostsResponse.md)
- [SfvbPageCreateRequest](docs/Model/SfvbPageCreateRequest.md)
- [SfvbPageDuplicateRequest](docs/Model/SfvbPageDuplicateRequest.md)
- [SfvbPageItem](docs/Model/SfvbPageItem.md)
- [SfvbPageItemSelector](docs/Model/SfvbPageItemSelector.md)
- [SfvbPageItemsAddRequest](docs/Model/SfvbPageItemsAddRequest.md)
- [SfvbPageItemsRemoveRequest](docs/Model/SfvbPageItemsRemoveRequest.md)
- [SfvbPageItemsResponse](docs/Model/SfvbPageItemsResponse.md)
- [SfvbPageListResponse](docs/Model/SfvbPageListResponse.md)
- [SfvbPageMoveRequest](docs/Model/SfvbPageMoveRequest.md)
- [SfvbPageMoveResponse](docs/Model/SfvbPageMoveResponse.md)
- [SfvbPageMultimedia](docs/Model/SfvbPageMultimedia.md)
- [SfvbPageMultimediaRequest](docs/Model/SfvbPageMultimediaRequest.md)
- [SfvbPageRefreshRequest](docs/Model/SfvbPageRefreshRequest.md)
- [SfvbPageRefreshResponse](docs/Model/SfvbPageRefreshResponse.md)
- [SfvbPageResponse](docs/Model/SfvbPageResponse.md)
- [SfvbPageSelectors](docs/Model/SfvbPageSelectors.md)
- [SfvbPageSettingsRequest](docs/Model/SfvbPageSettingsRequest.md)
- [SfvbPageSummary](docs/Model/SfvbPageSummary.md)
- [SfvbPostcardAddress](docs/Model/SfvbPostcardAddress.md)
- [SfvbPostcardCard](docs/Model/SfvbPostcardCard.md)
- [SfvbPostcardProofRequest](docs/Model/SfvbPostcardProofRequest.md)
- [SfvbPostcardProofResponse](docs/Model/SfvbPostcardProofResponse.md)
- [SfvbPostcardTrackingResponse](docs/Model/SfvbPostcardTrackingResponse.md)
- [SfvbPreviewAccessRequest](docs/Model/SfvbPreviewAccessRequest.md)
- [SfvbPreviewAccessResponse](docs/Model/SfvbPreviewAccessResponse.md)
- [SfvbPreviewSessionRequest](docs/Model/SfvbPreviewSessionRequest.md)
- [SfvbPreviewSessionResponse](docs/Model/SfvbPreviewSessionResponse.md)
- [SfvbPreviewTrackingHtmlRequest](docs/Model/SfvbPreviewTrackingHtmlRequest.md)
- [SfvbPreviewUrlResponse](docs/Model/SfvbPreviewUrlResponse.md)
- [SfvbRecording](docs/Model/SfvbRecording.md)
- [SfvbRecordingEvent](docs/Model/SfvbRecordingEvent.md)
- [SfvbRecordingEventsResponse](docs/Model/SfvbRecordingEventsResponse.md)
- [SfvbRecordingPageView](docs/Model/SfvbRecordingPageView.md)
- [SfvbRecordingParameter](docs/Model/SfvbRecordingParameter.md)
- [SfvbRecordingResponse](docs/Model/SfvbRecordingResponse.md)
- [SfvbRecordingSettings](docs/Model/SfvbRecordingSettings.md)
- [SfvbRecordingSettingsRequest](docs/Model/SfvbRecordingSettingsRequest.md)
- [SfvbRecordingSettingsResponse](docs/Model/SfvbRecordingSettingsResponse.md)
- [SfvbRedirect](docs/Model/SfvbRedirect.md)
- [SfvbRedirectCheckResponse](docs/Model/SfvbRedirectCheckResponse.md)
- [SfvbRedirectDeleteRequest](docs/Model/SfvbRedirectDeleteRequest.md)
- [SfvbRedirectDeleteResponse](docs/Model/SfvbRedirectDeleteResponse.md)
- [SfvbRedirectDeleteRow](docs/Model/SfvbRedirectDeleteRow.md)
- [SfvbRedirectDeleteRowResult](docs/Model/SfvbRedirectDeleteRowResult.md)
- [SfvbRedirectImportRequest](docs/Model/SfvbRedirectImportRequest.md)
- [SfvbRedirectImportResponse](docs/Model/SfvbRedirectImportResponse.md)
- [SfvbRedirectImportRow](docs/Model/SfvbRedirectImportRow.md)
- [SfvbRedirectImportRowResult](docs/Model/SfvbRedirectImportRowResult.md)
- [SfvbRedirectRequest](docs/Model/SfvbRedirectRequest.md)
- [SfvbRedirectResolveBatchRequest](docs/Model/SfvbRedirectResolveBatchRequest.md)
- [SfvbRedirectResolveBatchResponse](docs/Model/SfvbRedirectResolveBatchResponse.md)
- [SfvbRedirectResolveResponse](docs/Model/SfvbRedirectResolveResponse.md)
- [SfvbRedirectResolveStep](docs/Model/SfvbRedirectResolveStep.md)
- [SfvbRedirectResponse](docs/Model/SfvbRedirectResponse.md)
- [SfvbRedirectsResponse](docs/Model/SfvbRedirectsResponse.md)
- [SfvbRenderRequest](docs/Model/SfvbRenderRequest.md)
- [SfvbRenderResponse](docs/Model/SfvbRenderResponse.md)
- [SfvbRobotsTxt](docs/Model/SfvbRobotsTxt.md)
- [SfvbSearchFacet](docs/Model/SfvbSearchFacet.md)
- [SfvbSearchFacetUpdate](docs/Model/SfvbSearchFacetUpdate.md)
- [SfvbSearchFacetsRequest](docs/Model/SfvbSearchFacetsRequest.md)
- [SfvbSearchFacetsResponse](docs/Model/SfvbSearchFacetsResponse.md)
- [SfvbSecretHandle](docs/Model/SfvbSecretHandle.md)
- [SfvbSecretKind](docs/Model/SfvbSecretKind.md)
- [SfvbSecretKindsResponse](docs/Model/SfvbSecretKindsResponse.md)
- [SfvbSecretRequest](docs/Model/SfvbSecretRequest.md)
- [SfvbSecretRequestCreate](docs/Model/SfvbSecretRequestCreate.md)
- [SfvbSecretRequestsResponse](docs/Model/SfvbSecretRequestsResponse.md)
- [SfvbSecretSink](docs/Model/SfvbSecretSink.md)
- [SfvbSequence](docs/Model/SfvbSequence.md)
- [SfvbSequenceBranch](docs/Model/SfvbSequenceBranch.md)
- [SfvbSequenceStep](docs/Model/SfvbSequenceStep.md)
- [SfvbSequenceStepCreateRequest](docs/Model/SfvbSequenceStepCreateRequest.md)
- [SfvbSequenceStepCreateResponse](docs/Model/SfvbSequenceStepCreateResponse.md)
- [SfvbSequenceStepDeleteResponse](docs/Model/SfvbSequenceStepDeleteResponse.md)
- [SfvbSequenceStepMoveRequest](docs/Model/SfvbSequenceStepMoveRequest.md)
- [SfvbSequenceStepMoveResponse](docs/Model/SfvbSequenceStepMoveResponse.md)
- [SfvbSequenceStepUpdateRequest](docs/Model/SfvbSequenceStepUpdateRequest.md)
- [SfvbSequenceStepUpdateResponse](docs/Model/SfvbSequenceStepUpdateResponse.md)
- [SfvbServerLog](docs/Model/SfvbServerLog.md)
- [SfvbServerLogDetail](docs/Model/SfvbServerLogDetail.md)
- [SfvbServerLogEntry](docs/Model/SfvbServerLogEntry.md)
- [SfvbServerLogsResponse](docs/Model/SfvbServerLogsResponse.md)
- [SfvbSiteAttribute](docs/Model/SfvbSiteAttribute.md)
- [SfvbSiteAttributeUpdate](docs/Model/SfvbSiteAttributeUpdate.md)
- [SfvbSiteAttributeUpdateRequest](docs/Model/SfvbSiteAttributeUpdateRequest.md)
- [SfvbSiteAttributesResponse](docs/Model/SfvbSiteAttributesResponse.md)
- [SfvbSiteSeo](docs/Model/SfvbSiteSeo.md)
- [SfvbSiteSeoChange](docs/Model/SfvbSiteSeoChange.md)
- [SfvbSiteSeoRequest](docs/Model/SfvbSiteSeoRequest.md)
- [SfvbSitemap](docs/Model/SfvbSitemap.md)
- [SfvbSitemapFile](docs/Model/SfvbSitemapFile.md)
- [SfvbSitemapsResponse](docs/Model/SfvbSitemapsResponse.md)
- [SfvbSmartAttribution](docs/Model/SfvbSmartAttribution.md)
- [SfvbSmartAttributionPlatform](docs/Model/SfvbSmartAttributionPlatform.md)
- [SfvbSmartAttributionRecognizedSource](docs/Model/SfvbSmartAttributionRecognizedSource.md)
- [SfvbSmartAttributionRequest](docs/Model/SfvbSmartAttributionRequest.md)
- [SfvbStepCounts](docs/Model/SfvbStepCounts.md)
- [SfvbStepDispatchLog](docs/Model/SfvbStepDispatchLog.md)
- [SfvbStepDispatchLogsResponse](docs/Model/SfvbStepDispatchLogsResponse.md)
- [SfvbStorefront](docs/Model/SfvbStorefront.md)
- [SfvbStorefrontsResponse](docs/Model/SfvbStorefrontsResponse.md)
- [SfvbTemplate](docs/Model/SfvbTemplate.md)
- [SfvbTemplateResolveCandidate](docs/Model/SfvbTemplateResolveCandidate.md)
- [SfvbTemplateResolvePath](docs/Model/SfvbTemplateResolvePath.md)
- [SfvbTemplateResolveResponse](docs/Model/SfvbTemplateResolveResponse.md)
- [SfvbTemplatesResponse](docs/Model/SfvbTemplatesResponse.md)
- [SfvbTestOrder](docs/Model/SfvbTestOrder.md)
- [SfvbTestOrdersResponse](docs/Model/SfvbTestOrdersResponse.md)
- [SfvbTheme](docs/Model/SfvbTheme.md)
- [SfvbThemeAttribute](docs/Model/SfvbThemeAttribute.md)
- [SfvbThemeAttributeUpdate](docs/Model/SfvbThemeAttributeUpdate.md)
- [SfvbThemeAttributeUpdateRequest](docs/Model/SfvbThemeAttributeUpdateRequest.md)
- [SfvbThemeAttributesResponse](docs/Model/SfvbThemeAttributesResponse.md)
- [SfvbThemeChangeLogEntry](docs/Model/SfvbThemeChangeLogEntry.md)
- [SfvbThemeDuplicateRequest](docs/Model/SfvbThemeDuplicateRequest.md)
- [SfvbThemeFont](docs/Model/SfvbThemeFont.md)
- [SfvbThemeFontFamily](docs/Model/SfvbThemeFontFamily.md)
- [SfvbThemeJobResponse](docs/Model/SfvbThemeJobResponse.md)
- [SfvbThemeUpgradeCheckResponse](docs/Model/SfvbThemeUpgradeCheckResponse.md)
- [SfvbThemesResponse](docs/Model/SfvbThemesResponse.md)
- [SfvbTrackingAdvanced](docs/Model/SfvbTrackingAdvanced.md)
- [SfvbTrackingAdvancedRequest](docs/Model/SfvbTrackingAdvancedRequest.md)
- [SfvbTrackingChange](docs/Model/SfvbTrackingChange.md)
- [SfvbTrackingCheckPlan](docs/Model/SfvbTrackingCheckPlan.md)
- [SfvbTrackingCheckPlanEvent](docs/Model/SfvbTrackingCheckPlanEvent.md)
- [SfvbTrackingCheckPlanGate](docs/Model/SfvbTrackingCheckPlanGate.md)
- [SfvbTrackingCheckPlanProvider](docs/Model/SfvbTrackingCheckPlanProvider.md)
- [SfvbTrackingCheckPlanRequest](docs/Model/SfvbTrackingCheckPlanRequest.md)
- [SfvbTrackingCheckPlanServerSide](docs/Model/SfvbTrackingCheckPlanServerSide.md)
- [SfvbTrackingCheckPlanUnchecked](docs/Model/SfvbTrackingCheckPlanUnchecked.md)
- [SfvbTrackingHtml](docs/Model/SfvbTrackingHtml.md)
- [SfvbTrackingHtmlRenderRequest](docs/Model/SfvbTrackingHtmlRenderRequest.md)
- [SfvbTrackingHtmlRenderResponse](docs/Model/SfvbTrackingHtmlRenderResponse.md)
- [SfvbTrackingHtmlRequest](docs/Model/SfvbTrackingHtmlRequest.md)
- [SfvbTrackingHtmlResponse](docs/Model/SfvbTrackingHtmlResponse.md)
- [SfvbTrackingPrivacy](docs/Model/SfvbTrackingPrivacy.md)
- [SfvbTrackingPrivacyRequest](docs/Model/SfvbTrackingPrivacyRequest.md)
- [SfvbTrackingProvider](docs/Model/SfvbTrackingProvider.md)
- [SfvbTrackingProviderConsent](docs/Model/SfvbTrackingProviderConsent.md)
- [SfvbTrackingProviderEvent](docs/Model/SfvbTrackingProviderEvent.md)
- [SfvbTrackingProviderField](docs/Model/SfvbTrackingProviderField.md)
- [SfvbTrackingProviderOauth](docs/Model/SfvbTrackingProviderOauth.md)
- [SfvbTrackingProviderRequest](docs/Model/SfvbTrackingProviderRequest.md)
- [SfvbTrackingProviderSecrets](docs/Model/SfvbTrackingProviderSecrets.md)
- [SfvbTrackingProvidersResponse](docs/Model/SfvbTrackingProvidersResponse.md)
- [SfvbTrackingSettingsResponse](docs/Model/SfvbTrackingSettingsResponse.md)
- [SfvbTrackingWholesaleTier](docs/Model/SfvbTrackingWholesaleTier.md)
- [SfvbTransactionalChange](docs/Model/SfvbTransactionalChange.md)
- [SfvbTransactionalDeliveryOption](docs/Model/SfvbTransactionalDeliveryOption.md)
- [SfvbTransactionalEmail](docs/Model/SfvbTransactionalEmail.md)
- [SfvbTransactionalEmailDetail](docs/Model/SfvbTransactionalEmailDetail.md)
- [SfvbTransactionalEmailResponse](docs/Model/SfvbTransactionalEmailResponse.md)
- [SfvbTransactionalEmailUpdateRequest](docs/Model/SfvbTransactionalEmailUpdateRequest.md)
- [SfvbTransactionalEmailsResponse](docs/Model/SfvbTransactionalEmailsResponse.md)
- [SfvbTransactionalSender](docs/Model/SfvbTransactionalSender.md)
- [SfvbTransactionalSms](docs/Model/SfvbTransactionalSms.md)
- [SfvbUpsellItemLogic](docs/Model/SfvbUpsellItemLogic.md)
- [SfvbUpsellItemLogicItem](docs/Model/SfvbUpsellItemLogicItem.md)
- [SfvbUpsellOffer](docs/Model/SfvbUpsellOffer.md)
- [SfvbUpsellOffersResponse](docs/Model/SfvbUpsellOffersResponse.md)
- [SfvbUpsellPath](docs/Model/SfvbUpsellPath.md)
- [SfvbUpsellPathDuplicateRequest](docs/Model/SfvbUpsellPathDuplicateRequest.md)
- [SfvbUpsellPathMoveRequest](docs/Model/SfvbUpsellPathMoveRequest.md)
- [SfvbUpsellPathsResponse](docs/Model/SfvbUpsellPathsResponse.md)
- [SfvbUpsellStats](docs/Model/SfvbUpsellStats.md)
- [SfvbUpsellStep](docs/Model/SfvbUpsellStep.md)
- [SfvbUpsellStepOffer](docs/Model/SfvbUpsellStepOffer.md)
- [SfvbUpsellTowerData](docs/Model/SfvbUpsellTowerData.md)
- [SfvbUpsellVariation](docs/Model/SfvbUpsellVariation.md)
- [SfvbUtmShortcode](docs/Model/SfvbUtmShortcode.md)
- [SfvbUtmShortcodeRequest](docs/Model/SfvbUtmShortcodeRequest.md)
- [SfvbUtmShortcodesResponse](docs/Model/SfvbUtmShortcodesResponse.md)
- [SfvbValidateRequest](docs/Model/SfvbValidateRequest.md)
- [SfvbValidationResponse](docs/Model/SfvbValidationResponse.md)
- [SfvbVelocityValidateRequest](docs/Model/SfvbVelocityValidateRequest.md)
- [SfvbVersionResponse](docs/Model/SfvbVersionResponse.md)
- [SfvbWhoamiResponse](docs/Model/SfvbWhoamiResponse.md)
- [SfvbWidgetIdsResponse](docs/Model/SfvbWidgetIdsResponse.md)
- [SimpleValue](docs/Model/SimpleValue.md)
- [SingleSignOnAuthorizeRequest](docs/Model/SingleSignOnAuthorizeRequest.md)
- [SingleSignOnAuthorizeResponse](docs/Model/SingleSignOnAuthorizeResponse.md)
- [SingleSignOnTokenRequest](docs/Model/SingleSignOnTokenRequest.md)
- [SingleSignOnTokenResponse](docs/Model/SingleSignOnTokenResponse.md)
- [SovosConfig](docs/Model/SovosConfig.md)
- [StateProvince](docs/Model/StateProvince.md)
- [StepWaiting](docs/Model/StepWaiting.md)
- [StoreFront](docs/Model/StoreFront.md)
- [StoreFrontPageContentAttribute](docs/Model/StoreFrontPageContentAttribute.md)
- [StoreFrontsResponse](docs/Model/StoreFrontsResponse.md)
- [TaxCity](docs/Model/TaxCity.md)
- [TaxCloudConfig](docs/Model/TaxCloudConfig.md)
- [TaxCountry](docs/Model/TaxCountry.md)
- [TaxCountryCode](docs/Model/TaxCountryCode.md)
- [TaxCounty](docs/Model/TaxCounty.md)
- [TaxJarConfig](docs/Model/TaxJarConfig.md)
- [TaxPostalCode](docs/Model/TaxPostalCode.md)
- [TaxProviderActivateResult](docs/Model/TaxProviderActivateResult.md)
- [TaxProviderAnrok](docs/Model/TaxProviderAnrok.md)
- [TaxProviderAnrokProduct](docs/Model/TaxProviderAnrokProduct.md)
- [TaxProviderAnrokTestResult](docs/Model/TaxProviderAnrokTestResult.md)
- [TaxProviderAvalara](docs/Model/TaxProviderAvalara.md)
- [TaxProviderAvalaraCompaniesResult](docs/Model/TaxProviderAvalaraCompaniesResult.md)
- [TaxProviderAvalaraCompany](docs/Model/TaxProviderAvalaraCompany.md)
- [TaxProviderSelf](docs/Model/TaxProviderSelf.md)
- [TaxProviderSelfCountriesResponse](docs/Model/TaxProviderSelfCountriesResponse.md)
- [TaxProviderSelfRegionsResponse](docs/Model/TaxProviderSelfRegionsResponse.md)
- [TaxProviderSovos](docs/Model/TaxProviderSovos.md)
- [TaxProviderTaxCloud](docs/Model/TaxProviderTaxCloud.md)
- [TaxProviderTaxJar](docs/Model/TaxProviderTaxJar.md)
- [TaxProviderTestResult](docs/Model/TaxProviderTestResult.md)
- [TaxProviderUltraCart](docs/Model/TaxProviderUltraCart.md)
- [TaxProviderUltraCartState](docs/Model/TaxProviderUltraCartState.md)
- [TaxProvidersResponse](docs/Model/TaxProvidersResponse.md)
- [TaxState](docs/Model/TaxState.md)
- [TaxStateCode](docs/Model/TaxStateCode.md)
- [TempMultimedia](docs/Model/TempMultimedia.md)
- [TempMultimediaResponse](docs/Model/TempMultimediaResponse.md)
- [ThumbnailParametersRequest](docs/Model/ThumbnailParametersRequest.md)
- [ThumbnailParametersResponse](docs/Model/ThumbnailParametersResponse.md)
- [TimelineSummary](docs/Model/TimelineSummary.md)
- [TransactionEmail](docs/Model/TransactionEmail.md)
- [TransactionEmailListResponse](docs/Model/TransactionEmailListResponse.md)
- [TransactionEmailOption](docs/Model/TransactionEmailOption.md)
- [TransactionEmailResponse](docs/Model/TransactionEmailResponse.md)
- [Twilio](docs/Model/Twilio.md)
- [TwilioResponse](docs/Model/TwilioResponse.md)
- [TwiliosResponse](docs/Model/TwiliosResponse.md)
- [UltraCartConfig](docs/Model/UltraCartConfig.md)
- [UploadCouponCodesRequest](docs/Model/UploadCouponCodesRequest.md)
- [UploadCouponCodesResponse](docs/Model/UploadCouponCodesResponse.md)
- [User](docs/Model/User.md)
- [UserGroupMembership](docs/Model/UserGroupMembership.md)
- [UserLogin](docs/Model/UserLogin.md)
- [UserLoginsResponse](docs/Model/UserLoginsResponse.md)
- [UserResponse](docs/Model/UserResponse.md)
- [UsersResponse](docs/Model/UsersResponse.md)
- [VerificationRecord](docs/Model/VerificationRecord.md)
- [Warning](docs/Model/Warning.md)
- [Webhook](docs/Model/Webhook.md)
- [WebhookEventCategoriesResponse](docs/Model/WebhookEventCategoriesResponse.md)
- [WebhookEventCategory](docs/Model/WebhookEventCategory.md)
- [WebhookEventSubscription](docs/Model/WebhookEventSubscription.md)
- [WebhookLog](docs/Model/WebhookLog.md)
- [WebhookLogResponse](docs/Model/WebhookLogResponse.md)
- [WebhookLogSummariesResponse](docs/Model/WebhookLogSummariesResponse.md)
- [WebhookLogSummary](docs/Model/WebhookLogSummary.md)
- [WebhookReflow](docs/Model/WebhookReflow.md)
- [WebhookReflowResponse](docs/Model/WebhookReflowResponse.md)
- [WebhookResponse](docs/Model/WebhookResponse.md)
- [WebhooksResponse](docs/Model/WebhooksResponse.md)
- [Weight](docs/Model/Weight.md)
- [WorkflowAgentAuth](docs/Model/WorkflowAgentAuth.md)
- [WorkflowAgentAuthResponse](docs/Model/WorkflowAgentAuthResponse.md)
- [WorkflowAttachment](docs/Model/WorkflowAttachment.md)
- [WorkflowAttachmentUploadUrl](docs/Model/WorkflowAttachmentUploadUrl.md)
- [WorkflowAttachmentUploadUrlResponse](docs/Model/WorkflowAttachmentUploadUrlResponse.md)
- [WorkflowGroup](docs/Model/WorkflowGroup.md)
- [WorkflowGroupsResponse](docs/Model/WorkflowGroupsResponse.md)
- [WorkflowNote](docs/Model/WorkflowNote.md)
- [WorkflowTask](docs/Model/WorkflowTask.md)
- [WorkflowTaskHistory](docs/Model/WorkflowTaskHistory.md)
- [WorkflowTaskOpenCountResponse](docs/Model/WorkflowTaskOpenCountResponse.md)
- [WorkflowTaskResponse](docs/Model/WorkflowTaskResponse.md)
- [WorkflowTaskTagsResponse](docs/Model/WorkflowTaskTagsResponse.md)
- [WorkflowTasksRequest](docs/Model/WorkflowTasksRequest.md)
- [WorkflowTasksResponse](docs/Model/WorkflowTasksResponse.md)
- [WorkflowUser](docs/Model/WorkflowUser.md)
- [WorkflowUserResponse](docs/Model/WorkflowUserResponse.md)
- [WorkflowUsersResponse](docs/Model/WorkflowUsersResponse.md)
- [ZohoDeskTicketSummary](docs/Model/ZohoDeskTicketSummary.md)

## Authorization

### ultraCartBrowserApiKey

- **Type**: API key
- **API key parameter name**: x-ultracart-browser-key
- **Location**: HTTP header



### ultraCartOauth

- **Type**: `OAuth`
- **Flow**: `accessCode`
- **Authorization URL**: `https://secure.ultracart.com/rest/v2/oauth/authorize`
- **Scopes**: 
    - **affiliate_read**: Allows you to read affiliate information.
    - **affiliate_write**: Allows you to write affiliate information.
    - **auto_order_read**: Allows you to read auto order information.
    - **auto_order_write**: Allows you to write auto order information.
    - **channel_partner_read**: Allows you to read channel partner information.
    - **channel_partner_write**: Allows you to write channel partner information.
    - **checkout_read**: Allows you to read checkout information.
    - **checkout_write**: Allows you to write checkout information.
    - **configuration_read**: Allows you to read configuration information.
    - **configuration_write**: Allows you to write configuration information.
    - **conversation_read**: Allows you to read conversation information.
    - **conversation_write**: Allows you to write conversation information.
    - **coupon_read**: Allows you to read coupon information.
    - **coupon_write**: Allows you to write coupon information.
    - **customer_read**: Allows you to read customer information.
    - **customer_write**: Allows you to write customer information.
    - **fraud_read**: Allows you to read fraud information.
    - **fraud_write**: Allows you to write fraud information.
    - **fulfillment_read**: Allows you to read fulfillment information.
    - **fulfillment_write**: Allows you to write fulfillment information.
    - **gift_certificate_read**: Allows you to read gift certificate information.
    - **gift_certificate_write**: Allows you to write gift certificate information.
    - **integration_log_read**: Allows you to read integration log information.
    - **integration_log_write**: Allows you to write integration log information.
    - **order_read**: Allows you to read order information.
    - **order_write**: Allows you to write order information.
    - **item_read**: Allows you to read item information.
    - **item_write**: Allows you to write item information.
    - **storefront_read**: Allows you to read storefront information.
    - **storefront_write**: Allows you to write storefront information.
    - **tax_read**: Allows you to read tax configuration information.
    - **tax_write**: Allows you to write tax configuration information.
    - **webhook_read**: Allows you to read webhook information.
    - **webhook_write**: Allows you to write webhook information.
    - **ultrabooks_read**: 1 of 2 required to use UltraBooks
    - **ultrabooks_write**: 2 of 2 required to use UltraBooks
    - **user_read**: Allows you to read user information.
    - **user_write**: Allows you to write user information.
    - **workflow_read**: Allows you to read workflow information.
    - **workflow_write**: Allows you to write workflow information.


### ultraCartSimpleApiKey

- **Type**: API key
- **API key parameter name**: x-ultracart-simple-key
- **Location**: HTTP header


## Tests

To run the tests, use:

```bash
composer install
vendor/bin/phpunit
```

## Author

support@ultracart.com

## About this package

This PHP package is automatically generated by the [OpenAPI Generator](https://openapi-generator.tech) project:

- API version: `2.0.0`
- Build package: `org.openapitools.codegen.languages.PhpClientCodegen`





# CHANGE LOG
Not every change is committed to every SDK.

| Version | Date | Comments |
| --: | :-: | --- |
| 4.1.281 | 12/30/2026 | sfvb internal testing |
| 4.1.280 | 12/30/2026 | sfvb internal testing |
| 4.1.279 | 12/30/2026 | sfvb internal testing |
| 4.1.278 | 12/23/2026 | sfvb internal testing |
| 4.1.277 | 12/21/2026 | sfvb internal testing |
| 4.1.276 | 12/16/2026 | sfvb internal testing |
| 4.1.275 | 12/16/2026 | sfvb internal testing |
| 4.1.274 | 12/16/2026 | sfvb internal testing |
| 4.1.273 | 12/16/2026 | sfvb internal testing |
| 4.1.272 | 12/15/2026 | storefront cli - transactional sms related methods |
| 4.1.271 | 12/14/2026 | sfvb cli - support for 302 redirects and locked storefront indicator |
| 4.1.270 | 12/14/2026 | sfvb cli - support for 302 redirects and locked storefront indicator |
| 4.1.269 | 12/14/2026 | sfvb cli - support for 302 redirects and locked storefront indicator |
| 4.1.268 | 12/11/2026 | customer api - expose signup storefront oid and hostname |
| 4.1.267 | 12/08/2026 | sfvb internal testing |
| 4.1.266 | 12/07/2026 | review commented dts field |
| 4.1.265 | 12/04/2026 | sfvb internal testing |
| 4.1.264 | 12/03/2026 | conversation - queue ring_all_available_agents attribute |
| 4.1.263 | 12/01/2026 | auto order update frequency method and order.workflow tags |
| 4.1.262 | 11/30/2026 | sfvb internal testing |
| 4.1.261 | 11/30/2026 | sfvb internal testing |
| 4.1.260 | 11/24/2026 | order api - add sendUpdateBillingEmail and cancelOrderWithOptions, add rotating_transaction_gateway to processPayment request |
| 4.1.259 | 11/24/2026 | sfvb internal testing |
| 4.1.258 | 11/23/2026 | communications - expose the campaign hourly divisor on the settings |
| 4.1.257 | 11/19/2026 | sfvb internal testing |
| 4.1.256 | 11/17/2026 | sfvb internal testing |
| 4.1.255 | 11/17/2026 | sfvb internal testing |
| 4.1.254 | 11/15/2026 | sfvb internal testing |
| 4.1.253 | 11/13/2026 | sfvb internal testing |
| 4.1.252 | 11/12/2026 | sfvb internal testing |
| 4.1.251 | 11/12/2026 | sfvb internal test |
| 4.1.250 | 11/12/2026 | sfvb internal testing |
| 4.1.249 | 11/12/2026 | sfvb internal testing |
| 4.1.248 | 11/12/2026 | sfvb internal testing |
| 4.1.247 | 11/12/2026 | sfvb internal testing |
| 4.1.246 | 11/11/2026 | sfvb internal testing |
| 4.1.245 | 11/11/2026 | sfvb internal testing |
| 4.1.244 | 11/11/2026 | sfvb internal testing |
| 4.1.243 | 11/11/2026 | sfvb internal testing |
| 4.1.242 | 11/11/2026 | sfvb internal testing |
| 4.1.241 | 11/10/2026 | sfvb internal testing |
| 4.1.240 | 11/10/2026 | sfvb internal testing |
| 4.1.239 | 11/10/2026 | sfvb internal testing |
| 4.1.238 | 11/10/2026 | sfvb internal testing |
| 4.1.237 | 11/10/2026 | sfvb internal testing |
| 4.1.236 | 11/09/2026 | sfvb internal testing |
| 4.1.235 | 11/09/2026 | sfvb internal testing |
| 4.1.234 | 11/09/2026 | sfvb internal testing |
| 4.1.233 | 11/06/2026 | sfvb internal testing |
| 4.1.232 | 11/05/2026 | sfvb internal testing |
| 4.1.231 | 11/05/2026 | sfvb internal testing |
| 4.1.230 | 11/05/2026 | sfvb internal testing |
| 4.1.229 | 11/04/2026 | sfvb internal testing |
| 4.1.228 | 11/04/2026 | sfvb internal testing |
| 4.1.227 | 11/04/2026 | sfvb internal testing |
| 4.1.226 | 11/04/2026 | sfvb internal testing |
| 4.1.225 | 11/03/2026 | sfvb internal testing |
| 4.1.224 | 11/03/2026 | sfvb internal testing |
| 4.1.223 | 11/03/2026 | sfvb internal testing |
| 4.1.222 | 11/03/2026 | sfvb internal testing |
| 4.1.221 | 11/02/2026 | sfvb internal testing |
| 4.1.220 | 11/02/2026 | sfvb internal testing |
| 4.1.219 | 10/30/2026 | item - field for hsa/fsa eligibility |
| 4.1.218 | 10/30/2026 | svfb internal testing |
| 4.1.217 | 10/29/2026 | sfvb internal testing |
| 4.1.216 | 10/29/2026 | sfvb internal testing |
| 4.1.215 | 10/28/2026 | sfvb internal testing |
| 4.1.214 | 10/28/2026 | sfvb internal testing |
| 4.1.213 | 10/28/2026 | auto order - improve item field descriptions |
| 4.1.212 | 10/27/2026 | conversation - pbx agent startup activity |
| 4.1.211 | 10/27/2026 | sfvb internal testing |
| 4.1.210 | 10/27/2026 | sfvb internal testing |
| 4.1.209 | 10/27/2026 | sfvb internal testing |
| 4.1.208 | 10/26/2026 | sfvb internal testing |
| 4.1.207 | 10/16/2026 | sfvb internal testing |
| 4.1.206 | 10/16/2026 | sfvb internal testing |
| 4.1.205 | 10/15/2026 | sfvb internal testing |
| 4.1.204 | 10/15/2026 | sfvb internal testing |
| 4.1.203 | 10/15/2026 | sfvb internal testing |
| 4.1.202 | 10/13/2026 | sfvb internal testing |
| 4.1.201 | 10/12/2026 | sfvb internal testing |
| 4.1.200 | 10/09/2026 | sfvb internal testing |
| 4.1.199 | 10/08/2026 | sfvb internal testing |
| 4.1.198 | 10/08/2026 | sfvb internal testing |
| 4.1.197 | 10/08/2026 | sfvb internal testing |
| 4.1.196 | 10/08/2026 | sfvb internal testing |
| 4.1.195 | 10/07/2026 | sfvb internal testing |
| 4.1.194 | 10/07/2026 | sfvb internal testing |
| 4.1.193 | 10/06/2026 | sfvb internal testing |
| 4.1.192 | 10/06/2026 | sfvb internal testing |
| 4.1.191 | 10/06/2026 | sfvb internal testing |
| 4.1.190 | 10/06/2026 | sfvb internal testing |
| 4.1.189 | 10/06/2026 | sfvb internal testing |
| 4.1.188 | 10/05/2026 | sfvb internal testing |
| 4.1.187 | 10/05/2026 | sfvb internal testing |
| 4.1.186 | 10/05/2026 | sfvb internal testing |
| 4.1.185 | 10/05/2026 | sfvb internal testing |
| 4.1.184 | 10/05/2026 | sfvb internal testing |
| 4.1.183 | 10/05/2026 | OrderApi rma endpoints |
| 4.1.182 | 10/02/2026 | sfvb internal testing |
| 4.1.181 | 10/02/2026 | sfvb internal testing |
| 4.1.180 | 10/02/2026 | sfvb internal builder |
| 4.1.179 | 10/01/2026 | sfvb internal testing |
| 4.1.178 | 09/30/2026 | sfvb internal testing |
| 4.1.177 | 09/30/2026 | sfvb internal testing |
| 4.1.176 | 09/29/2026 | taxcloud tax provider testing |
| 4.1.175 | 09/29/2026 | sfvb internal testing |
| 4.1.174 | 09/25/2026 | sfvb internal testing |
| 4.1.173 | 09/24/2026 | storefront communications flow re-entry setting |
| 4.1.172 | 09/24/2026 | storefront communications flow re-entry setting |
| 4.1.171 | 09/23/2026 | sfvb internal testing |
| 4.1.170 | 09/22/2026 | sfvb internal testing |
| 4.1.169 | 09/22/2026 | sfvb builder |
| 4.1.168 | 09/21/2026 | further automation testing |
| 4.1.167 | 09/21/2026 | automation test |
| 4.1.165 | 09/21/2026 | automation testing |
| 4.1.164 | 09/20/2026 | automation testing |
| 4.1.163 | 09/20/2026 | automation testing |
| 4.1.162 | 09/18/2026 | sdk automation testing |
| 4.1.161 | 09/18/2026 | sfvb internal testing |
| 4.1.160 | 09/18/2026 | sdk automation testing |
| 4.1.159 | 09/18/2026 | build testing - no sdk changes |
| 4.1.158 | 09/18/2026 | sfvb internal testing |
| 4.1.157 | 09/18/2026 | sfvb internal testing |
| 4.1.156 | 09/16/2026 | sfvb internal testing |
| 4.1.155 | 09/15/2026 | sfvb internal testing |
| 4.1.154 | 09/14/2026 | sfvb internal testing |
| 4.1.153 | 09/14/2026 | sfvb internal testing |
| 4.1.152 | 09/09/2026 | sfvb - internal testing |
| 4.1.151 | 09/04/2026 | conversations - added ai agent capabilities |
| 4.1.150 | 09/04/2026 | conversations - add ai agent capabilities |
| 4.1.149 | 09/04/2026 | conversations - added ai agent capabilities |
| 4.1.148 | 09/04/2026 | conversations - added ai agent capabilities |
| 4.1.147 | 09/04/2026 | sfvb - internal testing |
| 4.1.146 | 09/03/2026 | sfvb - internal testing |
| 4.1.145 | 09/02/2026 | sfvb - internal testing |
| 4.1.144 | 09/02/2026 | sfvb - internal testing |
| 4.1.143 | 09/02/2026 | sfvb - internal development |
| 4.1.142 | 08/26/2026 | sfvb - internal test |
| 4.1.141 | 08/26/2026 | sfvb - internal testing |
| 4.1.140 | 08/26/2026 | sfvb - internal testing |
| 4.1.139 | 08/26/2026 | sfvb - internal testing |
| 4.1.138 | 08/26/2026 | sfvb - internal testing |
| 4.1.137 | 08/24/2026 | order api - arbitrary pricing tier for order creation |
| 4.1.136 | 08/24/2026 | customer api - adjust method for loyalty points |
| 4.1.135 | 08/21/2026 | conversation pbx - support send text operation as a menu item froma different phone number |
| 4.1.134 | 08/21/2026 | conversation - pbx menu mapping for send text |
| 4.1.133 | 08/20/2026 | conversations - pbx agent setting for creating tickets in zoho desk for outgoing calls |
| 4.1.132 | 08/18/2026 | customer activity bug fix |
| 4.1.131 | 08/18/2026 | customer activity now returns the SF communications active flag and last_activity_dts |
| 4.1.130 | 08/17/2026 | order api - new method to obtain customer activity similar to the customer endpoint for a profile |
| 4.1.129 | 08/13/2026 | ChannelPartnerOrder and OrderChannelPartner were missing a property |
| 4.1.128 | 08/13/2026 | channel partner - added arbitrary discount to ChannelPartnerOrder |
| 4.1.127 | 08/13/2026 | added arbitrary discounts to order creation for historical imports |
| 4.1.126 | 08/10/2026 | oauth - add /oauth/me method to assist application in indentifying the connected account |
| 4.1.125 | 08/06/2026 | order api - ability to query by bin and last 4 in unlimited scenarios for chargeback order association |
| 4.1.124 | 08/04/2026 | customer - method to remove customer profile from email suppression |
| 4.1.123 | 08/04/2026 | customer - method to remove customer profile from email suppression |
| 4.1.122 | 07/29/2026 | auto order api - new methods for payment information and rebill |
| 4.1.121 | 07/15/2026 | storefront - parameter to include details on dispatch log methods |
| 4.1.120 | 07/15/2026 | storefront - parameter to include details on dispatch log methods |
| 4.1.119 | 07/15/2026 | order api - query transaction details for cache target |
| 4.1.118 | 07/14/2026 | affiliate - send welcome letter method |
| 4.1.117 | 07/14/2026 | conversation - join method resolve_only flag added |
| 4.1.116 | 07/10/2026 | customer - method to search quickbooks online customers |
| 4.1.115 | 07/10/2026 | customer profile birthday |
| 4.1.114 | 07/08/2026 | tax - anrok tax provider |
| 4.1.113 | 07/08/2026 | tax - anrok tax provider |
| 4.1.112 | 07/08/2026 | tax - added anrok tax provider |
| 4.1.111 | 07/08/2026 | storefront - additional email dispatch log methods |
| 4.1.110 | 07/06/2026 | Conversation - CRM message type constant for tool call |
| 4.1.109 | 07/03/2026 | bulk import endpoints (alpha) |
| 4.1.108 | 07/03/2026 | bulk import endpoints (alpha) |
| 4.1.107 | 07/03/2026 | bulk import endpoints (alpha) |
| 4.1.106 | 07/03/2026 | bulk import endpoints (alpha) |
| 4.1.105 | 07/01/2026 | conversation - updatePbxCall support additional zoho desk values |
| 4.1.104 | 06/30/2026 | conversations - customer snapshot zoho desk tickets included |
| 4.1.103 | 06/18/2026 | affiliate api alpha |
| 4.1.102 | 06/17/2026 | storefront communications - new single email enrollment method |
| 4.1.101 | 06/10/2026 | conversation pbx call notes fields |
| 4.1.100 | 06/05/2026 | webhook log summary filtering |
| 4.1.99 | 06/05/2026 | added webhook name and merchant_comments |
| 4.1.98 | 06/04/2026 | coupon - new coupon type for amount off items with free shipping |
| 4.1.97 | 06/03/2026 | fraud api alpha version |
| 4.1.96 | 06/03/2026 | fraud api alpha build |
| 4.1.95 | 06/02/2026 | fraud api alpha version |
| 4.1.94 | 06/02/2026 | fraud api alpha version |
| 4.1.93 | 06/02/2026 | fraud api alpha version for testing |
| 4.1.92 | 05/26/2026 | AutoOrderApi.getAutoOrderCancelReasons |
| 4.1.91 | 05/18/2026 | ChannelPartner - support creation_dts on import of a store_completed (historical) order |
| 4.1.90 | 05/13/2026 | webhook rest api - new method getWebhookEventCategories |
| 4.1.89 | 05/11/2026 | auto order item level webhooks - cancel scheduled, cancel, pause, reactive, and unpause |
| 4.1.88 | 05/08/2026 | order page view history |
| 4.1.87 | 05/08/2026 | order and auto order emails |
| 4.1.86 | 05/07/2026 | rest auto order api - additional item cancel request parameter for no orders after dts |
| 4.1.85 | 05/05/2026 | improved warning object for customer insertCustomer and updateCustomer |
| 4.1.84 | 05/04/2026 | Order API - add hold stage to allowed values on order query request |
| 4.1.83 | 04/29/2026 | AO support for item appending on cancel request, order payment method test routing on hold release |
| 4.1.82 | 04/27/2026 | converation - agent status and availability |
| 4.1.81 | 04/27/2026 | conversations - agent status and availability |
| 4.1.80 | 04/22/2026 | customer - e.164 read only fields on billing/shipping child objects |
| 4.1.79 | 04/21/2026 | item - one line per unit flag support |
| 4.1.78 | 04/20/2026 | conversation pbx - objects have context_merchant_id fields to linked account configs |
| 4.1.77 | 04/17/2026 | conversation - embed oauth methods |
| 4.1.76 | 04/17/2026 | conversation - embed oauth methods |
| 4.1.75 | 04/17/2026 | conversation - embed oauth methods |
| 4.1.74 | 04/15/2026 | auto order - new method cancelAutoOrderItemByReferenceOrderId |
| 4.1.73 | 04/13/2026 | conversation pbx - queue configuration for ai summary and call record zoho desk |
| 4.1.72 | 04/11/2026 | conversation pbx - voicemail notification channels |
| 4.1.71 | 04/06/2026 | coupons - new percent_off_items_with_minimum_item_amount |
| 4.1.70 | 04/03/2026 | conversation pbx - queue callback settings |
| 4.1.69 | 03/31/2026 | conversations - user specific audio methods |
| 4.1.68 | 03/31/2026 | oauth - device support |
| 4.1.67 | 02/24/2026 | customer activity - sms and sms_stop fields added |
| 4.1.66 | 02/18/2026 | conversations - agent auth customer_profile flag |
| 4.1.65 | 02/16/2026 | item - include variant pricing in the response |
| 4.1.64 | 02/16/2026 | conversation - fix pbx call transcript segment speaker enum for leading space |
| 4.1.63 | 02/12/2026 | build automation issue |
| 4.1.62 | 02/12/2026 | build automation run, no code changes |
| 4.1.61 | 02/12/2026 | order - methods to release held orders |
| 4.1.60 | 02/12/2026 | auto order - properties, item add-ons, and item properties |
| 4.1.59 | 02/10/2026 | conversations - new method to look up an item with sparse variations |
| 4.1.58 | 02/10/2026 | conversations - new method to look up an item with sparse variations. |
| 4.1.57 | 02/03/2026 | conversations - pbx class of service objects and endpoints |
| 4.1.56 | 02/02/2026 | conversations - add default phone number to the agent auth |
| 4.1.55 | 02/02/2026 | conversations - add enumerated values for say voice on queue and agent |
| 4.1.54 | 02/02/2026 | build error fix |
| 4.1.53 | 02/02/2026 | conversations default pricing phone number settings |
| 4.1.52 | 01/31/2026 | conversation - pbx call log objects |
| 4.1.51 | 01/30/2026 | conversations queue setting for automatic AI coaching |
| 4.1.50 | 01/27/2026 | conversations - refinements to support hardware phones |
| 4.1.49 | 01/26/2026 | no changes - testing changes to build automation |
| 4.1.48 | 01/26/2026 | conversation - hardware phone methods and objects |
| 4.1.47 | 01/26/2026 | conversation - agent auth object chat admin/user properties |
| 4.1.46 | 01/26/2026 | cart - expose utm array for use in abandon webhook only |
| 4.1.45 | 01/26/2026 | added multimedia file size to ItemContentMultimedia object |
| 4.1.44 | 01/26/2026 | conversations - ConversationDepartmentMember expose a flag for if the agent is AI |
| 4.1.43 | 01/14/2026 | coupons - generate one time coupons prefix support (optional) |
| 4.1.42 | 01/13/2026 | conversations - pbx methods for phone number purchasing |
| 4.1.41 | 01/13/2026 | conversations - pbx methods for phone number purchasing |
| 4.1.40 | 01/07/2026 | convseration - AI agent profile voice settings |
| 4.1.39 | 12/31/2025 | conversations AI - queue AI settings |
| 4.1.38 | 12/29/2025 | conversations - AI agent level capabilities |
| 4.1.37 | 12/29/2025 | conversations - pbx agent AI flag |
| 4.1.36 | 12/22/2025 | conversation - agent auth worker token v2 |
| 4.1.35 | 12/02/2025 | caching option added to getCustomers, created new method searchCustomers |
| 4.1.34 | 12/02/2025 | coupons - added optional free specific shipping method to two coupons |
| 4.1.33 | 11/26/2025 | conversation - AI agent profile fields |
| 4.1.32 | 11/20/2025 | conversion api bug fix on incorrect signature |
| 4.1.31 | 11/20/2025 | conversation - AI agent mcp server tools function |
| 4.1.30 | 11/19/2025 | conversation - AI agent MCP server configuration methods |
| 4.1.29 | 11/13/2025 | conversations - AI capabilities flag for generate coupon |
| 4.1.28 | 11/07/2025 | OrderApi.assignToAffiliate |
| 4.1.27 | 11/06/2025 | conversation ai knowledge base changes |
| 4.1.26 | 10/20/2025 | conversation api bug fixes |
| 4.1.25 | 10/20/2025 | conversation api bug fix for bad url on agent profile kb upload |
| 4.1.24 | 10/20/2025 | new perm flag on conversation virtual agent capabilities |
| 4.1.23 | 10/14/2025 | CustomerApi.deleteWishlistItem bug fix for bad response type |
| 4.1.22 | 10/06/2025 | added Customer.fax back into object model |
| 4.1.21 | 09/09/2025 | added OrderRestApi.replaceOrderItemMerchantItemId |
| 4.1.20 | 08/18/2025 | storefront communiations - campaign repeat flags |
| 4.1.19 | 08/04/2025 | conversations api - add zoho departments to getCapabilities call |
| 4.1.18 | 08/04/2025 | more internal development on loyalty step for storefront flows |
| 4.1.17 | 08/04/2025 | small changes to internal flow app to support loyalty tier moves |
| 4.1.16 | 07/28/2025 | updated doc samples |
| 4.1.15 | 07/28/2025 | new order methods for blocking and unblocking refunds |
| 4.1.14 | 07/10/2025 | automation test |
| 4.1.13 | 05/20/2025 | conversation - virtual agent flag and virtual agent cost |
| 4.1.12 | 05/19/2025 | conversations - AI agent capabilities method |
| 4.1.11 | 05/19/2025 | conversations - virtual AI budgets |
| 4.1.10 | 05/06/2025 | conversation - ConversationAgentProfile.user_id added for agent profiles call |
| 4.1.9 | 05/05/2025 | conversations - method to fetch all agent profiles for admin screens |
| 4.1.8 | 04/22/2025 | order property fields for created_by and created_dts |
| 4.1.7 | 04/21/2025 | conversation agent additional fields |
| 4.1.6 | 04/16/2025 | added channel partner order item properties |
| 4.1.5 | 03/28/2025 | added paypal fastlane constants for payments |
| 4.1.4 | 03/07/2025 | updated github readme.md |
| 4.1.3 | 03/07/2025 | updated github readme.md files |
| 4.1.2 | 03/05/2025 | added ChannelPartnerOrder.use_prior_payment_information_from_order_id |
| 4.1.1 | 02/28/2025 | auto order pause method |
| 4.1.0 | 02/21/2025 | ItemApi.getInventorySnapshot had bad nickname causing bad sdk method name |
| 4.0.245 | 02/20/2025 | automation fix |
| 4.0.244 | 02/20/2025 | no change, revving sdk to troubleshoot java deployment automation |
| 4.0.243 | 02/20/2025 | no change, revving sdk to troubleshoot java deployment automation |
| 4.0.242 | 02/18/2025 | small bug fixes for incorrect return types on several methods |
| 4.0.241 | 02/06/2025 | added storefront_host_name to channel partner order object |
| 4.0.240 | 01/09/2025 | fix for broken 4.0.39 due to incorrect query sig on getCustomers |
| 4.0.239 | 01/09/2025 | added emails parameter to customer queries, refundOrder added to Channel partner |
| 4.0.238 | 12/13/2024 | added user and group ids to conversation agent auth object |
| 4.0.237 | 11/11/2024 | added seo properties to item.content object |
| 4.0.236 | 11/07/2024 | Coupon - PercentOffWithItemsQuantityPurchase - added support for tags |
| 4.0.235 | 11/04/2024 | item - new constant for auto order schedule of every 5 months |
| 4.0.234 | 10/24/2024 | storefront page attribute edit method |
| 4.0.233 | 09/18/2024 | order payment constant for PayPal Fastlane |
| 4.0.232 | 08/29/2024 | add hold_for_transmission to item shipping object |
| 4.0.231 | 08/08/2024 | added query_target to OrderApi.getOrdersBatch to allow cache usage |
| 4.0.230 | 06/24/2024 | conversation object cleanup |
| 4.0.229 | 06/14/2024 | pbx menu - add say voice property |
| 4.0.228 | 06/07/2024 | conversation pbx - adjust agent voicemail box uuid fields |
| 4.0.227 | 06/03/2024 | conversationPbxPhoneNumber - fix serialized name for phone number UUID |
| 4.0.226 | 05/31/2024 | ItemApi.getInventorySnapshot method |
| 4.0.225 | 05/30/2024 | add adult sig req. to the merchant item destination markup for items |
| 4.0.224 | 05/29/2024 | added methods getEmailCommseqRateLimiters, resetEmailCommseqRateLimiters |
| 4.0.223 | 05/28/2024 | added property to OrderQuery object to allow querying from cache |
| 4.0.222 | 05/17/2024 | conv.pbx time based config - changed name from default to default_mapping |
| 4.0.221 | 05/16/2024 | OrderPayment - constants for payment method Amazon Pay and Link |
| 4.0.220 | 05/15/2024 | conversation pbx voicemail mailbox indep. voice properties |
| 4.0.219 | 05/15/2024 | conversation pbx - missing fields on agent object |
| 4.0.218 | 05/14/2024 | conversation pbx - allowed value constants on the action |
| 4.0.217 | 05/13/2024 | conversation pbx - bug fix on camelCase property names |
| 4.0.216 | 05/13/2024 | conversation pbx - allow nullable day of week in time range |
| 4.0.215 | 05/08/2024 | added echeck fields to channel partner order import |
| 4.0.214 | 05/02/2024 | conversation - new method to load pbx audio usage |
| 4.0.213 | 05/02/2024 | autoorder - fields to record merge association and tstamp |
| 4.0.212 | 05/01/2024 | getConversationPbxAudioUploadUrl - fix the response obj def |
| 4.0.211 | 04/24/2024 | esp - add fields for external generation on email |
| 4.0.210 | 04/04/2024 | AutoOrder.calculated_next_shipment_dts |
| 4.0.209 | 04/01/2024 | added merchant_id as read-only top level property of AutoOrder object |
| 4.0.208 | 03/26/2024 | WorkflowTask - added assigned_to_user_or_group field |
| 4.0.207 | 03/25/2024 | workflowtask - add global_task_number and object_task_number |
| 4.0.206 | 03/25/2024 | added sales_rep_code to Channel partner order |
| 4.0.205 | 03/19/2024 | workflow task - method to obtain open task count |
| 4.0.204 | 03/19/2024 | workflow task - addl status values, expiration_dts, and system task type |
| 4.0.203 | 03/15/2024 | workflow - getWorkflowAgentWebsocketAuthorization method added |
| 4.0.202 | 03/08/2024 | added getWorkflowTaskTags method |
| 4.0.201 | 02/27/2024 | esp - sms statistic layer |
| 4.0.200 | 02/20/2024 | Add tag support to CouponAmountOffItems, CouponBuyOneGetOneLimit, CouponDiscountItemWithItemPurchase, CouponFreeItemWithItemPurchase, CouponPercentOffItemsWithItemsPurchase |
| 4.0.199 | 01/16/2024 | order query - support searching by custom fields 8 through 10 |
| 4.0.198 | 01/12/2024 | workflow task - add properties array |
| 4.0.197 | 01/10/2024 | workflow tasks - support for searching by tags |
| 4.0.196 | 01/10/2024 | workflow task - add uuids of related tasks and tags |
| 4.0.195 | 01/03/2024 | workflow - add task_context field to task obj |
| 4.0.194 | 12/15/2023 | bug fix on bad docs breaking yaml schema |
| 4.0.193 | 12/12/2023 | webhook - added event ruler property |
| 4.0.192 | 11/21/2023 | coupons - addl support on tiered amount/percent off items |
| 4.0.191 | 11/20/2023 | coupon - add item tag support to percent off items and free shipping |
| 4.0.190 | 11/20/2023 | item.google_product_search.color bugfix for bad length validation: 20 to 100 |
| 4.0.189 | 11/13/2023 | coupon - editor values for item tags |
| 4.0.188 | 11/13/2023 | coupon - percent off items - add support for include/exclude by item tags |
| 4.0.187 | 11/09/2023 | item - new auto order step type: pause until |
| 4.0.186 | 11/06/2023 | customer api - added wishlist methods |
| 4.0.185 | 11/01/2023 | customer - do_no_send_mail flag added |
| 4.0.184 | 10/30/2023 | cart/order fields for health benefit card values in summary expansion objects |
| 4.0.183 | 10/27/2023 | workflow task object model refinement |
| 4.0.182 | 10/23/2023 | workflow tasks api |
| 4.0.181 | 10/23/2023 | workflow tasks api |
| 4.0.180 | 10/16/2023 | CartSettingsPaymentCreditCard - add collect_credit_card_verification_number_minimum |
| 4.0.179 | 09/28/2023 | dw bi - add aggregation constant of none |
| 4.0.178 | 09/22/2023 | dwbi - new option to control order-by of result set |
| 4.0.177 | 09/15/2023 | new item fields for additional barcodes |
| 4.0.176 | 09/12/2023 | added oids to customer properties |
| 4.0.175 | 09/06/2023 | esp condition for survey trigger |
| 4.0.174 | 09/05/2023 | auto order schedule - add intervals for 4 6 and 8 weeks |
| 4.0.173 | 08/31/2023 | new coupon - free item and free shipping with purchase |
| 4.0.172 | 08/16/2023 | added validate_original_order query param to auto order update method |
| 4.0.171 | 08/14/2023 | esp - add require_order_within_last to the settings object |
| 4.0.170 | 08/14/2023 | esp - expose rate limiter values in settings object |
| 4.0.169 | 07/27/2023 | dw bi - add settings to the report and page objects |
| 4.0.168 | 07/19/2023 | dw bi - add data_source_uuid to filter connection obj |
| 4.0.167 | 07/19/2023 | dw bi - add data_source_uuid to page visualization obj |
| 4.0.166 | 07/19/2023 | dw bi - add data_source_uuid to report data source |
| 4.0.165 | 07/03/2023 | chart constant for dw report tool |
| 4.0.164 | 06/23/2023 | gauge constant for page visualization library |
| 4.0.163 | 06/20/2023 | auto order - establishAutoOrderByReferenceOrderId method added |
| 4.0.162 | 06/20/2023 | coupon add allowed values for usable_by and new OncePerNewCustomerForItem flag |
| 4.0.161 | 06/15/2023 | add pickup_dts to order.shipping object |
| 4.0.160 | 06/14/2023 | dw bi: add request_dts on the execute queries request and report data set objects |
| 4.0.159 | 06/09/2023 | distribution center pickup times |
| 4.0.158 | 06/08/2023 | customer profile qb tax exempt reason code field |
| 4.0.157 | 06/06/2023 | auto order add_ons |
| 4.0.156 | 05/25/2023 | added venmo constants for payment type |
| 4.0.155 | 05/18/2023 | dw bi - send back the executed SQL |
| 4.0.154 | 05/04/2023 | item api added methods for items reviews |
| 4.0.153 | 04/28/2023 | item - pricing tier level flag for exempt from min item count |
| 4.0.152 | 04/27/2023 | order - expose dual vaulted identifiers |
| 4.0.151 | 04/24/2023 | internal development - data warehouse |
| 4.0.150 | 04/21/2023 | internal development - data warehouse |
| 4.0.149 | 04/19/2023 | internal development - data warehouse |
| 4.0.148 | 04/19/2023 | internal dev - data warehouse |
| 4.0.147 | 04/17/2023 | OrderPaymentTransaction - expose the transaction id |
| 4.0.146 | 04/11/2023 | missing sezzle payment constant |
| 4.0.145 | 04/10/2023 | data warehouse internal dev |
| 4.0.144 | 03/29/2023 | internal development |
| 4.0.143 | 03/22/2023 | data warehouse internal dev |
| 4.0.142 | 03/22/2023 | dw initial framework |
| 4.0.141 | 03/22/2023 | order api - refundable response added manual_because_multiple_charges boolean field |
| 4.0.140 | 03/21/2023 | order api - new stage named Hold |
| 4.0.139 | 03/14/2023 | order.getOrderEdiDocuments |
| 4.0.138 | 03/01/2023 | convo - add sentiment record to conversation obj |
| 4.0.137 | 02/22/2023 | convo - customer initiated flag on engagement |
| 4.0.136 | 02/20/2023 | refund reasons |
| 4.0.135 | 02/17/2023 | convo api - smsUnsubscribeConversation method |
| 4.0.134 | 02/15/2023 | added auto order sorting by next_shipment_dts |
| 4.0.133 | 02/10/2023 | convo - add storefront_host_name to search request |
| 4.0.132 | 02/07/2023 | convo - new event for when a customer joins a queue |
| 4.0.131 | 02/07/2023 | convo - new event for when a customer joins a queue |
| 4.0.130 | 02/06/2023 | convo - add conversation_arn to ConversationWebsocketMessage |
| 4.0.129 | 02/01/2023 | convo - agent profile get/update methods |
| 4.0.128 | 01/27/2023 | convo - added event_engage_customer property to message |
| 4.0.127 | 01/27/2023 | conversations - getLocationsForEngagement method |
| 4.0.126-RC | 01/26/2023 | typo in ConversationWebsocketMessage |
| 4.0.125-RC | 01/26/2023 | conversation - added message type of engagement prompt |
| 4.0.124-RC | 01/25/2023 | convo event for engage customer |
| 4.0.123-RC | 01/25/2023 | order api method generateInvoice |
| 4.0.122-RC | 01/24/2023 | auto order - cancel minimum and change balance options |
| 4.0.121-RC | 01/23/2023 | conversation - method to fetch single engagement record |
| 4.0.120-RC | 01/19/2023 | added skip_on_rebill field to coupon object |
| 4.0.119-RC | 01/19/2023 | convo - getConversationPermissions added |
| 4.0.118-RC | 01/18/2023 | conversation get dept member list method added |
| 4.0.117-RC | 01/18/2023 | conversation dept members |
| 4.0.116-RC | 01/18/2023 | channel partner ship to pref desc field |
| 4.0.115-RC | 01/17/2023 | changed convo webchat constant |
| 4.0.114-RC | 01/17/2023 | support for checkout item properties |
| 4.0.113-RC | 01/14/2023 | add external_id to the point of sale location object |
| 4.0.112-RC | 01/13/2023 | channel - ops to manage ship to prefs |
| 4.0.111-RC | 01/11/2023 | conversations - adjust search results to return multiple convo summaries |
| 4.0.110-RC | 01/10/2023 | add method to query integration log record by oid |
| 4.0.109-RC | 01/10/2023 | bug fix for typescript enum error due to apost |
| 4.0.108-RC | 01/10/2023 | integration log tracking of associated auto order oids |
| 4.0.107-RC | 01/06/2023 | conversation search response object bug fix |
| 4.0.106-RC | 01/05/2023 | communications - added maximum_enrolled flag on flow object |
| 4.0.105-RC | 01/03/2023 | conversation events for party leave and join |
| 4.0.104-RC | 01/03/2023 | order point of sale details |
| 4.0.103-RC | 12/27/2022 | additional loyalty related coupons |
| 4.0.102-RC | 12/21/2022 | conversation development |
| 4.0.101-RC | 12/20/2022 | conversation engagement update |
| 4.0.100-RC | 12/20/2022 | conversation engagement update |
| 4.0.99-RC | 12/15/2022 | conversation search - added start date filtering |
| 4.0.98-RC | 12/15/2022 | conversation searching |
| 4.0.97-RC | 12/13/2022 | conversations - add email and sms_phone to participant object |
| 4.0.96-RC | 12/09/2022 | conversations - message translation |
| 4.0.95-RC | 12/08/2022 | conversation canned messages |
| 4.0.94-RC | 12/08/2022 | communications - expose the rebuild percentage |
| 4.0.93-RC | 12/06/2022 | convo - add session_start_dts to webchat context, cart - add customer_profile.signup_dts |
| 4.0.92-RC | 12/06/2022 | customer api - expose edi information and editor values |
| 4.0.91-RC | 12/02/2022 | conversations - customer last unresponded dts |
| 4.0.90-RC | 11/30/2022 | conversations - add order and auto order information to webchat context |
| 4.0.89-RC | 11/30/2022 | order item - addl fields for linking kits to kit components |
| 4.0.88-RC | 11/29/2022 | converstation marked convo read method |
| 4.0.87-RC | 11/21/2022 | coupon - addl optional minimums for percent off msrp items coupon |
| 4.0.86-RC | 11/21/2022 | conversation context method |
| 4.0.85-RC | 11/21/2022 | adjusted conversation event model |
| 4.0.84-RC | 11/15/2022 | conversation methods bug fix |
| 4.0.83-RC | 11/15/2022 | conversations - enw events for add coupon and items |
| 4.0.82-RC | 11/15/2022 | order api new method is order refundable |
| 4.0.81-RC | 11/15/2022 | increase order property length to 10k char |
| 4.0.80-RC | 11/14/2022 | conversations - add allowed values for update agent status |
| 4.0.79-RC | 11/09/2022 | conversations - add an enum of event typing |
| 4.0.78-RC | 11/04/2022 | new coupon type percent based on msrp |
| 4.0.77-RC | 10/31/2022 | communication bug fix on dup annonation |
| 4.0.76-RC | 10/31/2022 | communications - addl statistics on EmailStepStat object |
| 4.0.75-RC | 10/26/2022 | esp - methods for sms testing |
| 4.0.74-RC | 10/17/2022 | conversations - add last_interactive_message_dts |
| 4.0.73-RC | 10/07/2022 | bug fix for digital items response |
| 4.0.72-RC | 10/05/2022 | storefront rest file cdn icon urls |
| 4.0.71-RC | 10/04/2022 | bug fix for new storefront file mgr |
| 4.0.70-RC | 09/29/2022 | page_paths search category for search2 method |
| 4.0.69-RC | 09/29/2022 | storefront file mgr calls tweaks |
| 4.0.68-RC | 09/29/2022 | storefront methods for file manager ui |
| 4.0.67-RC | 09/27/2022 | added digital library call for unassociated content |
| 4.0.66-RC | 09/22/2022 | digital item mgmt testing |
| 4.0.65-RC | 09/22/2022 | testing digital file mgmt calls |
| 4.0.64-RC | 09/19/2022 | conversations pagination |
| 4.0.63-RC | 09/13/2022 | storefront comms - postcard tracking |
| 4.0.62-RC | 09/12/2022 | storefront comm - send back reviews.io configured flag on getEmailSettings |
| 4.0.61-RC | 09/07/2022 | sf comms - using aws event ruler for bigquery segmentation validation |
| 4.0.60-RC | 09/02/2022 | customer editor added loyal ledger descriptions |
| 4.0.59-RC | 08/30/2022 | storefront comm fields for sms configuration |
| 4.0.58-RC | 08/26/2022 | postcard address fields for comm sequence testing |
| 4.0.57-RC | 08/22/2022 | exposing individual reviews within item.review object |
| 4.0.56-RC | 08/19/2022 | order api - added cell phone fields for sms |
| 4.0.55-RC | 08/12/2022 | internal code to allow merchant login as customer |
| 4.0.54-RC | 08/11/2022 | fix entry_dts type on gift certificate ledger |
| 4.0.53-RC | 08/10/2022 | conversation event refactoring |
| 4.0.52-RC | 08/05/2022 | conversation adjustments for ES integration |
| 4.0.51-RC | 08/05/2022 | conversations query by medium and stats fixes |
| 4.0.50-RC | 08/03/2022 | conversation summary participants |
| 4.0.49-RC | 08/03/2022 | more conversation events |
| 4.0.48-RC | 08/02/2022 | storefront communication sequence test method |
| 4.0.47-RC | 08/01/2022 | conversation event refinement |
| 4.0.46-RC | 07/29/2022 | conversation development |
| 4.0.45-RC | 07/28/2022 | conversation bug fixes |
| 4.0.44-RC | 07/28/2022 | conversation message upload keys property |
| 4.0.43-RC | 07/26/2022 | conversations - queue statistics |
| 4.0.42-RC | 07/25/2022 | conversation development |
| 4.0.41-RC | 07/25/2022 | conversations bug fixes |
| 4.0.40-RC | 07/25/2022 | conversations - add a websocket message model |
| 4.0.39-RC | 07/21/2022 | conversation response types improvements |
| 4.0.38-RC | 07/21/2022 | conversation bugfix for poor response objects |
| 4.0.37-RC | 07/20/2022 | conversation participant name added |
| 4.0.36-RC | 07/18/2022 | twilio dev |
| 4.0.35-RC | 07/14/2022 | Add channel storefront_oid to the customer activity record |
| 4.0.34-RC | 07/11/2022 | Customer API - mergeCustomer method |
| 4.0.33-RC | 07/05/2022 | docs update |
| 4.0.32-RC | 06/24/2022 | removed unneeded consumes declarations on several api calls (yaml fix) |
| 4.0.31-RC | 06/24/2022 | removed unneeded consumes declarations on several api calls (yaml fix) |
| 4.0.30-RC | 06/24/2022 | removed unneeded consumes declarations on several api calls (yaml fix) |
| 4.0.29-RC | 06/24/2022 | removed unneeded consumes declarations on several api calls (yaml fix) |
| 4.0.28-RC | 06/24/2022 | removed unneeded consumes declarations on several api calls (yaml fix) |
| 4.0.27-RC | 06/24/2022 | removed unneeded consumes declarations on several api calls (yaml fix) |
| 4.0.26-RC | 06/24/2022 | removed unneeded consumes declarations on several api calls (yaml fix) |
| 4.0.25-RC | 06/23/2022 | removed unneeded consumes declarations on several api calls (yaml fix) |
| 4.0.24-RC | 06/23/2022 | automation test |
| 4.0.23-RC | 06/23/2022 | automation test |
| 4.0.22-RC | 06/23/2022 | v4 automation testing - not production ready |
| 4.0.21-RC | 06/22/2022 | v4 automation testing - not production ready |
| 4.0.20-RC | 06/22/2022 | v4 automation testing - not production ready |
| 4.0.19-RC | 06/22/2022 | v4 automation testing - not production ready |
| 4.0.18-RC | 06/22/2022 | v4 automation testing - not production ready |
| 4.0.17-RC | 06/22/2022 | v4 automation testing - not production ready |
| 4.0.16-RC | 06/22/2022 | v4 automation testing - not production ready |
| 4.0.15-RC | 06/22/2022 | v4 automation testing - not production ready |
| 4.0.14-RC | 06/22/2022 | v4 automation testing - not production ready |
| 4.0.13-RC | 06/22/2022 | v4 automation testing - not production ready |
| 4.0.12-RC | 06/22/2022 | v4 automation testing - not production ready |
| 4.0.11-RC | 06/22/2022 | v4 automation testing - not production ready |
| 4.0.10-RC | 06/21/2022 | v4 automation testing - not production ready |
| 4.0.9-RC | 06/21/2022 | v4 automation testing - not production ready |
| 4.0.8-RC | 06/21/2022 | v4 automation testing - not production ready |
| 4.0.7-RC | 06/21/2022 | v4 automation testing - not production ready |
| 4.0.6-RC | 06/21/2022 | v4 automation testing - not production ready |
| 4.0.5 | 06/21/2022 | v4 automation testing - not production ready |
| 4.0.4 | 06/21/2022 | v4 automation testing - not production ready |
| 4.0.3 | 06/21/2022 | v4 automation testing - not production ready |
| 4.0.2 | 06/21/2022 | v4 automation testing - not production ready |
| 4.0.1-RC | 06/21/2022 | ChannelPartnerApi.estimateShipping |
| 3.10.14 | 06/16/2022 | added createEmailSendingDomain2 to support additional MTAs |
| 3.10.13 | 06/16/2022 | renamed latest method to avoid conflict between customer profile search and storefront search |
| 3.10.12 | 06/16/2022 | Customer profile search method to look up tags |
| 3.10.11 | 06/10/2022 | esp segment 3rd party sync add/remove tag fields |
| 3.10.10 | 06/06/2022 | storefront communication options for syncing to third party provider list |
| 3.10.9 | 06/01/2022 | bug fixes for customer profile store credit |
| 3.10.8 | 05/27/2022 | customer store credit |
| 3.10.7 | 05/23/2022 | add internal gift cert to order summary, addl provider info for storefront comm |
| 3.10.6 | 05/23/2022 | add internal gift cert to order summary, addl provider info for storefront comm |
| 3.10.5 | 05/20/2022 | dependabot on java gson version |
| 3.10.4 | 05/20/2022 | dependabot on java gson |
| 3.10.3 | 05/20/2022 | OrderApi.generatePackingSkip calls had wrong return type |
| 3.10.2 | 05/12/2022 | ChannelPartnerApi renamed one of the delete methods |
| 3.10.1 | 05/12/2022 | ChannelPartnerApi added orderId to import response obj |
| 3.10.0 | 05/10/2022 | beta release of ChannelPartnerApi |
| 3.9.8 | 04/26/2022 | OrderApi.duplicateOrder |
| 3.9.7 | 04/25/2022 | integration logs method for zpl to pdf conversion |
| 3.9.6 | 04/25/2022 | storefront communications email magic link setting |
| 3.9.5 | 04/14/2022 | postcard screenshot bug fixes |
| 3.9.4 | 04/13/2022 | Added spf DNS record to the sending domain object |
| 3.9.3 | 04/06/2022 | fix return object on send webhook test method |
| 3.9.2 | 04/04/2022 | user.email field extended and postcard screenshot fields |
| 3.9.1 | 03/03/2022 | javascript sdk package.json bug fix |
| 3.9.0 | 03/03/2022 | removed  ultra_cart_rest_api_v2.d.ts from javascript sdk because typescript sdk exists now |
| 3.8.8 | 03/02/2022 | bug fix for ruby sdk, uri.escape deprecated in 3.x |
| 3.8.7 | 03/02/2022 | bug fix for ruby sdk, uri.escape deprecated in 3.x |
| 3.8.6 | 03/02/2022 | bug fix for ruby sdk, uri.escape deprecated in 3.x |
| 3.8.5 | 02/25/2022 | new coupon for fixed cost shipping method |
| 3.8.2 | 02/16/2022 | create gift certificate method was missing email |
| 3.8.1 | 02/16/2022 | auto order item level pause flag |
| 3.8.0 | 02/16/2022 | gift certificate api (testing) |
| 3.7.38 | 02/15/2022 | gift certificate api (currently in testing) |
| 3.6.38 | 02/07/2022 | Exposed auto order logs |
| 3.6.37 | 02/04/2022 | insurance type for insurance payments |
| 3.6.36 | 12/29/2021 | Mail actual post card flag added to test method |
| 3.6.35 | 12/14/2021 | Add cancel_auto_order option to the accounts receivable retry configuration |
| 3.6.34 | 12/14/2021 | add evening phone E.164 fields to order billing/shipping objects |
| 3.6.33 | 12/13/2021 | automation testing |
| 3.6.32 | 12/10/2021 | testing automation - message 4 |
| 3.6.25 | 12/06/2021 | sdk automation testing.  no changes to actual sdk | 
| 3.6.24 | 11/30/2021 | return items_invalid_for_coupons for CouponResponse object to drive UI warnings | 
| 3.6.23 | 11/29/2021 | Item auto order prohibit cards that expire in months setting. | 
| 3.6.22 | 11/23/2021 | new storefront methods for twilio configuration | 
| 3.6.21 | 11/08/2021 | item shipping distribution center level CostOfGoodsSold | 
| 3.6.20 | 11/05/2021 | additional item auto order step types  | 
| 3.6.19 | 10/05/2021 | item fulfillment add ons  | 
| 3.6.18 | 09/30/2021 | terms if auto order flag added  | 
| 3.6.16 | 09/30/2021 | item exclude from sitemap field  | 
| 3.6.15 | 09/28/2021 | added refund_claim_id to insurance object  | 
| 3.6.14 | 09/21/2021 | configuration api fix.  the echeck test methods were attached to the paper check object  | 
| 3.6.13 | 09/20/2021 | expose EasyPost tracker id if available on shipment tracking details  | 
| 3.6.12 | 09/20/2021 | fix method for getCouponsByQuery to be POST instead of GET since it uses a JSON body  | 
| 3.6.11 | 09/13/2021 | fix for CouponApi, broke due to inadvertent parameter inclusion   | 
| 3.6.10 | 09/09/2021 | added constants for Google Shopping payment method (still in development)  | 
| 3.6.9 | 09/07/2021 | customer profile editor values have new list of state optional countries  | 
| 3.6.8 | 08/31/2021 | coupon query field to allow merchant code and description to be searched  | 
| 3.6.7 | 08/27/2021 | customer profile affiliate information now contains affiliate first and last name | 
| 3.6.6 | 08/26/2021 | configuration api - more field changes for UI | 
| 3.6.5 | 08/25/2021 | configuration api - removed some internal fields from sdk | 
| 3.6.4 | 08/24/2021 | configuration api - new payment method named insurance | 
| 3.6.1 | 08/23/2021 | configuration api - enum problems, also added order.item.tracking_number to support line item tracking numbers | 
| 3.6.0 | 08/19/2021 | coupon api - changed tieredAmountOffItem to support mulitple items | 
| 3.5.3 | 08/18/2021 | configuration api - added credit card rate to UltraCart Payments object | 
| 3.5.1 | 08/11/2021 | email webhook test method | 
| 3.5.0 | 08/11/2021 | RestOrderChannelPartner.store_completed was incorrectly defaulting to true | 
| 3.4.13 | 08/10/2021 | configuration api - changed some field types form string to number | 
| 3.4.12 | 08/10/2021 | email engine - added webhook editor values for internal ui  | 
| 3.4.9 | 08/05/2021 | configuration api - updated annotations for method names | 
| 3.4.8 | 08/04/2021 | configuration api - payments config refactoring | 
| 3.4.7 | 08/04/2021 | esp folders for lists/segments | 
| 3.4.5 | 08/03/2021 | configuration api bug fix for a bad response object on updateRotatingTransactionGateway | 
| 3.4.3 | 08/03/2021 | package tracking - add event_iso_date and event_timezone_id | 
| 3.4.2 | 07/29/2021 | bug fixes for new configuration api | 
| 3.4.1 | 07/29/2021 | bug fixes for new configuration api | 
| 3.4.0 | 07/29/2021 | added new configuration api (not live yet. sdk only works against development presently) | 
| 3.3.2 | 07/16/2021 | sso bug fixes | 
| 3.3.1 | 07/16/2021 | screen recording - event sub text used for assisting in UX rendering | 
| 3.3.0 | 07/16/2021 | new endpoint SingleSignOn | 
| 3.2.15 | 07/13/2021 | storefront communications - added methods to retrieve step dispatch logs | 
| 3.2.14 | 07/12/2021 | fix documentation bug on packing slip methods for order api | 
| 3.2.13 | 07/12/2021 | coupon api - added hideFromCustomer flag | 
| 3.2.12 | 07/09/2021 | new fulfillment and order methods for generation of packing slips | 
| 3.2.11 | 07/08/2021 | screen recording - missing external tracking flag added | 
| 3.2.10 | 07/08/2021 | customer profile - allow drop shipping options | 
| 3.2.9 | 07/07/2021 | screen recording - provide cost per thousand and retention interval | 
| 3.2.8 | 07/06/2021 | intgeration logs - min max log date/time retured in filter values | 
| 3.2.7 | 07/05/2021 | integration logger bug fixes | 
| 3.2.6 | 06/25/2021 | integration log: added logger name | 
| 3.2.2 | 06/24/2021 | integration log file mime type added | 
| 3.2.0 | 06/23/2021 | Changed 4 methods due to naming conflicts revealed through swagger validator.  All internal methods, so impact should be negligible | 
| 3.1.50 | 06/23/2021 | Integrated Logging: returning back streamed files for log requests | 
| 3.1.49 | 06/17/2021 | Integrated Logging: standardize the response object from getIntegrationLog method  | 
| 3.1.47 | 06/16/2021 | Integrated Logging Rest API  | 
| 3.1.46 | 06/14/2021 | Screen recording: server side paginated heat map index with url contains filters, Item: channel partner item mapping unit cost override  | 
| 3.1.44 | 06/02/2021 | new boolean flag on items object to allow sharing of reviews between items   | 
| 3.1.43 | 06/01/2021 | fix item serialized name of item serialized name for channel partner item mappings  | 
| 3.1.42 | 06/01/2021 | added quickbooks accounting codes at the tiered level for tiered coupons  | 
| 3.1.41 | 05/21/2021 | screen recording heatmap methods | 
| 3.1.40 | 05/20/2021 | Order.summary.actual_payment_processing field added | 
| 3.1.39 | 05/19/2021 | full deployment to ensure all language SDKs are up to date | 
| 3.1.37 | 05/18/2021 | removed php sdk dependency on ext-mbstring by generating sdk with polyfill requirement.  sdk is more portable now. | 
| 3.1.35 | 05/14/2021 | screen recording histogram data  | 
| 3.1.34 | 05/12/2021 | screen recording preferred language, last x days filter, referrer domain | 
| 3.1.33 | 05/11/2021 | creen recording filter for affiliate id and email | 
| 3.1.32 | 05/06/2021 | customer profile pending loyalty points  | 
| 3.1.31 | 05/06/2021 | Added email domian field to screen recordings for filtering  | 
| 3.1.30 | 04/27/2021 | OrderApi.processPayment now allows a specific amount to be billed  | 
| 3.1.29 | 04/26/2021 | screen recording language iso code | 
| 3.1.28 | 04/26/2021 | screen recording statistics on the setting object | 
| 3.1.27 | 04/20/2021 | bug fix - annotation misspell on new email campaign property |
| 3.1.26 | 04/20/2021 | StoreFront Connumications - flag to end campaign or flow once purchase happens anywhere |
| 3.1.25 | 04/19/2021 | Screen recording UTM campaign and source fields |
| 3.1.24 | 04/16/2021 | Screen recording aggregations on communications campaign/flows |
| 3.1.22 | 04/09/2021 | Move URL filter values into page level view for screen recordings |
| 3.1.18 | 03/17/2021 | Added order query by ship on date |
| 3.1.17 | 03/17/2021 | New coupon - percent off MSRP item |
| 3.1.16 | 03/16/2021 | screen recording filter page parameter names |
| 3.1.15 | 03/15/2021 | fix response from deleteScreenRecordingSegment that should have been void |
| 3.1.14 | 03/15/2021 | sort screen recordings by favorite flag |
| 3.1.13 | 03/02/2021 | new webhook order_payment_failed |
| 3.1.12 | 02/25/2021 | added screen recording visitor_first_seen property |
| 3.1.11 | 02/24/2021 | Added Screen recording visitor number |
| 3.1.10 | 02/24/2021 | Added Screen recording merchant notes |
| 3.1.9 | 02/24/2021 | Allow coupons to be configured as unique with expiration on cart step within StoreFront Communications |
| 3.1.8 | 02/24/2021 | Add flag: screen recording missing event boolean |
| 3.1.5 | 02/12/2021 | Bug Fix: PHP retry logic missing a closing brace. Also screen recording page view data response refactor |
| 3.1.3 | 02/11/2021 | Bug Fix: wrong return type on CustomerApi.validateEmailVerificationToken |
| 3.1.2 | 02/11/2021 | CustomerApi.getEmailVerificationToken, CustomerApi.validateEmailVerificationToken added to allow for custom email verification.  Also added favorite flag to screen recording object |
| 3.1.1 | 02/10/2021 | CustomerApi.getCustomerByEmail() method added |
| 3.1.0 | 02/10/2021 | Minor revision jump.  Added new convenience methods for simple_key use to all api calls.  Updated docs |
| 3.0.75 | 02/01/2021 | StoreFront Communication plan revision (internal use) |
| 3.0.71 | 01/28/2021 | BugFix: PHP SDK retry logic NPE |
| 3.0.70 | 01/26/2021 | Checkout return URL support |
| 3.0.66 | 01/22/2021 | code library attributes (mostly internal dev) |
| 3.0.65 | 01/22/2021 | Added folder support for email campaigns and flows |
| 3.0.64 | 01/20/2021 | Bug fix on revenue per customer field incorrectly named. |
| 3.0.63 | 01/20/2021 | CouponAPI: bug fixes and new method doesCouponCodeExist |
| 3.0.62 | 01/19/2021 | Added retry ability when rate limit is triggered (PHP SDK only) only) Other sdk to follow. |
| 3.0.60 | 01/14/2021 | Working with Ruby SDK |
| 3.0.57 | 12/17/2020 | CouponAPI: Added Buy one get one free coupon |
| 3.0.53 | 12/14/2020 | StoreFrontAPI: added a duplicate method to load the pricing tiers on the StoreFront |
| 3.0.51 | 12/09/2020 | UserAPI: internal bug preventing proper usage of user group creation |
| 3.0.45 | 12/03/2020 | CouponAPI: added partial searches to getCoupon params, added deleteCoupons method, fixed bugs |
| 3.0.44 | 12/03/2020 | Code library updates, intended for internal use |
| 3.0.43 | 12/02/2020 | Added fields to code library to handle versions of published items |
| 3.0.42 | 12/02/2020 | Added display values to CouponApi.getEditorValues to make type dropdowns easy |
| 3.0.41 | 11/17/2020 | New modify cart step option for StoreFront communications |
| 3.0.39 | 11/12/2020 | Added Customer.tax_codes.taxjar_exemption_type |
| 3.0.38 | 11/09/2020 | Added TaxProviderTaxJar.configuration.send_outside_nexus flag |
| 3.0.37 | 11/06/2020 | Added transactional email screenshots for code library |
| 3.0.36 | 11/03/2020 | Added missing constant for pre-order stage |
| 3.0.34 | 10/26/2020 | UserAPI initial release |
| 3.0.33 | 10/23/2020 | Added library_item_oid to StoreFront Communications email object for upcoming code library |
| 3.0.32 | 10/21/2020 | Added new StoreFrontApi.search method that takes a POST instead of a GET |
| 3.0.31 | 10/16/2020 | more dev work on code library (internal) |
| 3.0.30 | 10/08/2020 | development work on code library (internal), first version of UserAPI.  The UserAPI is not live yet. |
| 3.0.29 | 09/29/2020 | new boolean field on coupon: bug fix |
| 3.0.28 | 09/29/2020 | new boolean field on coupon: free item with purchase of another item |
| 3.0.27 | 09/29/2020 | Refactored the code library applyToStoreFront to provide support for marketing emails |
| 3.0.26 | 09/25/2020 | Expose actual shipping and fulfillment costs in the order summary object |
| 3.0.25 | 09/16/2020 | New method: OrderApi.adjustOrderTotal |
| 3.0.24 | 09/10/2020 | Bugfix: incorrect response type on CheckoutAPI.registerAffiliateClick |
| 3.0.23 | 09/02/2020 | Added flag to email plan object.  allow_tracking_emails |
| 3.0.22 | 09/02/2020 | Order object - added tracking details |
| 3.0.21 | 09/01/2020 | break fix in php sdk due to bad namespace |
| 3.0.20 | 09/01/2020 | Added OrderApi.processPayment method |
| 3.0.19 | 08/28/2020 | Code Library development: added kraken parameters for thumbnail image generation. |
| 3.0.17 | 08/26/2020 | cont. development work on Code Library |
| 3.0.14 | 08/19/2020 | development work on Code Library |
| 3.0.13 | 08/18/2020 | development work on Code Library |
| 3.0.12 | 08/13/2020 | screenshot urls for campaigns and flows (storefront communications) |
| 3.0.11 | 08/12/2020 | Refactoring and development for Code Library (not released yet) |
| 3.0.10 | 08/10/2020 | Method for registering an affliate click via the SDK, found within CheckoutAPI |
| 3.0.8 | 08/05/2020 | stub for code library 'getLibraryFilterValues' for populating drop down lists |
| 3.0.4 | 08/05/2020 | fixed misspell of 'version' in LibraryItem object. |
| 3.0.3 | 08/04/2020 | added description to addToLibrary call to allow for initial description |
| 3.0.2 | 08/03/2020 | added option on email render step config to allow override of subject, added flow/campaign flag to end once customer purchases |
| 3.0.1 | 07/27/2020 | added init_json to storefront communication email objects |
| 3.0.0 | 07/01/2020 | upgraded our swagger-codegen fork to the latest swagger source code. this was a major changes so we jumped version numbers.  please test all code. |

Some changes jump version numbers due to multiple commits for bug fixes, omissions, and errors.
At UltraCart, we eat our own dog food, and we increment the version number for every commit in order
to generate a new javascript npm.  For this reason, version gaps will be found in the change log above.
