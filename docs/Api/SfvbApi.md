# ultracart\v2\SfvbApi

All URIs are relative to https://secure.ultracart.com/rest/v2.

Method | HTTP request | Description
------------- | ------------- | -------------
[**addSfvbPageBlogPosts()**](SfvbApi.md#addSfvbPageBlogPosts) | **POST** /sfvb/storefronts/{storefront_oid}/pages/blog_posts/add | Assign blog posts to a page
[**addSfvbPageItems()**](SfvbApi.md#addSfvbPageItems) | **POST** /sfvb/storefronts/{storefront_oid}/pages/items/add | Assign items to a page
[**archiveSfvbCampaign()**](SfvbApi.md#archiveSfvbCampaign) | **PUT** /sfvb/storefronts/{storefront_oid}/campaigns/{campaign_uuid}/archive | Archive or unarchive a campaign
[**archiveSfvbCommsList()**](SfvbApi.md#archiveSfvbCommsList) | **PUT** /sfvb/storefronts/{storefront_oid}/lists/{list_uuid}/archive | Archive an email list
[**archiveSfvbCommsSegment()**](SfvbApi.md#archiveSfvbCommsSegment) | **PUT** /sfvb/storefronts/{storefront_oid}/segments/{segment_uuid}/archive | Archive a segment
[**archiveSfvbFlow()**](SfvbApi.md#archiveSfvbFlow) | **PUT** /sfvb/storefronts/{storefront_oid}/flows/{flow_uuid}/archive | Archive or unarchive a flow
[**archiveSfvbUpsellPath()**](SfvbApi.md#archiveSfvbUpsellPath) | **POST** /sfvb/storefronts/{storefront_oid}/upsell_paths/{upsell_path_oid}/archive | Archive an upsell path
[**attachSfvbBlogPostImage()**](SfvbApi.md#attachSfvbBlogPostImage) | **POST** /sfvb/storefronts/{storefront_oid}/blog_posts/{blog_post_oid}/images/attach | Attach an image to a blog post
[**backfillSfvbCommsFlow()**](SfvbApi.md#backfillSfvbCommsFlow) | **POST** /sfvb/storefronts/{storefront_oid}/comms/flows/{flow_uuid}/backfill | Back populate a live flow, or count who it would enroll
[**checkSfvbRedirect()**](SfvbApi.md#checkSfvbRedirect) | **POST** /sfvb/storefronts/{storefront_oid}/redirects/check | Check a redirect rule without creating it
[**clearSfvbLibraryScreenshot()**](SfvbApi.md#clearSfvbLibraryScreenshot) | **DELETE** /sfvb/storefronts/{storefront_oid}/library/{library_oid}/screenshot | Remove a library entry&#39;s screenshot
[**cloneSfvbCampaign()**](SfvbApi.md#cloneSfvbCampaign) | **POST** /sfvb/storefronts/{storefront_oid}/campaigns/{campaign_uuid}/clone | Copy a campaign on the same storefront
[**cloneSfvbFlow()**](SfvbApi.md#cloneSfvbFlow) | **POST** /sfvb/storefronts/{storefront_oid}/flows/{flow_uuid}/clone | Copy a flow on the same storefront
[**compileSfvbCjson()**](SfvbApi.md#compileSfvbCjson) | **POST** /sfvb/cjson/compile | Compile CJSON to Velocity
[**createSfvbCampaign()**](SfvbApi.md#createSfvbCampaign) | **POST** /sfvb/storefronts/{storefront_oid}/campaigns | Create a draft campaign
[**createSfvbFlow()**](SfvbApi.md#createSfvbFlow) | **POST** /sfvb/storefronts/{storefront_oid}/flows | Create a draft flow
[**createSfvbLibraryEntry()**](SfvbApi.md#createSfvbLibraryEntry) | **POST** /sfvb/storefronts/{storefront_oid}/library | Save a fragment to the library
[**createSfvbPreviewAccess()**](SfvbApi.md#createSfvbPreviewAccess) | **POST** /sfvb/storefronts/{storefront_oid}/preview_access | One time link that opens a preview in a browser with no UltraCart login
[**createSfvbPreviewSession()**](SfvbApi.md#createSfvbPreviewSession) | **POST** /sfvb/storefronts/{storefront_oid}/preview_sessions | Create a preview session
[**deleteSfvbAffiliateNetwork()**](SfvbApi.md#deleteSfvbAffiliateNetwork) | **DELETE** /sfvb/storefronts/{storefront_oid}/tracking/affiliate_networks/{affiliate_network_oid} | Delete an affiliate network
[**deleteSfvbApproval()**](SfvbApi.md#deleteSfvbApproval) | **DELETE** /sfvb/approvals/{approval_id} | Cancel a pending approval request
[**deleteSfvbBlogPost()**](SfvbApi.md#deleteSfvbBlogPost) | **DELETE** /sfvb/storefronts/{storefront_oid}/blog_posts/{blog_post_oid} | Delete a blog post
[**deleteSfvbCommsCampaignFolder()**](SfvbApi.md#deleteSfvbCommsCampaignFolder) | **DELETE** /sfvb/storefronts/{storefront_oid}/campaign_folders/{folder_uuid} | Delete a campaign folder
[**deleteSfvbCommsFlowFolder()**](SfvbApi.md#deleteSfvbCommsFlowFolder) | **DELETE** /sfvb/storefronts/{storefront_oid}/flow_folders/{folder_uuid} | Delete a flow folder
[**deleteSfvbCommsFolder()**](SfvbApi.md#deleteSfvbCommsFolder) | **DELETE** /sfvb/storefronts/{storefront_oid}/list_segment_folders/{folder_uuid} | Delete a list and segment folder
[**deleteSfvbCommsSendingDomain()**](SfvbApi.md#deleteSfvbCommsSendingDomain) | **DELETE** /sfvb/comms/sending_domains/{domain} | Remove a sending domain
[**deleteSfvbCommsTwilioAccount()**](SfvbApi.md#deleteSfvbCommsTwilioAccount) | **DELETE** /sfvb/comms/twilio_account | Remove the Twilio account
[**deleteSfvbCoupon()**](SfvbApi.md#deleteSfvbCoupon) | **DELETE** /sfvb/coupons/{coupon_oid} | Delete a coupon
[**deleteSfvbFile()**](SfvbApi.md#deleteSfvbFile) | **DELETE** /sfvb/storefronts/{storefront_oid}/files | Delete a storefront file
[**deleteSfvbItemAttribute()**](SfvbApi.md#deleteSfvbItemAttribute) | **DELETE** /sfvb/storefronts/{storefront_oid}/items/attributes | Delete an attribute from an item
[**deleteSfvbItemMultimedia()**](SfvbApi.md#deleteSfvbItemMultimedia) | **DELETE** /sfvb/storefronts/{storefront_oid}/items/multimedia | Detach an image from an item
[**deleteSfvbLibraryEntry()**](SfvbApi.md#deleteSfvbLibraryEntry) | **DELETE** /sfvb/storefronts/{storefront_oid}/library/{library_oid} | Delete or retire a library entry
[**deleteSfvbNotFoundEntry()**](SfvbApi.md#deleteSfvbNotFoundEntry) | **DELETE** /sfvb/storefronts/{storefront_oid}/not_found/{not_found_id} | Remove a 404 path from the log
[**deleteSfvbPageMultimedia()**](SfvbApi.md#deleteSfvbPageMultimedia) | **DELETE** /sfvb/storefronts/{storefront_oid}/pages/multimedia | Detach an image from a page
[**deleteSfvbPreviewSession()**](SfvbApi.md#deleteSfvbPreviewSession) | **DELETE** /sfvb/storefronts/{storefront_oid}/preview_sessions/{preview_session_id} | Delete a preview session
[**deleteSfvbRedirect()**](SfvbApi.md#deleteSfvbRedirect) | **DELETE** /sfvb/storefronts/{storefront_oid}/redirects/{redirect_id} | Delete a redirect rule
[**deleteSfvbRedirects()**](SfvbApi.md#deleteSfvbRedirects) | **POST** /sfvb/storefronts/{storefront_oid}/redirects/delete | Delete up to 5,000 redirect rules in one call
[**deleteSfvbSecretRequest()**](SfvbApi.md#deleteSfvbSecretRequest) | **DELETE** /sfvb/secrets/{request_id} | Cancel a pending secret request
[**deleteSfvbSequenceStep()**](SfvbApi.md#deleteSfvbSequenceStep) | **DELETE** /sfvb/storefronts/{storefront_oid}/sequences/{sequence_uuid}/steps/{step_uuid} | Remove one step
[**deleteSfvbSmartAttribution()**](SfvbApi.md#deleteSfvbSmartAttribution) | **DELETE** /sfvb/storefronts/{storefront_oid}/smart_attribution | Delete a storefront&#39;s Smart Attribution configuration
[**deleteSfvbTrackingProvider()**](SfvbApi.md#deleteSfvbTrackingProvider) | **DELETE** /sfvb/storefronts/{storefront_oid}/tracking/providers/{provider} | Clear one tracking provider
[**deleteSfvbUtmShortcode()**](SfvbApi.md#deleteSfvbUtmShortcode) | **DELETE** /sfvb/storefronts/{storefront_oid}/utm_shortcodes/{shortcode_oid} | Delete a UTM shortcode
[**detachSfvbBlogPostImage()**](SfvbApi.md#detachSfvbBlogPostImage) | **POST** /sfvb/storefronts/{storefront_oid}/blog_posts/{blog_post_oid}/images/detach | Detach an image from a blog post
[**disableSfvbI18nLanguage()**](SfvbApi.md#disableSfvbI18nLanguage) | **POST** /sfvb/storefronts/{storefront_oid}/i18n/languages/{code}/disable | Disable a language
[**disableSfvbUpsellOffer()**](SfvbApi.md#disableSfvbUpsellOffer) | **POST** /sfvb/storefronts/{storefront_oid}/upsell_offers/{upsell_offer_oid}/disable | Disable an upsell offer
[**disableSfvbUpsellPath()**](SfvbApi.md#disableSfvbUpsellPath) | **POST** /sfvb/storefronts/{storefront_oid}/upsell_paths/{upsell_path_oid}/disable | Disable an upsell path
[**downloadSfvbFile()**](SfvbApi.md#downloadSfvbFile) | **GET** /sfvb/storefronts/{storefront_oid}/files/download | Read a storefront file&#39;s raw bytes
[**dryRunSfvbBlogPostTranslationBatch()**](SfvbApi.md#dryRunSfvbBlogPostTranslationBatch) | **POST** /sfvb/storefronts/{storefront_oid}/blog_posts/translations/batch/dry_run | Check hand translations across many blog posts without storing them
[**dryRunSfvbCouponItemBatch()**](SfvbApi.md#dryRunSfvbCouponItemBatch) | **POST** /sfvb/coupons/item_batch/dry_run | Check item changes across coupons without writing them
[**dryRunSfvbItemAttributeBatch()**](SfvbApi.md#dryRunSfvbItemAttributeBatch) | **POST** /sfvb/storefronts/{storefront_oid}/items/attributes/batch/dry_run | Check attribute changes across many items without writing them
[**dryRunSfvbItemDefaultPage()**](SfvbApi.md#dryRunSfvbItemDefaultPage) | **POST** /sfvb/storefronts/{storefront_oid}/items/default_page/dry_run | Check moving items&#39; default (canonical) pages
[**dryRunSfvbItemTranslationBatch()**](SfvbApi.md#dryRunSfvbItemTranslationBatch) | **POST** /sfvb/storefronts/{storefront_oid}/items/translations/batch/dry_run | Check hand translations across many items without storing them
[**dryRunSfvbPageTranslationBatch()**](SfvbApi.md#dryRunSfvbPageTranslationBatch) | **POST** /sfvb/storefronts/{storefront_oid}/pages/translations/batch/dry_run | Check hand translations across many pages without storing them
[**dryRunSfvbRedirectDelete()**](SfvbApi.md#dryRunSfvbRedirectDelete) | **POST** /sfvb/storefronts/{storefront_oid}/redirects/delete/dry_run | Check a batch delete of redirect rules without writing it
[**dryRunSfvbRedirectImport()**](SfvbApi.md#dryRunSfvbRedirectImport) | **POST** /sfvb/storefronts/{storefront_oid}/redirects/import/dry_run | Check a redirect import without writing it
[**duplicateSfvbLibraryEntry()**](SfvbApi.md#duplicateSfvbLibraryEntry) | **POST** /sfvb/storefronts/{storefront_oid}/library/{library_oid}/duplicate | Copy a library entry into a new private entry
[**duplicateSfvbPage()**](SfvbApi.md#duplicateSfvbPage) | **POST** /sfvb/storefronts/{storefront_oid}/pages/duplicate | Copy a page to a new path
[**duplicateSfvbTheme()**](SfvbApi.md#duplicateSfvbTheme) | **POST** /sfvb/storefronts/{storefront_oid}/themes/{theme_oid}/duplicate | Duplicate a theme
[**duplicateSfvbUpsellOffer()**](SfvbApi.md#duplicateSfvbUpsellOffer) | **POST** /sfvb/storefronts/{storefront_oid}/upsell_offers/{upsell_offer_oid}/duplicate | Duplicate an upsell offer
[**duplicateSfvbUpsellPath()**](SfvbApi.md#duplicateSfvbUpsellPath) | **POST** /sfvb/storefronts/{storefront_oid}/upsell_paths/{upsell_path_oid}/duplicate | Duplicate an upsell path or one of its variations
[**enableSfvbI18nLanguage()**](SfvbApi.md#enableSfvbI18nLanguage) | **POST** /sfvb/storefronts/{storefront_oid}/i18n/languages/{code}/enable | Enable a language
[**enableSfvbSmartAttribution()**](SfvbApi.md#enableSfvbSmartAttribution) | **POST** /sfvb/storefronts/{storefront_oid}/smart_attribution/enable | Turn Smart Attribution on in report_only mode
[**enableSfvbUpsellOffer()**](SfvbApi.md#enableSfvbUpsellOffer) | **POST** /sfvb/storefronts/{storefront_oid}/upsell_offers/{upsell_offer_oid}/enable | Enable an upsell offer
[**enableSfvbUpsellPath()**](SfvbApi.md#enableSfvbUpsellPath) | **POST** /sfvb/storefronts/{storefront_oid}/upsell_paths/{upsell_path_oid}/enable | Enable an upsell path
[**endSfvbExperiment()**](SfvbApi.md#endSfvbExperiment) | **POST** /sfvb/storefronts/{storefront_oid}/experiments/{experiment_oid}/end | End an experiment
[**exportSfvbNotFound()**](SfvbApi.md#exportSfvbNotFound) | **GET** /sfvb/storefronts/{storefront_oid}/not_found/export | Export the open 404 paths
[**favoriteSfvbLibraryEntry()**](SfvbApi.md#favoriteSfvbLibraryEntry) | **PUT** /sfvb/storefronts/{storefront_oid}/library/{library_oid}/favorite | Favorite a library entry
[**fixSfvbNotFoundEntry()**](SfvbApi.md#fixSfvbNotFoundEntry) | **POST** /sfvb/storefronts/{storefront_oid}/not_found/{not_found_id}/fixed | Mark a 404 path fixed
[**flushSfvbStoreFrontCache()**](SfvbApi.md#flushSfvbStoreFrontCache) | **POST** /sfvb/cache/flush | Flush the StoreFront page cache
[**getSfvbAffiliateNetwork()**](SfvbApi.md#getSfvbAffiliateNetwork) | **GET** /sfvb/storefronts/{storefront_oid}/tracking/affiliate_networks/{affiliate_network_oid} | Read one affiliate network
[**getSfvbAffiliateNetworks()**](SfvbApi.md#getSfvbAffiliateNetworks) | **GET** /sfvb/storefronts/{storefront_oid}/tracking/affiliate_networks | List a storefront&#39;s affiliate networks
[**getSfvbApproval()**](SfvbApi.md#getSfvbApproval) | **GET** /sfvb/approvals/{approval_id} | Read one approval request
[**getSfvbApprovals()**](SfvbApi.md#getSfvbApprovals) | **GET** /sfvb/approvals | List this sign-in&#39;s approval requests
[**getSfvbBlogPost()**](SfvbApi.md#getSfvbBlogPost) | **GET** /sfvb/storefronts/{storefront_oid}/blog_posts/{blog_post_oid} | Read a blog post
[**getSfvbBlogPostTranslations()**](SfvbApi.md#getSfvbBlogPostTranslations) | **GET** /sfvb/storefronts/{storefront_oid}/blog_posts/{blog_post_oid}/translations | Read a blog post&#39;s title, body and excerpt translations
[**getSfvbCampaign()**](SfvbApi.md#getSfvbCampaign) | **GET** /sfvb/storefronts/{storefront_oid}/campaigns/{campaign_uuid} | Get a campaign
[**getSfvbCjsonUsedElements()**](SfvbApi.md#getSfvbCjsonUsedElements) | **POST** /sfvb/cjson/elements | Element types used by a container
[**getSfvbCodeLibraryEmail()**](SfvbApi.md#getSfvbCodeLibraryEmail) | **GET** /sfvb/storefronts/{storefront_oid}/code_library/emails/{library_item_oid} | One code library email item, with its body and file list
[**getSfvbCommsCampaignFolder()**](SfvbApi.md#getSfvbCommsCampaignFolder) | **GET** /sfvb/storefronts/{storefront_oid}/campaign_folders/{folder_uuid} | Read one campaign folder
[**getSfvbCommsCampaignFolders()**](SfvbApi.md#getSfvbCommsCampaignFolders) | **GET** /sfvb/storefronts/{storefront_oid}/campaign_folders | List the campaign folders
[**getSfvbCommsDashboardStats()**](SfvbApi.md#getSfvbCommsDashboardStats) | **GET** /sfvb/storefronts/{storefront_oid}/comms/stats/dashboard | Read every flow&#39;s and campaign&#39;s counts over a window, with the account&#39;s daily sending
[**getSfvbCommsEmailClicks()**](SfvbApi.md#getSfvbCommsEmailClicks) | **GET** /sfvb/storefronts/{storefront_oid}/comms/sequences/{commseq_uuid}/emails/{email_uuid}/clicks | Read each link in one email and how often it was clicked
[**getSfvbCommsFlowFolder()**](SfvbApi.md#getSfvbCommsFlowFolder) | **GET** /sfvb/storefronts/{storefront_oid}/flow_folders/{folder_uuid} | Read one flow folder
[**getSfvbCommsFlowFolders()**](SfvbApi.md#getSfvbCommsFlowFolders) | **GET** /sfvb/storefronts/{storefront_oid}/flow_folders | List the flow folders
[**getSfvbCommsFolder()**](SfvbApi.md#getSfvbCommsFolder) | **GET** /sfvb/storefronts/{storefront_oid}/list_segment_folders/{folder_uuid} | Read one list and segment folder
[**getSfvbCommsFolders()**](SfvbApi.md#getSfvbCommsFolders) | **GET** /sfvb/storefronts/{storefront_oid}/list_segment_folders | List the list and segment folders
[**getSfvbCommsList()**](SfvbApi.md#getSfvbCommsList) | **GET** /sfvb/storefronts/{storefront_oid}/lists/{list_uuid} | Read one email list
[**getSfvbCommsListMembers()**](SfvbApi.md#getSfvbCommsListMembers) | **GET** /sfvb/storefronts/{storefront_oid}/lists/{list_uuid}/members | Read one page of a list&#39;s members
[**getSfvbCommsLookup()**](SfvbApi.md#getSfvbCommsLookup) | **GET** /sfvb/comms/lookup | Find which storefront a communications uuid lives on
[**getSfvbCommsPlan()**](SfvbApi.md#getSfvbCommsPlan) | **GET** /sfvb/storefronts/{storefront_oid}/comms/plan | Read the account&#39;s communications plan and sending health
[**getSfvbCommsProviders()**](SfvbApi.md#getSfvbCommsProviders) | **GET** /sfvb/storefronts/{storefront_oid}/comms/providers | List the email providers the account can import lists from
[**getSfvbCommsSegment()**](SfvbApi.md#getSfvbCommsSegment) | **GET** /sfvb/storefronts/{storefront_oid}/segments/{segment_uuid} | Read one segment, with its rule
[**getSfvbCommsSegmentMembers()**](SfvbApi.md#getSfvbCommsSegmentMembers) | **GET** /sfvb/storefronts/{storefront_oid}/segments/{segment_uuid}/members | Read one page of a segment&#39;s members
[**getSfvbCommsSendingDomain()**](SfvbApi.md#getSfvbCommsSendingDomain) | **GET** /sfvb/comms/sending_domains/{domain} | Read a sending domain
[**getSfvbCommsSendingDomains()**](SfvbApi.md#getSfvbCommsSendingDomains) | **GET** /sfvb/comms/sending_domains | List the sending domains
[**getSfvbCommsSequenceStats()**](SfvbApi.md#getSfvbCommsSequenceStats) | **GET** /sfvb/storefronts/{storefront_oid}/comms/sequences/{commseq_uuid}/stats | Read a flow&#39;s or campaign&#39;s counts, overall and step by step
[**getSfvbCommsSettings()**](SfvbApi.md#getSfvbCommsSettings) | **GET** /sfvb/storefronts/{storefront_oid}/comms/settings | Read a storefront&#39;s communications settings
[**getSfvbCommsTemplate()**](SfvbApi.md#getSfvbCommsTemplate) | **GET** /sfvb/storefronts/{storefront_oid}/comms/templates/{email_template_oid} | Read one saved email template&#39;s body
[**getSfvbCommsTemplates()**](SfvbApi.md#getSfvbCommsTemplates) | **GET** /sfvb/storefronts/{storefront_oid}/comms/templates | List the email templates a new email can start from
[**getSfvbCommsTwilioAccount()**](SfvbApi.md#getSfvbCommsTwilioAccount) | **GET** /sfvb/comms/twilio_account | Read the Twilio account
[**getSfvbCommsUnreferenced()**](SfvbApi.md#getSfvbCommsUnreferenced) | **GET** /sfvb/storefronts/{storefront_oid}/comms/unreferenced | List the emails and postcards on a storefront that no step names
[**getSfvbContainer()**](SfvbApi.md#getSfvbContainer) | **GET** /sfvb/storefronts/{storefront_oid}/containers/{owner_type}/{owner_object_id} | Read a container stored outside the file system
[**getSfvbContainerVersion()**](SfvbApi.md#getSfvbContainerVersion) | **GET** /sfvb/storefronts/{storefront_oid}/container_versions/{container_history_oid} | Read the CJSON stored in one container history entry
[**getSfvbCoupon()**](SfvbApi.md#getSfvbCoupon) | **GET** /sfvb/coupons/{coupon_oid} | Read a coupon
[**getSfvbCouponByCode()**](SfvbApi.md#getSfvbCouponByCode) | **GET** /sfvb/coupons/by_code/{merchant_code} | Read a coupon by its code
[**getSfvbCouponHistory()**](SfvbApi.md#getSfvbCouponHistory) | **GET** /sfvb/coupons/{coupon_oid}/history | Read a coupon&#39;s changes
[**getSfvbCoupons()**](SfvbApi.md#getSfvbCoupons) | **GET** /sfvb/coupons | List coupons
[**getSfvbDocsGap()**](SfvbApi.md#getSfvbDocsGap) | **GET** /sfvb/docs/gaps/{report_id} | Get a documentation-gap report&#39;s status
[**getSfvbElement()**](SfvbApi.md#getSfvbElement) | **GET** /sfvb/elements/{element_type} | Configuration schema and field card for one element type
[**getSfvbEmail()**](SfvbApi.md#getSfvbEmail) | **GET** /sfvb/storefronts/{storefront_oid}/emails/{email_uuid} | Get a flow or campaign email&#39;s subject and preview text
[**getSfvbEvents()**](SfvbApi.md#getSfvbEvents) | **GET** /sfvb/events | Replay events
[**getSfvbEventsAuthorization()**](SfvbApi.md#getSfvbEventsAuthorization) | **PUT** /sfvb/events/auth | Open the event stream
[**getSfvbExperiment()**](SfvbApi.md#getSfvbExperiment) | **GET** /sfvb/storefronts/{storefront_oid}/experiments/{experiment_oid} | Read one experiment and its statistics
[**getSfvbExperimentObjectives()**](SfvbApi.md#getSfvbExperimentObjectives) | **GET** /sfvb/storefronts/{storefront_oid}/experiments/objectives | List the objectives an experiment can optimize
[**getSfvbFileContent()**](SfvbApi.md#getSfvbFileContent) | **GET** /sfvb/storefronts/{storefront_oid}/files/content | Read a storefront file
[**getSfvbFileContents()**](SfvbApi.md#getSfvbFileContents) | **POST** /sfvb/storefronts/{storefront_oid}/files/content | Read several storefront files
[**getSfvbFileUploadUrl()**](SfvbApi.md#getSfvbFileUploadUrl) | **GET** /sfvb/storefronts/{storefront_oid}/files/upload_url/{extension} | Get a URL to upload a binary asset to
[**getSfvbFlow()**](SfvbApi.md#getSfvbFlow) | **GET** /sfvb/storefronts/{storefront_oid}/flows/{flow_uuid} | Get a flow
[**getSfvbI18nGlossary()**](SfvbApi.md#getSfvbI18nGlossary) | **GET** /sfvb/storefronts/{storefront_oid}/i18n/glossary | Read the storefront&#39;s translation glossary
[**getSfvbI18nLanguages()**](SfvbApi.md#getSfvbI18nLanguages) | **GET** /sfvb/storefronts/{storefront_oid}/i18n/languages | List a storefront&#39;s languages
[**getSfvbI18nMachineTranslations()**](SfvbApi.md#getSfvbI18nMachineTranslations) | **GET** /sfvb/storefronts/{storefront_oid}/i18n/machine_translations | Read where a widget setting&#39;s translations come from
[**getSfvbI18nMessage()**](SfvbApi.md#getSfvbI18nMessage) | **GET** /sfvb/storefronts/{storefront_oid}/i18n/messages/{key} | Read one built-in message
[**getSfvbI18nMessageMachineTranslations()**](SfvbApi.md#getSfvbI18nMessageMachineTranslations) | **GET** /sfvb/storefronts/{storefront_oid}/i18n/messages/{key}/machine_translations | Read where a message&#39;s translations come from
[**getSfvbItem()**](SfvbApi.md#getSfvbItem) | **GET** /sfvb/storefronts/{storefront_oid}/items | Read an item&#39;s storefront facing content
[**getSfvbItemPages()**](SfvbApi.md#getSfvbItemPages) | **GET** /sfvb/storefronts/{storefront_oid}/items/pages | Read the pages an item is on and its default page
[**getSfvbItemPreorder()**](SfvbApi.md#getSfvbItemPreorder) | **GET** /sfvb/storefronts/{storefront_oid}/items/preorder | Read an item&#39;s pre-order flag and ETA
[**getSfvbItemPreorderChildren()**](SfvbApi.md#getSfvbItemPreorderChildren) | **GET** /sfvb/storefronts/{storefront_oid}/items/preorder/children | Read the pre-order flag and ETA of a parent item&#39;s variations
[**getSfvbItemPricing()**](SfvbApi.md#getSfvbItemPricing) | **GET** /sfvb/storefronts/{storefront_oid}/items/pricing | Read what an item charges
[**getSfvbItemRelated()**](SfvbApi.md#getSfvbItemRelated) | **GET** /sfvb/storefronts/{storefront_oid}/items/related | Read an item&#39;s related items
[**getSfvbItemTranslations()**](SfvbApi.md#getSfvbItemTranslations) | **GET** /sfvb/storefronts/{storefront_oid}/items/translations | Read an item&#39;s title, extended description and text attribute translations
[**getSfvbItemVariations()**](SfvbApi.md#getSfvbItemVariations) | **GET** /sfvb/storefronts/{storefront_oid}/items/variations | Read an item&#39;s variations
[**getSfvbLibraryEntry()**](SfvbApi.md#getSfvbLibraryEntry) | **GET** /sfvb/storefronts/{storefront_oid}/library/{library_oid} | Read one library entry including its CJSON
[**getSfvbLibraryHistory()**](SfvbApi.md#getSfvbLibraryHistory) | **GET** /sfvb/storefronts/{storefront_oid}/library/{library_oid}/history | List a library entry&#39;s published revisions
[**getSfvbLibraryShareTargets()**](SfvbApi.md#getSfvbLibraryShareTargets) | **GET** /sfvb/storefronts/{storefront_oid}/library/share_targets | List the accounts a library entry can be shared with
[**getSfvbLibraryTaxonomy()**](SfvbApi.md#getSfvbLibraryTaxonomy) | **GET** /sfvb/storefronts/{storefront_oid}/library/taxonomy | List the allowed library tags
[**getSfvbMenu()**](SfvbApi.md#getSfvbMenu) | **GET** /sfvb/storefronts/{storefront_oid}/menus/{code} | Read one store menu and its entries
[**getSfvbMenus()**](SfvbApi.md#getSfvbMenus) | **GET** /sfvb/storefronts/{storefront_oid}/menus | List a storefront&#39;s store menus
[**getSfvbNotFound()**](SfvbApi.md#getSfvbNotFound) | **GET** /sfvb/storefronts/{storefront_oid}/not_found | List the paths that answered 404
[**getSfvbNotFoundEntry()**](SfvbApi.md#getSfvbNotFoundEntry) | **GET** /sfvb/storefronts/{storefront_oid}/not_found/{not_found_id} | Read one 404 path with its recent hits
[**getSfvbNotFoundPage()**](SfvbApi.md#getSfvbNotFoundPage) | **GET** /sfvb/storefronts/{storefront_oid}/not_found_page | What renders the storefront&#39;s 404 page
[**getSfvbNotFoundSummary()**](SfvbApi.md#getSfvbNotFoundSummary) | **GET** /sfvb/storefronts/{storefront_oid}/not_found/summary | The 404 log&#39;s trend
[**getSfvbOrderPageViewHistory()**](SfvbApi.md#getSfvbOrderPageViewHistory) | **GET** /sfvb/storefronts/{storefront_oid}/orders/{order_id}/page_view_history | Read an order&#39;s page view history and the analytics provider events of its session
[**getSfvbPage()**](SfvbApi.md#getSfvbPage) | **GET** /sfvb/storefronts/{storefront_oid}/pages | Read a page&#39;s attributes and images
[**getSfvbPageBlogPosts()**](SfvbApi.md#getSfvbPageBlogPosts) | **GET** /sfvb/storefronts/{storefront_oid}/pages/blog_posts | Read the blog posts assigned to a page
[**getSfvbPageItems()**](SfvbApi.md#getSfvbPageItems) | **GET** /sfvb/storefronts/{storefront_oid}/pages/items | Read the items assigned to a page
[**getSfvbPageSelectors()**](SfvbApi.md#getSfvbPageSelectors) | **GET** /sfvb/storefronts/{storefront_oid}/pages/selectors | Read a page&#39;s selectors
[**getSfvbPageTranslations()**](SfvbApi.md#getSfvbPageTranslations) | **GET** /sfvb/storefronts/{storefront_oid}/pages/translations | Read a page&#39;s title, description and text attribute translations
[**getSfvbPostcardTracking()**](SfvbApi.md#getSfvbPostcardTracking) | **GET** /sfvb/storefronts/{storefront_oid}/postcards/{postcard_uuid}/tracking | Read one page of the cards mailed for a postcard
[**getSfvbPreviewUrl()**](SfvbApi.md#getSfvbPreviewUrl) | **GET** /sfvb/storefronts/{storefront_oid}/preview_sessions/{preview_session_id}/url | URL that renders a preview session
[**getSfvbRecording()**](SfvbApi.md#getSfvbRecording) | **GET** /sfvb/storefronts/{storefront_oid}/recordings/{screen_recording_uuid} | Get a screen recording
[**getSfvbRecordingPageViewEvents()**](SfvbApi.md#getSfvbRecordingPageViewEvents) | **GET** /sfvb/storefronts/{storefront_oid}/recordings/{screen_recording_uuid}/page_views/{screen_recording_page_view_uuid}/events | Get one recorded page view&#39;s replay events
[**getSfvbRecordingSettings()**](SfvbApi.md#getSfvbRecordingSettings) | **GET** /sfvb/storefronts/{storefront_oid}/recording_settings | Get the storefront&#39;s screen recording settings
[**getSfvbRedirect()**](SfvbApi.md#getSfvbRedirect) | **GET** /sfvb/storefronts/{storefront_oid}/redirects/{redirect_id} | Read one redirect rule
[**getSfvbRedirects()**](SfvbApi.md#getSfvbRedirects) | **GET** /sfvb/storefronts/{storefront_oid}/redirects | List the storefront&#39;s redirect rules
[**getSfvbSearchFacets()**](SfvbApi.md#getSfvbSearchFacets) | **GET** /sfvb/storefronts/{storefront_oid}/search/facets | Read the storefront&#39;s faceted search configuration
[**getSfvbSecretKinds()**](SfvbApi.md#getSfvbSecretKinds) | **GET** /sfvb/secrets/kinds | List the secrets this server collects
[**getSfvbSecretRequest()**](SfvbApi.md#getSfvbSecretRequest) | **GET** /sfvb/secrets/{request_id} | Read one secret request
[**getSfvbSecretRequests()**](SfvbApi.md#getSfvbSecretRequests) | **GET** /sfvb/secrets | List this sign-in&#39;s secret requests
[**getSfvbSequence()**](SfvbApi.md#getSfvbSequence) | **GET** /sfvb/storefronts/{storefront_oid}/sequences/{sequence_uuid} | Get a campaign&#39;s or flow&#39;s steps as a tree
[**getSfvbSequenceStepDispatchLogs()**](SfvbApi.md#getSfvbSequenceStepDispatchLogs) | **GET** /sfvb/storefronts/{storefront_oid}/sequences/{sequence_uuid}/steps/{step_uuid}/dispatch_logs | Read a flow or campaign step&#39;s dispatch log and counts
[**getSfvbServerLog()**](SfvbApi.md#getSfvbServerLog) | **GET** /sfvb/storefronts/{storefront_oid}/logs/{log_id} | Get one storefront render log
[**getSfvbSession()**](SfvbApi.md#getSfvbSession) | **GET** /sfvb/session | Who this token is
[**getSfvbSiteAttributes()**](SfvbApi.md#getSfvbSiteAttributes) | **GET** /sfvb/storefronts/{storefront_oid}/attributes | Read a storefront&#39;s site attributes
[**getSfvbSiteSeo()**](SfvbApi.md#getSfvbSiteSeo) | **GET** /sfvb/storefronts/{storefront_oid}/seo | Read a storefront&#39;s search engine settings
[**getSfvbSitemaps()**](SfvbApi.md#getSfvbSitemaps) | **GET** /sfvb/storefronts/{storefront_oid}/sitemaps | Read a storefront&#39;s sitemaps and robots.txt
[**getSfvbSmartAttribution()**](SfvbApi.md#getSfvbSmartAttribution) | **GET** /sfvb/storefronts/{storefront_oid}/smart_attribution | Read a storefront&#39;s Smart Attribution configuration
[**getSfvbTestOrders()**](SfvbApi.md#getSfvbTestOrders) | **GET** /sfvb/storefronts/{storefront_oid}/test_orders | List recent test orders
[**getSfvbTheme()**](SfvbApi.md#getSfvbTheme) | **GET** /sfvb/storefronts/{storefront_oid}/themes/{theme_oid} | Get a theme
[**getSfvbThemeAttributes()**](SfvbApi.md#getSfvbThemeAttributes) | **GET** /sfvb/storefronts/{storefront_oid}/themes/{theme_oid}/attributes | Read a theme&#39;s colors, fonts and settings
[**getSfvbThemeJob()**](SfvbApi.md#getSfvbThemeJob) | **GET** /sfvb/storefronts/{storefront_oid}/theme_jobs/{job_id} | Status of an asynchronous theme job
[**getSfvbThemeUpgradeCheck()**](SfvbApi.md#getSfvbThemeUpgradeCheck) | **GET** /sfvb/storefronts/{storefront_oid}/themes/{theme_oid}/upgrade_check | Check what upgrading a theme would do
[**getSfvbTrackingCheckPlan()**](SfvbApi.md#getSfvbTrackingCheckPlan) | **GET** /sfvb/storefronts/{storefront_oid}/tracking/check_plan | Plan a browser check of a storefront&#39;s tracking
[**getSfvbTrackingHtml()**](SfvbApi.md#getSfvbTrackingHtml) | **GET** /sfvb/storefronts/{storefront_oid}/tracking/html/{slot} | Read one custom tracking HTML slot
[**getSfvbTrackingHtmlSlots()**](SfvbApi.md#getSfvbTrackingHtmlSlots) | **GET** /sfvb/storefronts/{storefront_oid}/tracking/html | List a storefront&#39;s custom tracking HTML slots
[**getSfvbTrackingProvider()**](SfvbApi.md#getSfvbTrackingProvider) | **GET** /sfvb/storefronts/{storefront_oid}/tracking/providers/{provider} | Read one tracking provider
[**getSfvbTrackingProviders()**](SfvbApi.md#getSfvbTrackingProviders) | **GET** /sfvb/storefronts/{storefront_oid}/tracking/providers | List a storefront&#39;s tracking providers
[**getSfvbTrackingSettings()**](SfvbApi.md#getSfvbTrackingSettings) | **GET** /sfvb/storefronts/{storefront_oid}/tracking | Read a storefront&#39;s privacy rules and advanced conversion settings
[**getSfvbTransactionalEmail()**](SfvbApi.md#getSfvbTransactionalEmail) | **GET** /sfvb/storefronts/{storefront_oid}/transactional_emails/{file_name} | Read a transactional email&#39;s subject, delivery options, sender and text message
[**getSfvbTransactionalEmails()**](SfvbApi.md#getSfvbTransactionalEmails) | **GET** /sfvb/storefronts/{storefront_oid}/transactional_emails | List the transactional emails a storefront sends
[**getSfvbUpsellOffer()**](SfvbApi.md#getSfvbUpsellOffer) | **GET** /sfvb/storefronts/{storefront_oid}/upsell_offers/{upsell_offer_oid} | Get an upsell offer
[**getSfvbUpsellPath()**](SfvbApi.md#getSfvbUpsellPath) | **GET** /sfvb/storefronts/{storefront_oid}/upsell_paths/{upsell_path_oid} | Get an upsell path
[**getSfvbUtmShortcode()**](SfvbApi.md#getSfvbUtmShortcode) | **GET** /sfvb/storefronts/{storefront_oid}/utm_shortcodes/{shortcode_oid} | Read one UTM shortcode
[**getSfvbUtmShortcodes()**](SfvbApi.md#getSfvbUtmShortcodes) | **GET** /sfvb/storefronts/{storefront_oid}/utm_shortcodes | List a storefront&#39;s UTM shortcodes
[**getSfvbVersion()**](SfvbApi.md#getSfvbVersion) | **GET** /sfvb/version | Compiler version for this merchant
[**ignoreSfvbNotFoundEntry()**](SfvbApi.md#ignoreSfvbNotFoundEntry) | **POST** /sfvb/storefronts/{storefront_oid}/not_found/{not_found_id}/ignore | Ignore a 404 path
[**importSfvbCommsProviderLists()**](SfvbApi.md#importSfvbCommsProviderLists) | **POST** /sfvb/storefronts/{storefront_oid}/comms/providers/import | Import lists from another email provider
[**importSfvbRedirects()**](SfvbApi.md#importSfvbRedirects) | **POST** /sfvb/storefronts/{storefront_oid}/redirects/import | Apply a reviewed redirect import
[**insertSfvbAffiliateNetwork()**](SfvbApi.md#insertSfvbAffiliateNetwork) | **POST** /sfvb/storefronts/{storefront_oid}/tracking/affiliate_networks | Add an affiliate network
[**insertSfvbApproval()**](SfvbApi.md#insertSfvbApproval) | **POST** /sfvb/approvals | Request a human approval
[**insertSfvbBlogPost()**](SfvbApi.md#insertSfvbBlogPost) | **POST** /sfvb/storefronts/{storefront_oid}/blog_posts | Create a blog post
[**insertSfvbCodeLibraryEmail()**](SfvbApi.md#insertSfvbCodeLibraryEmail) | **POST** /sfvb/storefronts/{storefront_oid}/code_library/emails | Save a reusable email to this account&#39;s code library
[**insertSfvbCommsCampaignFolder()**](SfvbApi.md#insertSfvbCommsCampaignFolder) | **POST** /sfvb/storefronts/{storefront_oid}/campaign_folders | Create a campaign folder
[**insertSfvbCommsFlowFolder()**](SfvbApi.md#insertSfvbCommsFlowFolder) | **POST** /sfvb/storefronts/{storefront_oid}/flow_folders | Create a flow folder
[**insertSfvbCommsFolder()**](SfvbApi.md#insertSfvbCommsFolder) | **POST** /sfvb/storefronts/{storefront_oid}/list_segment_folders | Create a list and segment folder
[**insertSfvbCommsList()**](SfvbApi.md#insertSfvbCommsList) | **POST** /sfvb/storefronts/{storefront_oid}/lists | Create an email list
[**insertSfvbCommsSegment()**](SfvbApi.md#insertSfvbCommsSegment) | **POST** /sfvb/storefronts/{storefront_oid}/segments | Create a segment
[**insertSfvbCommsSendingDomain()**](SfvbApi.md#insertSfvbCommsSendingDomain) | **POST** /sfvb/comms/sending_domains | Add a sending domain
[**insertSfvbCommsTwilioAccount()**](SfvbApi.md#insertSfvbCommsTwilioAccount) | **POST** /sfvb/comms/twilio_account | Connect the Twilio account
[**insertSfvbCoupon()**](SfvbApi.md#insertSfvbCoupon) | **POST** /sfvb/coupons | Create a coupon
[**insertSfvbDocsGap()**](SfvbApi.md#insertSfvbDocsGap) | **POST** /sfvb/docs/gaps | Send UltraCart a documentation-gap report
[**insertSfvbItemChild()**](SfvbApi.md#insertSfvbItemChild) | **POST** /sfvb/storefronts/{storefront_oid}/items/children | Create a child item for a parent&#39;s variations
[**insertSfvbLocation()**](SfvbApi.md#insertSfvbLocation) | **POST** /sfvb/location | Add the caller&#39;s address to this StoreFront CLI sign-in
[**insertSfvbLocationApproval()**](SfvbApi.md#insertSfvbLocationApproval) | **POST** /sfvb/location/approval | Ask to use this StoreFront CLI sign-in from the caller&#39;s address
[**insertSfvbPage()**](SfvbApi.md#insertSfvbPage) | **POST** /sfvb/storefronts/{storefront_oid}/pages | Create a page
[**insertSfvbRedirect()**](SfvbApi.md#insertSfvbRedirect) | **POST** /sfvb/storefronts/{storefront_oid}/redirects | Create a 301 redirect rule
[**insertSfvbSecretRequest()**](SfvbApi.md#insertSfvbSecretRequest) | **POST** /sfvb/secrets | Ask a person to enter secret values
[**insertSfvbSequenceStep()**](SfvbApi.md#insertSfvbSequenceStep) | **POST** /sfvb/storefronts/{storefront_oid}/sequences/{sequence_uuid}/steps | Add an email step, with its new email, a wait step, a postcard step, with its new postcard, or a split or condition step
[**insertSfvbUpsellOffer()**](SfvbApi.md#insertSfvbUpsellOffer) | **POST** /sfvb/storefronts/{storefront_oid}/upsell_offers | Create an upsell offer
[**insertSfvbUpsellPath()**](SfvbApi.md#insertSfvbUpsellPath) | **POST** /sfvb/storefronts/{storefront_oid}/upsell_paths | Create an upsell path
[**insertSfvbUtmShortcode()**](SfvbApi.md#insertSfvbUtmShortcode) | **POST** /sfvb/storefronts/{storefront_oid}/utm_shortcodes | Create a UTM shortcode
[**installSfvbLibraryEntry()**](SfvbApi.md#installSfvbLibraryEntry) | **POST** /sfvb/storefronts/{storefront_oid}/library/{library_oid}/install | Install a library entry into a storefront
[**listSfvbBlogPosts()**](SfvbApi.md#listSfvbBlogPosts) | **GET** /sfvb/storefronts/{storefront_oid}/blog_posts | List the storefront&#39;s blog posts
[**listSfvbCampaigns()**](SfvbApi.md#listSfvbCampaigns) | **GET** /sfvb/storefronts/{storefront_oid}/campaigns | List the storefront&#39;s campaigns
[**listSfvbCodeLibraryEmails()**](SfvbApi.md#listSfvbCodeLibraryEmails) | **GET** /sfvb/storefronts/{storefront_oid}/code_library/emails | Email items from the code library that can start a new email step
[**listSfvbCommsLists()**](SfvbApi.md#listSfvbCommsLists) | **GET** /sfvb/storefronts/{storefront_oid}/lists | List the storefront&#39;s email lists
[**listSfvbCommsSegments()**](SfvbApi.md#listSfvbCommsSegments) | **GET** /sfvb/storefronts/{storefront_oid}/segments | List the storefront&#39;s segments
[**listSfvbContainerVersions()**](SfvbApi.md#listSfvbContainerVersions) | **GET** /sfvb/storefronts/{storefront_oid}/container_versions | Version history for a container stored outside the file system
[**listSfvbElements()**](SfvbApi.md#listSfvbElements) | **GET** /sfvb/elements | List every SFVB element type
[**listSfvbExperiments()**](SfvbApi.md#listSfvbExperiments) | **GET** /sfvb/storefronts/{storefront_oid}/experiments | List the storefront&#39;s experiments
[**listSfvbFileVersions()**](SfvbApi.md#listSfvbFileVersions) | **GET** /sfvb/storefronts/{storefront_oid}/files/versions | Version history for a storefront file
[**listSfvbFiles()**](SfvbApi.md#listSfvbFiles) | **GET** /sfvb/storefronts/{storefront_oid}/files | List a storefront directory
[**listSfvbFlows()**](SfvbApi.md#listSfvbFlows) | **GET** /sfvb/storefronts/{storefront_oid}/flows | List the storefront&#39;s flows
[**listSfvbI18nMessages()**](SfvbApi.md#listSfvbI18nMessages) | **GET** /sfvb/storefronts/{storefront_oid}/i18n/messages | List built-in messages
[**listSfvbItemContainers()**](SfvbApi.md#listSfvbItemContainers) | **GET** /sfvb/storefronts/{storefront_oid}/item_containers | List the item containers on the account
[**listSfvbLibraryInstalls()**](SfvbApi.md#listSfvbLibraryInstalls) | **GET** /sfvb/storefronts/{storefront_oid}/library/installs | List the library entries installed on a storefront
[**listSfvbPages()**](SfvbApi.md#listSfvbPages) | **GET** /sfvb/storefronts/{storefront_oid}/pages/list | List the storefront&#39;s pages
[**listSfvbServerLogs()**](SfvbApi.md#listSfvbServerLogs) | **GET** /sfvb/storefronts/{storefront_oid}/logs | List recent storefront render logs
[**listSfvbStorefronts()**](SfvbApi.md#listSfvbStorefronts) | **GET** /sfvb/storefronts | List storefronts
[**listSfvbTemplates()**](SfvbApi.md#listSfvbTemplates) | **GET** /sfvb/storefronts/{storefront_oid}/templates | List the active theme&#39;s templates
[**listSfvbThemes()**](SfvbApi.md#listSfvbThemes) | **GET** /sfvb/storefronts/{storefront_oid}/themes | List themes for a storefront
[**listSfvbUpsellOffers()**](SfvbApi.md#listSfvbUpsellOffers) | **GET** /sfvb/storefronts/{storefront_oid}/upsell_offers | List upsell offers
[**listSfvbUpsellPaths()**](SfvbApi.md#listSfvbUpsellPaths) | **GET** /sfvb/storefronts/{storefront_oid}/upsell_paths | List upsell paths
[**moveSfvbPage()**](SfvbApi.md#moveSfvbPage) | **POST** /sfvb/storefronts/{storefront_oid}/pages/move | Move or rename a page
[**moveSfvbSequenceStep()**](SfvbApi.md#moveSfvbSequenceStep) | **POST** /sfvb/storefronts/{storefront_oid}/sequences/{sequence_uuid}/steps/{step_uuid}/move | Move one step
[**moveSfvbUpsellPath()**](SfvbApi.md#moveSfvbUpsellPath) | **POST** /sfvb/storefronts/{storefront_oid}/upsell_paths/{upsell_path_oid}/move | Move an upsell path
[**proofSfvbSequencePostcard()**](SfvbApi.md#proofSfvbSequencePostcard) | **POST** /sfvb/storefronts/{storefront_oid}/sequences/{sequence_uuid}/steps/{step_uuid}/postcard_proof | Proof a postcard step without mailing it
[**publishSfvbLibraryEntry()**](SfvbApi.md#publishSfvbLibraryEntry) | **POST** /sfvb/storefronts/{storefront_oid}/library/{library_oid}/publish | Publish a library entry&#39;s draft
[**putSfvbBlogPostTranslation()**](SfvbApi.md#putSfvbBlogPostTranslation) | **PUT** /sfvb/storefronts/{storefront_oid}/blog_posts/{blog_post_oid}/translations | Set or remove one hand translation of a blog post&#39;s title, body or excerpt
[**putSfvbContainer()**](SfvbApi.md#putSfvbContainer) | **PUT** /sfvb/storefronts/{storefront_oid}/containers/{owner_type}/{owner_object_id} | Write a container stored outside the file system
[**putSfvbExperimentVariation()**](SfvbApi.md#putSfvbExperimentVariation) | **PUT** /sfvb/storefronts/{storefront_oid}/experiments/{experiment_oid}/variations/{variation_number} | Pause or resume a variation
[**putSfvbFileContent()**](SfvbApi.md#putSfvbFileContent) | **PUT** /sfvb/storefronts/{storefront_oid}/files/content | Write a storefront file
[**putSfvbI18nGlossary()**](SfvbApi.md#putSfvbI18nGlossary) | **PUT** /sfvb/storefronts/{storefront_oid}/i18n/glossary | Replace the storefront&#39;s translation glossary
[**putSfvbI18nMessage()**](SfvbApi.md#putSfvbI18nMessage) | **PUT** /sfvb/storefronts/{storefront_oid}/i18n/messages/{key} | Change one built-in message
[**putSfvbItemAttributes()**](SfvbApi.md#putSfvbItemAttributes) | **PUT** /sfvb/storefronts/{storefront_oid}/items/attributes | Change some of an item&#39;s attributes
[**putSfvbItemContent()**](SfvbApi.md#putSfvbItemContent) | **PUT** /sfvb/storefronts/{storefront_oid}/items/content | Change an item&#39;s title or long description
[**putSfvbItemMultimedia()**](SfvbApi.md#putSfvbItemMultimedia) | **PUT** /sfvb/storefronts/{storefront_oid}/items/multimedia | Attach an image to an item
[**putSfvbItemMultimediaDescription()**](SfvbApi.md#putSfvbItemMultimediaDescription) | **PUT** /sfvb/storefronts/{storefront_oid}/items/multimedia/description | Change an item image&#39;s description
[**putSfvbItemPreorder()**](SfvbApi.md#putSfvbItemPreorder) | **PUT** /sfvb/storefronts/{storefront_oid}/items/preorder | Change an item&#39;s pre-order flag or ETA
[**putSfvbItemPreorderChildren()**](SfvbApi.md#putSfvbItemPreorderChildren) | **PUT** /sfvb/storefronts/{storefront_oid}/items/preorder/children | Change the pre-order flag or ETA of several variations of one parent
[**putSfvbItemPricing()**](SfvbApi.md#putSfvbItemPricing) | **PUT** /sfvb/storefronts/{storefront_oid}/items/pricing | Change what an item charges
[**putSfvbItemRelated()**](SfvbApi.md#putSfvbItemRelated) | **PUT** /sfvb/storefronts/{storefront_oid}/items/related | Replace an item&#39;s related items
[**putSfvbItemSeo()**](SfvbApi.md#putSfvbItemSeo) | **PUT** /sfvb/storefronts/{storefront_oid}/items/seo | Change an item&#39;s search metadata
[**putSfvbItemTranslation()**](SfvbApi.md#putSfvbItemTranslation) | **PUT** /sfvb/storefronts/{storefront_oid}/items/translations | Set or remove one hand translation of an item&#39;s title, extended description or text attribute
[**putSfvbItemVariations()**](SfvbApi.md#putSfvbItemVariations) | **PUT** /sfvb/storefronts/{storefront_oid}/items/variations | Change an item&#39;s variations
[**putSfvbMenu()**](SfvbApi.md#putSfvbMenu) | **PUT** /sfvb/storefronts/{storefront_oid}/menus/{code} | Replace a store menu&#39;s entries
[**putSfvbPageAttributes()**](SfvbApi.md#putSfvbPageAttributes) | **PUT** /sfvb/storefronts/{storefront_oid}/pages/attributes | Change a page&#39;s attributes
[**putSfvbPageMultimedia()**](SfvbApi.md#putSfvbPageMultimedia) | **PUT** /sfvb/storefronts/{storefront_oid}/pages/multimedia | Attach an image to a page
[**putSfvbPageSelectors()**](SfvbApi.md#putSfvbPageSelectors) | **PUT** /sfvb/storefronts/{storefront_oid}/pages/selectors | Replace a page&#39;s selectors
[**putSfvbPageSettings()**](SfvbApi.md#putSfvbPageSettings) | **PUT** /sfvb/storefronts/{storefront_oid}/pages/settings | Change a page&#39;s settings
[**putSfvbPageTranslation()**](SfvbApi.md#putSfvbPageTranslation) | **PUT** /sfvb/storefronts/{storefront_oid}/pages/translations | Set or remove one hand translation of a page&#39;s title, description or text attribute
[**putSfvbPreviewSession()**](SfvbApi.md#putSfvbPreviewSession) | **PUT** /sfvb/storefronts/{storefront_oid}/preview_sessions/{preview_session_id} | Push containers into a preview session
[**putSfvbPreviewTrackingHtml()**](SfvbApi.md#putSfvbPreviewTrackingHtml) | **PUT** /sfvb/storefronts/{storefront_oid}/preview_sessions/{preview_session_id}/tracking_html | Stage custom tracking HTML in a preview session
[**putSfvbRecordingSettings()**](SfvbApi.md#putSfvbRecordingSettings) | **PUT** /sfvb/storefronts/{storefront_oid}/recording_settings | Turn the storefront&#39;s screen recording on or off
[**putSfvbSiteAttributes()**](SfvbApi.md#putSfvbSiteAttributes) | **PUT** /sfvb/storefronts/{storefront_oid}/attributes | Change a storefront&#39;s site attributes
[**putSfvbThemeAttributes()**](SfvbApi.md#putSfvbThemeAttributes) | **PUT** /sfvb/storefronts/{storefront_oid}/themes/{theme_oid}/attributes | Change a theme&#39;s colors, fonts and settings
[**refreshSfvbCommsSendingDomainStatus()**](SfvbApi.md#refreshSfvbCommsSendingDomainStatus) | **POST** /sfvb/comms/sending_domains/{domain}/status | Check a sending domain&#39;s verification
[**refreshSfvbPage()**](SfvbApi.md#refreshSfvbPage) | **POST** /sfvb/storefronts/{storefront_oid}/pages/refresh | Drop one page&#39;s cached copy
[**removeSfvbPageBlogPosts()**](SfvbApi.md#removeSfvbPageBlogPosts) | **POST** /sfvb/storefronts/{storefront_oid}/pages/blog_posts/remove | Take blog posts off a page
[**removeSfvbPageItems()**](SfvbApi.md#removeSfvbPageItems) | **POST** /sfvb/storefronts/{storefront_oid}/pages/items/remove | Take items off a page
[**renderSfvbEmail()**](SfvbApi.md#renderSfvbEmail) | **POST** /sfvb/storefronts/{storefront_oid}/emails/{email_uuid}/render | Render a flow or campaign email without sending it
[**renderSfvbTrackingHtml()**](SfvbApi.md#renderSfvbTrackingHtml) | **POST** /sfvb/storefronts/{storefront_oid}/tracking/html/{slot}/render | Render the Conversion HTML against a test order
[**renderSfvbTransactionalEmail()**](SfvbApi.md#renderSfvbTransactionalEmail) | **POST** /sfvb/storefronts/{storefront_oid}/transactional_emails/{file_name}/render | Render a transactional email without sending it
[**renderSfvbWidgets()**](SfvbApi.md#renderSfvbWidgets) | **POST** /sfvb/storefronts/{storefront_oid}/themes/{theme_oid}/render | Render a CJSON node to HTML
[**reserveSfvbWidgetIds()**](SfvbApi.md#reserveSfvbWidgetIds) | **POST** /sfvb/storefronts/{storefront_oid}/widget_ids | Reserve a block of widget ids
[**resetSfvbI18nMessage()**](SfvbApi.md#resetSfvbI18nMessage) | **DELETE** /sfvb/storefronts/{storefront_oid}/i18n/messages/{key} | Reset one built-in message
[**resolveSfvbRedirect()**](SfvbApi.md#resolveSfvbRedirect) | **GET** /sfvb/storefronts/{storefront_oid}/redirects/resolve | What a shopper gets for a path
[**resolveSfvbRedirectBatch()**](SfvbApi.md#resolveSfvbRedirectBatch) | **POST** /sfvb/storefronts/{storefront_oid}/redirects/resolve_batch | What a shopper gets for each of many paths
[**resolveSfvbTemplate()**](SfvbApi.md#resolveSfvbTemplate) | **GET** /sfvb/storefronts/{storefront_oid}/templates/resolve | Resolve a template name to the file a page renders
[**revertSfvbContainer()**](SfvbApi.md#revertSfvbContainer) | **POST** /sfvb/storefronts/{storefront_oid}/containers/{owner_type}/{owner_object_id}/revert | Revert a container stored outside the file system
[**revertSfvbFile()**](SfvbApi.md#revertSfvbFile) | **POST** /sfvb/storefronts/{storefront_oid}/files/revert | Revert a storefront file to an earlier version
[**reviewSfvbEmail()**](SfvbApi.md#reviewSfvbEmail) | **POST** /sfvb/storefronts/{storefront_oid}/emails/{email_uuid}/review | Request a content review of a flow or campaign email
[**revokeSfvbSecretRequest()**](SfvbApi.md#revokeSfvbSecretRequest) | **POST** /sfvb/secrets/{request_id}/revoke | Revoke a fulfilled request&#39;s unused handles
[**searchSfvbFiles()**](SfvbApi.md#searchSfvbFiles) | **POST** /sfvb/storefronts/{storefront_oid}/files/search | Search storefront files
[**searchSfvbLibrary()**](SfvbApi.md#searchSfvbLibrary) | **GET** /sfvb/storefronts/{storefront_oid}/library | Search the element library
[**setSfvbLibraryScreenshot()**](SfvbApi.md#setSfvbLibraryScreenshot) | **PUT** /sfvb/storefronts/{storefront_oid}/library/{library_oid}/screenshot | Set a library entry&#39;s screenshot
[**shareSfvbLibraryEntry()**](SfvbApi.md#shareSfvbLibraryEntry) | **POST** /sfvb/storefronts/{storefront_oid}/library/{library_oid}/shares | Share a published library entry with a linked account
[**startSfvbExperiment()**](SfvbApi.md#startSfvbExperiment) | **POST** /sfvb/storefronts/{storefront_oid}/experiments | Start an experiment
[**testSfvbCommsEmail()**](SfvbApi.md#testSfvbCommsEmail) | **POST** /sfvb/storefronts/{storefront_oid}/comms/sequences/{commseq_uuid}/steps/{step_uuid}/test_email | Send one test of an email step&#39;s email to a user on this account
[**testSfvbCommsPostcard()**](SfvbApi.md#testSfvbCommsPostcard) | **POST** /sfvb/storefronts/{storefront_oid}/comms/sequences/{commseq_uuid}/steps/{step_uuid}/test_postcard | Print and mail one real test postcard
[**testSfvbCommsSms()**](SfvbApi.md#testSfvbCommsSms) | **POST** /sfvb/storefronts/{storefront_oid}/comms/sequences/{commseq_uuid}/steps/{step_uuid}/test_sms | Send one test of an SMS step to a user on this account
[**unarchiveSfvbUpsellPath()**](SfvbApi.md#unarchiveSfvbUpsellPath) | **POST** /sfvb/storefronts/{storefront_oid}/upsell_paths/{upsell_path_oid}/unarchive | Unarchive an upsell path
[**unfavoriteSfvbLibraryEntry()**](SfvbApi.md#unfavoriteSfvbLibraryEntry) | **DELETE** /sfvb/storefronts/{storefront_oid}/library/{library_oid}/favorite | Remove a library entry from favorites
[**unignoreSfvbNotFoundEntry()**](SfvbApi.md#unignoreSfvbNotFoundEntry) | **DELETE** /sfvb/storefronts/{storefront_oid}/not_found/{not_found_id}/ignore | Stop ignoring a 404 path
[**unpublishSfvbLibraryEntry()**](SfvbApi.md#unpublishSfvbLibraryEntry) | **POST** /sfvb/storefronts/{storefront_oid}/library/{library_oid}/unpublish | Narrow who can see a library entry
[**unshareSfvbLibraryEntry()**](SfvbApi.md#unshareSfvbLibraryEntry) | **DELETE** /sfvb/storefronts/{storefront_oid}/library/{library_oid}/shares/{merchant_id} | Stop sharing a library entry with an account
[**updateSfvbAffiliateNetwork()**](SfvbApi.md#updateSfvbAffiliateNetwork) | **PUT** /sfvb/storefronts/{storefront_oid}/tracking/affiliate_networks/{affiliate_network_oid} | Change an affiliate network
[**updateSfvbBlogPost()**](SfvbApi.md#updateSfvbBlogPost) | **PUT** /sfvb/storefronts/{storefront_oid}/blog_posts/{blog_post_oid} | Change a blog post
[**updateSfvbBlogPostTranslationBatch()**](SfvbApi.md#updateSfvbBlogPostTranslationBatch) | **POST** /sfvb/storefronts/{storefront_oid}/blog_posts/translations/batch | Store hand translations across many blog posts in one call
[**updateSfvbCampaign()**](SfvbApi.md#updateSfvbCampaign) | **PUT** /sfvb/storefronts/{storefront_oid}/campaigns/{campaign_uuid} | Change a campaign
[**updateSfvbCommsCampaignFolder()**](SfvbApi.md#updateSfvbCommsCampaignFolder) | **PUT** /sfvb/storefronts/{storefront_oid}/campaign_folders/{folder_uuid} | Rename a campaign folder
[**updateSfvbCommsFlowFolder()**](SfvbApi.md#updateSfvbCommsFlowFolder) | **PUT** /sfvb/storefronts/{storefront_oid}/flow_folders/{folder_uuid} | Rename a flow folder
[**updateSfvbCommsFolder()**](SfvbApi.md#updateSfvbCommsFolder) | **PUT** /sfvb/storefronts/{storefront_oid}/list_segment_folders/{folder_uuid} | Rename a list and segment folder
[**updateSfvbCommsList()**](SfvbApi.md#updateSfvbCommsList) | **PUT** /sfvb/storefronts/{storefront_oid}/lists/{list_uuid} | Change an email list&#39;s name, folder or public settings
[**updateSfvbCommsSegment()**](SfvbApi.md#updateSfvbCommsSegment) | **PUT** /sfvb/storefronts/{storefront_oid}/segments/{segment_uuid} | Change a segment&#39;s name, rule or folder
[**updateSfvbCommsSendingDomain()**](SfvbApi.md#updateSfvbCommsSendingDomain) | **PUT** /sfvb/comms/sending_domains/{domain} | Update a sending domain
[**updateSfvbCommsSettings()**](SfvbApi.md#updateSfvbCommsSettings) | **PUT** /sfvb/storefronts/{storefront_oid}/comms/settings | Change a storefront&#39;s communications settings
[**updateSfvbCommsTwilioAccount()**](SfvbApi.md#updateSfvbCommsTwilioAccount) | **PUT** /sfvb/comms/twilio_account | Update the Twilio account
[**updateSfvbCoupon()**](SfvbApi.md#updateSfvbCoupon) | **PUT** /sfvb/coupons/{coupon_oid} | Change a coupon
[**updateSfvbCouponItemBatch()**](SfvbApi.md#updateSfvbCouponItemBatch) | **POST** /sfvb/coupons/item_batch | Change items across coupons in one call
[**updateSfvbEmail()**](SfvbApi.md#updateSfvbEmail) | **PUT** /sfvb/storefronts/{storefront_oid}/emails/{email_uuid} | Change a flow or campaign email&#39;s subject or preview text
[**updateSfvbFlow()**](SfvbApi.md#updateSfvbFlow) | **PUT** /sfvb/storefronts/{storefront_oid}/flows/{flow_uuid} | Change a flow
[**updateSfvbFlowStatus()**](SfvbApi.md#updateSfvbFlowStatus) | **PUT** /sfvb/storefronts/{storefront_oid}/flows/{flow_uuid}/status | Turn a flow on or off
[**updateSfvbItemAttributeBatch()**](SfvbApi.md#updateSfvbItemAttributeBatch) | **POST** /sfvb/storefronts/{storefront_oid}/items/attributes/batch | Change attributes across many items in one call
[**updateSfvbItemDefaultPage()**](SfvbApi.md#updateSfvbItemDefaultPage) | **POST** /sfvb/storefronts/{storefront_oid}/items/default_page | Move items&#39; default (canonical) pages
[**updateSfvbItemTranslationBatch()**](SfvbApi.md#updateSfvbItemTranslationBatch) | **POST** /sfvb/storefronts/{storefront_oid}/items/translations/batch | Store hand translations across many items in one call
[**updateSfvbLibraryEntry()**](SfvbApi.md#updateSfvbLibraryEntry) | **PUT** /sfvb/storefronts/{storefront_oid}/library/{library_oid} | Update a library entry&#39;s draft
[**updateSfvbPageTranslationBatch()**](SfvbApi.md#updateSfvbPageTranslationBatch) | **POST** /sfvb/storefronts/{storefront_oid}/pages/translations/batch | Store hand translations across many pages in one call
[**updateSfvbRedirect()**](SfvbApi.md#updateSfvbRedirect) | **PUT** /sfvb/storefronts/{storefront_oid}/redirects/{redirect_id} | Change a redirect rule
[**updateSfvbSearchFacets()**](SfvbApi.md#updateSfvbSearchFacets) | **PUT** /sfvb/storefronts/{storefront_oid}/search/facets | Change the storefront&#39;s faceted search configuration
[**updateSfvbSequenceStep()**](SfvbApi.md#updateSfvbSequenceStep) | **PUT** /sfvb/storefronts/{storefront_oid}/sequences/{sequence_uuid}/steps/{step_uuid} | Change one step&#39;s settings or audience filter
[**updateSfvbSiteSeo()**](SfvbApi.md#updateSfvbSiteSeo) | **PUT** /sfvb/storefronts/{storefront_oid}/seo | Change a storefront&#39;s search engine settings
[**updateSfvbSmartAttribution()**](SfvbApi.md#updateSfvbSmartAttribution) | **PUT** /sfvb/storefronts/{storefront_oid}/smart_attribution | Change a storefront&#39;s Smart Attribution configuration
[**updateSfvbTrackingAdvanced()**](SfvbApi.md#updateSfvbTrackingAdvanced) | **PUT** /sfvb/storefronts/{storefront_oid}/tracking/advanced | Change a storefront&#39;s advanced conversion settings
[**updateSfvbTrackingHtml()**](SfvbApi.md#updateSfvbTrackingHtml) | **PUT** /sfvb/storefronts/{storefront_oid}/tracking/html/{slot} | Write one custom tracking HTML slot
[**updateSfvbTrackingPrivacy()**](SfvbApi.md#updateSfvbTrackingPrivacy) | **PUT** /sfvb/storefronts/{storefront_oid}/tracking/privacy | Change a storefront&#39;s privacy rules
[**updateSfvbTrackingProvider()**](SfvbApi.md#updateSfvbTrackingProvider) | **PUT** /sfvb/storefronts/{storefront_oid}/tracking/providers/{provider} | Change one tracking provider
[**updateSfvbTransactionalEmail()**](SfvbApi.md#updateSfvbTransactionalEmail) | **PUT** /sfvb/storefronts/{storefront_oid}/transactional_emails/{file_name} | Change a transactional email&#39;s subject, delivery options, sender or text message
[**updateSfvbUpsellOffer()**](SfvbApi.md#updateSfvbUpsellOffer) | **PUT** /sfvb/storefronts/{storefront_oid}/upsell_offers/{upsell_offer_oid} | Update an upsell offer
[**updateSfvbUpsellPath()**](SfvbApi.md#updateSfvbUpsellPath) | **PUT** /sfvb/storefronts/{storefront_oid}/upsell_paths/{upsell_path_oid} | Update an upsell path
[**updateSfvbUtmShortcode()**](SfvbApi.md#updateSfvbUtmShortcode) | **PUT** /sfvb/storefronts/{storefront_oid}/utm_shortcodes/{shortcode_oid} | Change a UTM shortcode
[**uploadSfvbFile()**](SfvbApi.md#uploadSfvbFile) | **POST** /sfvb/storefronts/{storefront_oid}/files/upload | Store a binary asset that was already uploaded
[**validateSfvbCjson()**](SfvbApi.md#validateSfvbCjson) | **POST** /sfvb/cjson/validate | Validate CJSON
[**validateSfvbCommsRuler()**](SfvbApi.md#validateSfvbCommsRuler) | **POST** /sfvb/storefronts/{storefront_oid}/comms/ruler/validate | Check an Event Ruler pattern for an Is in BigQuery segment rule
[**validateSfvbVelocity()**](SfvbApi.md#validateSfvbVelocity) | **POST** /sfvb/storefronts/{storefront_oid}/themes/{theme_oid}/velocity/validate | Validate a Velocity template against a theme


## `addSfvbPageBlogPosts()`

```php
addSfvbPageBlogPosts($storefront_oid, $path, $page_blog_posts_request): \ultracart\v2\models\SfvbPageBlogPostsResponse
```

Assign blog posts to a page

Adds posts by blog_post_oid, at most 500 at a time.  Every oid must be a post on this storefront, and one that is not changes nothing.  Refused on a page whose selectors choose its blog posts.  Always needs sfvb_publish.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **path** | **string**| Page path, for example /blog/ |
 **page_blog_posts_request** | [**\ultracart\v2\models\SfvbPageBlogPostsRequest**](../Model/SfvbPageBlogPostsRequest.md)| Blog posts to assign |

### Return type

[**\ultracart\v2\models\SfvbPageBlogPostsResponse**](../Model/SfvbPageBlogPostsResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: `application/json; charset=UTF-8`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `addSfvbPageItems()`

```php
addSfvbPageItems($storefront_oid, $path, $page_items_add_request): \ultracart\v2\models\SfvbPageItemsResponse
```

Assign items to a page

Adds items by item id, at most 500 at a time, or changes the sort order or url part of items already on the page.  Every id is checked first and one unknown id changes nothing.  Refused on a page whose selectors choose its items.  sort_order is refused unless the page sorts its items by a custom order.  Always needs sfvb_publish.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **path** | **string**| Page path, for example /lp/spring-sale/ |
 **page_items_add_request** | [**\ultracart\v2\models\SfvbPageItemsAddRequest**](../Model/SfvbPageItemsAddRequest.md)| Items to assign |

### Return type

[**\ultracart\v2\models\SfvbPageItemsResponse**](../Model/SfvbPageItemsResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: `application/json; charset=UTF-8`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `archiveSfvbCampaign()`

```php
archiveSfvbCampaign($storefront_oid, $campaign_uuid, $if_match, $archive_request): \ultracart\v2\models\SfvbCampaign
```

Archive or unarchive a campaign

Archiving alone never stops a send, so archiving a scheduled campaign also sets it back to draft, and notes says so.  A campaign whose send is under way is refused with sfvb.campaign_sending.  Send the hash_sha256 you read as If-Match.  A scheduled, sending or sent campaign needs sfvb_publish.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **campaign_uuid** | **string**|  |
 **if_match** | **string**| hash_sha256 from the last read.  Required; 428 when absent, 412 when stale. |
 **archive_request** | [**\ultracart\v2\models\SfvbArchiveRequest**](../Model/SfvbArchiveRequest.md)| Whether to archive |

### Return type

[**\ultracart\v2\models\SfvbCampaign**](../Model/SfvbCampaign.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `archiveSfvbCommsList()`

```php
archiveSfvbCommsList($storefront_oid, $list_uuid, $if_match): \ultracart\v2\models\SfvbCommsListResponse
```

Archive an email list

Hides the list from the lists list and the admin, and keeps its members.  Refused with sfvb.in_use_live, naming each one, while a live campaign or flow uses it; notes names any that use it but aren't live, which can no longer use it.  Send the list's hash_sha256 as If-Match.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **list_uuid** | **string**|  |
 **if_match** | **string**| The list&#39;s hash_sha256 from the last read.  Required; 428 when absent, 412 when stale. |

### Return type

[**\ultracart\v2\models\SfvbCommsListResponse**](../Model/SfvbCommsListResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `archiveSfvbCommsSegment()`

```php
archiveSfvbCommsSegment($storefront_oid, $segment_uuid, $if_match): \ultracart\v2\models\SfvbCommsSegmentResponse
```

Archive a segment

Hides the segment from the segments list and the admin.  Refused with sfvb.in_use_live, naming each one, while a live campaign or flow uses it; notes names any that use it but aren't live, which can no longer use it.  Send the segment's hash_sha256 as If-Match.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **segment_uuid** | **string**|  |
 **if_match** | **string**| The segment&#39;s hash_sha256 from the last read.  Required; 428 when absent, 412 when stale. |

### Return type

[**\ultracart\v2\models\SfvbCommsSegmentResponse**](../Model/SfvbCommsSegmentResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `archiveSfvbFlow()`

```php
archiveSfvbFlow($storefront_oid, $flow_uuid, $if_match, $archive_request): \ultracart\v2\models\SfvbFlow
```

Archive or unarchive a flow

A flow that is still enrolling customers is refused, because archiving would only hide it.  Set its status to inactive first.  Send the hash_sha256 you read as If-Match.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **flow_uuid** | **string**|  |
 **if_match** | **string**| hash_sha256 from the last read.  Required; 428 when absent, 412 when stale. |
 **archive_request** | [**\ultracart\v2\models\SfvbArchiveRequest**](../Model/SfvbArchiveRequest.md)| Whether to archive |

### Return type

[**\ultracart\v2\models\SfvbFlow**](../Model/SfvbFlow.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `archiveSfvbUpsellPath()`

```php
archiveSfvbUpsellPath($storefront_oid, $upsell_path_oid): \ultracart\v2\models\SfvbUpsellPath
```

Archive an upsell path

Files the path out of the default list.  An archived path does not run.  Archiving one that is switched on is a live change and needs sfvb_publish.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **upsell_path_oid** | **int**|  |

### Return type

[**\ultracart\v2\models\SfvbUpsellPath**](../Model/SfvbUpsellPath.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `attachSfvbBlogPostImage()`

```php
attachSfvbBlogPostImage($storefront_oid, $blog_post_oid, $blog_post_image_request): \ultracart\v2\models\SfvbBlogPostDetail
```

Attach an image to a blog post

Three calls, like the admin blog editor's upload.  Request an upload URL with files/upload_url, send the bytes to it, then attach with the key and a filename.  No storefront file is created, and the key is redeemed, so it cannot be used twice.  default_image replaces the post's default image and code replaces the image with that code; with neither, the image is added for use in the body at the url the response reports.  JPEG, PNG, GIF or WebP, checked by content.  A post that is not a draft needs sfvb_publish.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **blog_post_oid** | **int**|  |
 **blog_post_image_request** | [**\ultracart\v2\models\SfvbBlogPostImageRequest**](../Model/SfvbBlogPostImageRequest.md)| Image to attach |

### Return type

[**\ultracart\v2\models\SfvbBlogPostDetail**](../Model/SfvbBlogPostDetail.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: `application/json; charset=UTF-8`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `backfillSfvbCommsFlow()`

```php
backfillSfvbCommsFlow($storefront_oid, $flow_uuid, $flow_backfill_request, $approval_id): \ultracart\v2\models\SfvbFlowBackfillResponse
```

Back populate a live flow, or count who it would enroll

Enrolls customers who would have met the flow's trigger before it existed: a segment trigger's members, or the orders of the last order_days_old days (1 to 90, default 5, every storefront on the account) for an order trigger, up to the plan's customer limit.  The flow must be on.  dry_run counts them and enrolls nobody.  A real backfill needs the sign-in of a person, and an approved flow.backfill request for exactly this flow and window; it runs in the background and mails each customer through the flow.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **flow_uuid** | **string**|  |
 **flow_backfill_request** | [**\ultracart\v2\models\SfvbFlowBackfillRequest**](../Model/SfvbFlowBackfillRequest.md)| The window and dry_run |
 **approval_id** | **string**| The approval_id of an approved flow.backfill request for exactly this flow and window.  See POST /sfvb/approvals. | [optional]

### Return type

[**\ultracart\v2\models\SfvbFlowBackfillResponse**](../Model/SfvbFlowBackfillResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `checkSfvbRedirect()`

```php
checkSfvbRedirect($storefront_oid, $redirect_request): \ultracart\v2\models\SfvbRedirectCheckResponse
```

Check a redirect rule without creating it

Runs every check a create runs (loops, chains, duplicates, missing or external targets, system paths, live pages, the rule limit) and returns the findings.  Writes nothing.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **redirect_request** | [**\ultracart\v2\models\SfvbRedirectRequest**](../Model/SfvbRedirectRequest.md)| The request |

### Return type

[**\ultracart\v2\models\SfvbRedirectCheckResponse**](../Model/SfvbRedirectCheckResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: `application/json; charset=UTF-8`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `clearSfvbLibraryScreenshot()`

```php
clearSfvbLibraryScreenshot($storefront_oid, $library_oid, $if_match): \ultracart\v2\models\SfvbLibraryEntry
```

Remove a library entry's screenshot

Owner only, with the draft's hash_sha256 as If-Match.  Clears the screenshot and thumbnail.  Published revisions and copies that used the image keep it.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **library_oid** | **int**|  |
 **if_match** | **string**| hash_sha256 from the last read.  Required; 428 when absent, 412 when stale. |

### Return type

[**\ultracart\v2\models\SfvbLibraryEntry**](../Model/SfvbLibraryEntry.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `cloneSfvbCampaign()`

```php
cloneSfvbCampaign($storefront_oid, $campaign_uuid): \ultracart\v2\models\SfvbCampaign
```

Copy a campaign on the same storefront

A draft copy with copies of its emails and postcards, named Copy of and the original name, never archived and never scheduled.  Steps keep their settings, including a paused rate limiter or an experiment winner, and notes names each one.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **campaign_uuid** | **string**|  |

### Return type

[**\ultracart\v2\models\SfvbCampaign**](../Model/SfvbCampaign.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `cloneSfvbFlow()`

```php
cloneSfvbFlow($storefront_oid, $flow_uuid): \ultracart\v2\models\SfvbFlow
```

Copy a flow on the same storefront

A draft copy with copies of its emails and postcards, named Copy of and the original name, never archived.  It enrolls nobody until it is turned on.  Steps keep their settings, including a paused rate limiter or an experiment winner, and notes names each one.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **flow_uuid** | **string**|  |

### Return type

[**\ultracart\v2\models\SfvbFlow**](../Model/SfvbFlow.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `compileSfvbCjson()`

```php
compileSfvbCjson($compile_request): \ultracart\v2\models\SfvbCompileResponse
```

Compile CJSON to Velocity

Compiles a container document to Velocity without storing anything.  Supply theme_oid to compile with the theme's inherit groups applied; omit it to compile standalone.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **compile_request** | [**\ultracart\v2\models\SfvbCompileRequest**](../Model/SfvbCompileRequest.md)| CJSON to compile |

### Return type

[**\ultracart\v2\models\SfvbCompileResponse**](../Model/SfvbCompileResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `createSfvbCampaign()`

```php
createSfvbCampaign($storefront_oid, $campaign_write_request): \ultracart\v2\models\SfvbCampaign
```

Create a draft campaign

A new draft campaign with an empty communication sequence.  name is required.  The sender defaults to the storefront's marketing sending settings.  Nothing here starts a campaign.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **campaign_write_request** | [**\ultracart\v2\models\SfvbCampaignWriteRequest**](../Model/SfvbCampaignWriteRequest.md)| The campaign to create |

### Return type

[**\ultracart\v2\models\SfvbCampaign**](../Model/SfvbCampaign.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `createSfvbFlow()`

```php
createSfvbFlow($storefront_oid, $flow_write_request): \ultracart\v2\models\SfvbFlow
```

Create a draft flow

A new draft flow with an empty communication sequence.  name and trigger_type are required.  A list or segment trigger needs trigger_parameter, the uuid of a list or segment on this storefront.  The sender defaults to the storefront's marketing sending settings.  A draft flow enrolls nobody until it is turned on.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **flow_write_request** | [**\ultracart\v2\models\SfvbFlowWriteRequest**](../Model/SfvbFlowWriteRequest.md)| The flow to create |

### Return type

[**\ultracart\v2\models\SfvbFlow**](../Model/SfvbFlow.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `createSfvbLibraryEntry()`

```php
createSfvbLibraryEntry($storefront_oid, $library_entry, $dry_run): \ultracart\v2\models\SfvbLibraryEntry
```

Save a fragment to the library

Creates a private draft owned by the calling user.  The fragment is one widget and its children, and it must validate.  Images it references on this storefront are copied into the entry before this returns, so it installs anywhere with its images.  The fragment is scanned; card skimming or obfuscation signals are refused outright.  Nothing other merchants or shoppers see changes, so sfvb_write is enough.  Publish it to share it.  An optional screenshot takes a staged PNG key, exactly as the library screenshot endpoint does; a refused screenshot refuses the whole create.  dry_run runs every check and returns the entry that would be saved with a 200, without saving or copying anything.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **library_entry** | [**\ultracart\v2\models\SfvbLibraryEntryRequest**](../Model/SfvbLibraryEntryRequest.md)| The entry |
 **dry_run** | **bool**|  | [optional]

### Return type

[**\ultracart\v2\models\SfvbLibraryEntry**](../Model/SfvbLibraryEntry.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: `application/json; charset=UTF-8`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `createSfvbPreviewAccess()`

```php
createSfvbPreviewAccess($storefront_oid, $preview_access): \ultracart\v2\models\SfvbPreviewAccessResponse
```

One time link that opens a preview in a browser with no UltraCart login

The preview URL only works in a browser already signed in to UltraCart on the storefront's own host, and an agent's built in browser never is.  This returns a single use access_url on the storefront host instead.  Opening it gets past the storefront lock, shows the requested theme and applies the requested preview session for the rest of that browser session, then redirects to path.  It expires two minutes after issue or on first use.  With a preview session, pages opened afterwards carry an X-UltraCart-Preview header of applied or not-applied.  Without one, the pages are the live content and carry no X-UltraCart-Preview header.  Requires a token that resolves to a user, so use the device authorization flow.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **preview_access** | [**\ultracart\v2\models\SfvbPreviewAccessRequest**](../Model/SfvbPreviewAccessRequest.md)| What the browser should see | [optional]

### Return type

[**\ultracart\v2\models\SfvbPreviewAccessResponse**](../Model/SfvbPreviewAccessResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `createSfvbPreviewSession()`

```php
createSfvbPreviewSession($storefront_oid): \ultracart\v2\models\SfvbPreviewSessionResponse
```

Create a preview session

Returns a server generated session id to push containers into, and opens the session so that id exists rather than merely being random.  The id is not caller supplied, because concurrent agents choosing their own would be free to collide, and the browser editor's habit of minting one with Math.random is not a property worth carrying into an API.  Expires after eight hours and can be deleted sooner.  Requires a token that resolves to a user, so use the device authorization flow.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |

### Return type

[**\ultracart\v2\models\SfvbPreviewSessionResponse**](../Model/SfvbPreviewSessionResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `deleteSfvbAffiliateNetwork()`

```php
deleteSfvbAffiliateNetwork($storefront_oid, $affiliate_network_oid, $if_match, $approval_id)
```

Delete an affiliate network

Visits from the network stop being recognized and its pixel stops firing.  Refused with 409 while Smart Attribution names the network as a platform.  Send the network's hash_sha256 as If-Match.  Needs sfvb_publish and an approved affiliate_network.delete request (Approval-Id).


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **affiliate_network_oid** | **int**|  |
 **if_match** | **string**| The network&#39;s hash_sha256 from the last read.  428 when absent, 412 when stale. |
 **approval_id** | **string**| The approval_id of an approved affiliate_network.delete request for this network.  See POST /sfvb/approvals. |

### Return type

void (empty response body)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `deleteSfvbApproval()`

```php
deleteSfvbApproval($approval_id)
```

Cancel a pending approval request

Withdraws a request nobody has decided yet, which frees one of the five pending slots a sign-in has.  A request that was already decided, used or expired cannot be cancelled.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **approval_id** | **string**|  |

### Return type

void (empty response body)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `deleteSfvbBlogPost()`

```php
deleteSfvbBlogPost($storefront_oid, $blog_post_oid, $approval_id)
```

Delete a blog post

Takes the post off every page and deletes it.  There is no undo.  A post that is not a draft needs sfvb_publish.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **blog_post_oid** | **int**|  |
 **approval_id** | **string**| The approval_id of an approved blog_post.delete request for this post.  See POST /sfvb/approvals. | [optional]

### Return type

void (empty response body)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `deleteSfvbCommsCampaignFolder()`

```php
deleteSfvbCommsCampaignFolder($storefront_oid, $folder_uuid, $if_match): \ultracart\v2\models\SfvbCommsSequenceFolderResponse
```

Delete a campaign folder

Its campaigns are kept and filed under no folder, as the admin does; items names each one.  Send the folder's hash_sha256 as If-Match.  A folder the admin made itself (system_generated) can't be deleted here.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **folder_uuid** | **string**|  |
 **if_match** | **string**| The folder&#39;s hash_sha256 from the last read.  Required; 428 when absent, 412 when stale. |

### Return type

[**\ultracart\v2\models\SfvbCommsSequenceFolderResponse**](../Model/SfvbCommsSequenceFolderResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `deleteSfvbCommsFlowFolder()`

```php
deleteSfvbCommsFlowFolder($storefront_oid, $folder_uuid, $if_match): \ultracart\v2\models\SfvbCommsSequenceFolderResponse
```

Delete a flow folder

Its flows are kept and filed under no folder, as the admin does; items names each one.  Send the folder's hash_sha256 as If-Match.  A folder the admin made itself (system_generated) can't be deleted here.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **folder_uuid** | **string**|  |
 **if_match** | **string**| The folder&#39;s hash_sha256 from the last read.  Required; 428 when absent, 412 when stale. |

### Return type

[**\ultracart\v2\models\SfvbCommsSequenceFolderResponse**](../Model/SfvbCommsSequenceFolderResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `deleteSfvbCommsFolder()`

```php
deleteSfvbCommsFolder($storefront_oid, $folder_uuid, $if_match): \ultracart\v2\models\SfvbCommsFolderResponse
```

Delete a list and segment folder

Its lists and segments are kept and filed under no folder, as the admin does; items names each one.  Send the folder's hash_sha256 as If-Match.  A folder the admin made itself (system_generated) can't be deleted here.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **folder_uuid** | **string**|  |
 **if_match** | **string**| The folder&#39;s hash_sha256 from the last read.  Required; 428 when absent, 412 when stale. |

### Return type

[**\ultracart\v2\models\SfvbCommsFolderResponse**](../Model/SfvbCommsFolderResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `deleteSfvbCommsSendingDomain()`

```php
deleteSfvbCommsSendingDomain($domain, $approval_id)
```

Remove a sending domain

Removes the domain from UltraCart and from Amazon SES.  Needs an approved sending_domain.delete request for it (POST approvals, params.domain).


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain** | **string**|  |
 **approval_id** | **string**| The approval_id of an approved sending_domain.delete request for this domain.  See POST /sfvb/approvals. | [optional]

### Return type

void (empty response body)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `deleteSfvbCommsTwilioAccount()`

```php
deleteSfvbCommsTwilioAccount($approval_id)
```

Remove the Twilio account

Removes the account's Twilio account and its credentials from UltraCart.  The account stays at Twilio.  Needs an approved twilio_account.delete request for it (POST approvals, params.esp_twilio_uuid).


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **approval_id** | **string**| The approval_id of an approved twilio_account.delete request for this account.  See POST /sfvb/approvals. | [optional]

### Return type

void (empty response body)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `deleteSfvbCoupon()`

```php
deleteSfvbCoupon($coupon_oid, $hash_sha256, $approval_id)
```

Delete a coupon

Deletes the coupon and any one-time codes it has.  hash_sha256 must be the one the coupon was read with.  Shoppers can no longer use it, and auto orders that carry its code lose its discount from their next rebill.  Needs Edit Users or Manage Marketing on the UltraCart user, and an approved coupon.delete request for this coupon in the Approval-Id header.  The coupon as it was stays in its history.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **coupon_oid** | **int**| The coupon. |
 **hash_sha256** | **string**| The hash_sha256 the coupon was read with. |
 **approval_id** | **string**| The approval_id of an approved coupon.delete request for this coupon.  Required.  See POST /sfvb/approvals. | [optional]

### Return type

void (empty response body)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `deleteSfvbFile()`

```php
deleteSfvbFile($storefront_oid, $if_match, $path, $approval_id)
```

Delete a storefront file

Recoverable from the recycle bin.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **if_match** | **string**| Content hash of the file being deleted.  Required; 428 when absent, 412 when stale. |
 **path** | **string**|  | [optional]
 **approval_id** | **string**| The approval_id of an approved file.delete request for this exact path.  See POST /sfvb/approvals. | [optional]

### Return type

void (empty response body)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `deleteSfvbItemAttribute()`

```php
deleteSfvbItemAttribute($storefront_oid, $name, $merchant_item_id, $merchant_item_oid): \ultracart\v2\models\SfvbItemResponse
```

Delete an attribute from an item

Removes one attribute that no template on the item's pages declares - a test name, a misspelling, one a retired template used.  A declared attribute is refused, because the template would list it again, empty; send an empty value through the attributes update to clear one of those instead.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **name** | **string**| The attribute name, matched without regard to case |
 **merchant_item_id** | **string**|  | [optional]
 **merchant_item_oid** | **int**|  | [optional]

### Return type

[**\ultracart\v2\models\SfvbItemResponse**](../Model/SfvbItemResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `deleteSfvbItemMultimedia()`

```php
deleteSfvbItemMultimedia($storefront_oid, $merchant_item_id, $merchant_item_oid, $code, $default): \ultracart\v2\models\SfvbItemResponse
```

Detach an image from an item

Removes the item's copy of the image in one slot.  The file you uploaded is left where it is, so the same source can be attached again or used elsewhere.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **merchant_item_id** | **string**|  | [optional]
 **merchant_item_oid** | **int**|  | [optional]
 **code** | **string**| The image code to detach | [optional]
 **default** | **bool**| Detach the default image instead of a coded one | [optional]

### Return type

[**\ultracart\v2\models\SfvbItemResponse**](../Model/SfvbItemResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `deleteSfvbLibraryEntry()`

```php
deleteSfvbLibraryEntry($storefront_oid, $library_oid, $if_match): \ultracart\v2\models\SfvbLibraryDeleteResult
```

Delete or retire a library entry

Owner only, with the draft's hash_sha256 as If-Match.  An entry that was never published, installed or shared is deleted.  Anything else is retired - kept so the storefronts that installed it still resolve, but out of search and refusing new installs and publishes.  The result says which happened.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **library_oid** | **int**|  |
 **if_match** | **string**| hash_sha256 from the last read.  Required; 428 when absent, 412 when stale. |

### Return type

[**\ultracart\v2\models\SfvbLibraryDeleteResult**](../Model/SfvbLibraryDeleteResult.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `deleteSfvbNotFoundEntry()`

```php
deleteSfvbNotFoundEntry($storefront_oid, $not_found_id)
```

Remove a 404 path from the log

The admin's Permanent Ignore button.  Despite that label, the next hit on the path records it again as a new entry.  To stop counting a path, ignore it instead.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **not_found_id** | **string**|  |

### Return type

void (empty response body)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `deleteSfvbPageMultimedia()`

```php
deleteSfvbPageMultimedia($storefront_oid, $path, $code, $default): \ultracart\v2\models\SfvbPageResponse
```

Detach an image from a page

Name exactly one of code or default.  Removes the page's copy of the image; the source file in the page folder is left alone.  Always needs sfvb_publish.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **path** | **string**| Page path, for example /catalog/dispensers/ |
 **code** | **string**| Image code to detach | [optional]
 **default** | **bool**| True to detach the default image | [optional]

### Return type

[**\ultracart\v2\models\SfvbPageResponse**](../Model/SfvbPageResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `deleteSfvbPreviewSession()`

```php
deleteSfvbPreviewSession($storefront_oid, $preview_session_id)
```

Delete a preview session

Releases the session before its eight hour expiry.  Without this the only way to free one is to wait, which is a poor answer for a tool that may open a dozen in an afternoon.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **preview_session_id** | **string**|  |

### Return type

void (empty response body)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `deleteSfvbRedirect()`

```php
deleteSfvbRedirect($storefront_oid, $redirect_id, $if_match)
```

Delete a redirect rule

Deletes one rule.  The source path answers again as it would without the rule.  Send the hash_sha256 you read as If-Match.  Always needs sfvb_publish.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **redirect_id** | **int**|  |
 **if_match** | **string**| hash_sha256 from the last read.  428 when absent, 412 when stale. |

### Return type

void (empty response body)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `deleteSfvbRedirects()`

```php
deleteSfvbRedirects($storefront_oid, $redirect_delete_request, $approval_id): \ultracart\v2\models\SfvbRedirectDeleteResponse
```

Delete up to 5,000 redirect rules in one call

Deletes exactly the rows of a dry run, given its plan_hash, in one transaction.  Every row needs its hash_sha256.  A rule changed since its hash was read is skipped and reported as stale, and a missing one as not_found; the other rows still go through.  Needs the approval of the person who signed in the CLI, as an approved redirect.delete_batch request for exactly these rows in the Approval-Id header, and sfvb_publish.  Deleting rules lets add and import work again once the storefront is back under 5,000 rules.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **redirect_delete_request** | [**\ultracart\v2\models\SfvbRedirectDeleteRequest**](../Model/SfvbRedirectDeleteRequest.md)| The request |
 **approval_id** | **string**| The approval_id of an approved redirect.delete_batch request for exactly these rows.  Required.  See POST /sfvb/approvals. | [optional]

### Return type

[**\ultracart\v2\models\SfvbRedirectDeleteResponse**](../Model/SfvbRedirectDeleteResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: `application/json; charset=UTF-8`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `deleteSfvbSecretRequest()`

```php
deleteSfvbSecretRequest($request_id): \ultracart\v2\models\SfvbSecretRequest
```

Cancel a pending secret request

Withdraws a request nobody has filled in yet, with its handles, which frees one of the five pending slots a sign-in has.  A fulfilled request cannot be cancelled; revoke its handles instead.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **request_id** | **string**|  |

### Return type

[**\ultracart\v2\models\SfvbSecretRequest**](../Model/SfvbSecretRequest.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `deleteSfvbSequenceStep()`

```php
deleteSfvbSequenceStep($storefront_oid, $sequence_uuid, $step_uuid, $if_match, $approval_id): \ultracart\v2\models\SfvbSequenceStepDeleteResponse
```

Remove one step

Removes the step from its list and links the step before it to the step after it, in one transaction.  An email, experiment or postcard step's email or postcard is archived with it.  Refused while any customer is waiting on the step, for the begin, end, continue and merge markers, for a condition, split or inboxgeek step with steps on a side, and for a step whose email a resend step re-sends.  Send the step's hash_sha256 as If-Match.  A sequence whose campaign or flow is live needs sfvb_publish and an approved sequence_step.delete approval (Approval-Id); a draft or inactive one needs neither.  An email or postcard another step still uses is left as it is.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **sequence_uuid** | **string**|  |
 **step_uuid** | **string**|  |
 **if_match** | **string**| The step&#39;s hash_sha256 from the last read.  Required; 428 when absent, 412 when stale. |
 **approval_id** | **string**| When the sequence is live, the approval_id of an approved sequence_step.delete request for this step.  See POST /sfvb/approvals. | [optional]

### Return type

[**\ultracart\v2\models\SfvbSequenceStepDeleteResponse**](../Model/SfvbSequenceStepDeleteResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `deleteSfvbSmartAttribution()`

```php
deleteSfvbSmartAttribution($storefront_oid, $if_match, $approval_id)
```

Delete a storefront's Smart Attribution configuration

Every platform goes back to being sent conversions as it was before Smart Attribution, and the settings are gone.  Send the hash_sha256 you read as If-Match.  Needs sfvb_publish and an approved smart_attribution.delete request (Approval-Id).  An unconfigured storefront is 404.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **if_match** | **string**| hash_sha256 from the Smart Attribution read.  428 when absent, 412 when stale. |
 **approval_id** | **string**| The approval_id of an approved smart_attribution.delete request.  Required.  See POST /sfvb/approvals. | [optional]

### Return type

void (empty response body)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `deleteSfvbTrackingProvider()`

```php
deleteSfvbTrackingProvider($storefront_oid, $provider, $if_match, $dry_run, $approval_id): \ultracart\v2\models\SfvbTrackingProvider
```

Clear one tracking provider

Clears every field and secret the API can change, the consent gate and the events, and turns off Google Tag Gateway.  An OAuth connection is left alone, and notes say to disconnect it in the admin.  Send the provider's hash_sha256 as If-Match.  Needs sfvb_publish.  dry_run=true reports the changes, and approval_needed, without clearing.  No approval, except when the clear removes a consent gate while something outside the provider's fields still fires it (Google Ads for an affiliate's own Google conversion id, Commission Junction for an affiliate network of its type): that needs an approved tracking_provider.clear request for the provider (Approval-Id).


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **provider** | **string**|  |
 **if_match** | **string**| The provider&#39;s hash_sha256 from the last read.  428 when absent, 412 when stale. |
 **dry_run** | **bool**|  | [optional]
 **approval_id** | **string**| When the clear removes a consent gate while something else still fires the provider, the approval_id of an approved tracking_provider.clear request for it.  See POST /sfvb/approvals. | [optional]

### Return type

[**\ultracart\v2\models\SfvbTrackingProvider**](../Model/SfvbTrackingProvider.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `deleteSfvbUtmShortcode()`

```php
deleteSfvbUtmShortcode($storefront_oid, $shortcode_oid, $if_match)
```

Delete a UTM shortcode

The shortcode stops attributing at once.  A link that uses it as a path segment still opens its page, without the UTM values.  Send the hash_sha256 you read as If-Match.  Needs sfvb_publish.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **shortcode_oid** | **int**|  |
 **if_match** | **string**| The shortcode&#39;s hash_sha256 from the last read.  428 when absent, 412 when stale. |

### Return type

void (empty response body)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `detachSfvbBlogPostImage()`

```php
detachSfvbBlogPostImage($storefront_oid, $blog_post_oid, $blog_post_image_request): \ultracart\v2\models\SfvbBlogPostDetail
```

Detach an image from a blog post

Name exactly one of default_image, code or blog_post_multimedia_oid.  Removes the image from the post and deletes its stored copy.  Take it out of the body too, or the body keeps a broken image.  A post that is not a draft needs sfvb_publish.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **blog_post_oid** | **int**|  |
 **blog_post_image_request** | [**\ultracart\v2\models\SfvbBlogPostImageRequest**](../Model/SfvbBlogPostImageRequest.md)| Image to detach |

### Return type

[**\ultracart\v2\models\SfvbBlogPostDetail**](../Model/SfvbBlogPostDetail.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: `application/json; charset=UTF-8`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `disableSfvbI18nLanguage()`

```php
disableSfvbI18nLanguage($storefront_oid, $code, $if_match): \ultracart\v2\models\SfvbI18nLanguagesResponse
```

Disable a language

Stops serving a language.  Its hand and machine translations are kept and come back when it is enabled again.  The default language cannot be disabled.  Already disabled answers changed false.  Always needs sfvb_publish.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **code** | **string**|  |
 **if_match** | **string**| hash_sha256 from the last read.  Required; 428 when absent, 412 when stale. |

### Return type

[**\ultracart\v2\models\SfvbI18nLanguagesResponse**](../Model/SfvbI18nLanguagesResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `disableSfvbUpsellOffer()`

```php
disableSfvbUpsellOffer($storefront_oid, $upsell_offer_oid): \ultracart\v2\models\SfvbUpsellOffer
```

Disable an upsell offer

Switches the offer off.  Disabling one that is switched on is a live change and needs sfvb_publish.  An offer that is already off is returned unchanged.  There is no delete.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **upsell_offer_oid** | **int**|  |

### Return type

[**\ultracart\v2\models\SfvbUpsellOffer**](../Model/SfvbUpsellOffer.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `disableSfvbUpsellPath()`

```php
disableSfvbUpsellPath($storefront_oid, $upsell_path_oid): \ultracart\v2\models\SfvbUpsellPath
```

Disable an upsell path

Switches the path off.  Disabling a running path is a live change and needs sfvb_publish.  A path that is already off is returned unchanged.  There is no delete.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **upsell_path_oid** | **int**|  |

### Return type

[**\ultracart\v2\models\SfvbUpsellPath**](../Model/SfvbUpsellPath.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `downloadSfvbFile()`

```php
downloadSfvbFile($storefront_oid, $path)
```

Read a storefront file's raw bytes

Returns the file itself rather than a JSON envelope, for any type including binaries that files/content refuses.  Use this to verify what you uploaded, and note it is the only way to read a file inside a theme that is not active - such a file is served to nobody until the theme is promoted, so it has no public URL to fetch instead.  On success the body is the file; on failure it is the usual JSON error object, so do not assume the content type without checking the status.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **path** | **string**|  | [optional]

### Return type

void (empty response body)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/octet-stream`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `dryRunSfvbBlogPostTranslationBatch()`

```php
dryRunSfvbBlogPostTranslationBatch($storefront_oid, $content_translation_batch_request): \ultracart\v2\models\SfvbContentTranslationBatchResponse
```

Check hand translations across many blog posts without storing them

Checks up to 100 rows on up to 25 blog posts and answers each as change, skipped_hand (a hand translation is already there), not_found or invalid, with what shoppers see now and a current_sha256, plus a plan_hash over the change rows.  Stores nothing.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **content_translation_batch_request** | [**\ultracart\v2\models\SfvbContentTranslationBatchRequest**](../Model/SfvbContentTranslationBatchRequest.md)| The rows |

### Return type

[**\ultracart\v2\models\SfvbContentTranslationBatchResponse**](../Model/SfvbContentTranslationBatchResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: `application/json; charset=UTF-8`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `dryRunSfvbCouponItemBatch()`

```php
dryRunSfvbCouponItemBatch($coupon_item_batch_request): \ultracart\v2\models\SfvbCouponItemBatchResponse
```

Check item changes across coupons without writing them

Reads every coupon whose code starts with merchant_code_prefix, whatever its dates, or only the coupons named in coupons, and answers each with its discount groups before and after the operations, its current_sha256 and a result.  change and unchanged coupons can be applied.  different_structure (not a multiple amounts off items coupon, or no group of an operation's amount), missing_items (an item to replace or remove is not in its group, compared exactly) and invalid (a group left empty) are never changed.  items_check answers whether each item the operations add exists, spelled exactly.  plan_hash covers the change coupons and the operations.  Writes nothing.  Up to 1,000 coupons.  The UltraCart user behind the token needs Edit Users or Manage Marketing.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **coupon_item_batch_request** | [**\ultracart\v2\models\SfvbCouponItemBatchRequest**](../Model/SfvbCouponItemBatchRequest.md)| The prefix and operations |

### Return type

[**\ultracart\v2\models\SfvbCouponItemBatchResponse**](../Model/SfvbCouponItemBatchResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: `application/json; charset=UTF-8`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `dryRunSfvbItemAttributeBatch()`

```php
dryRunSfvbItemAttributeBatch($storefront_oid, $item_attribute_batch_request): \ultracart\v2\models\SfvbItemAttributeBatchResponse
```

Check attribute changes across many items without writing them

Checks up to 2,000 rows on up to 200 items, each with the single attribute update's checks, and answers every row as change, unchanged, stale (expected_value differs from the current value), not_found or invalid, with the current value and its current_sha256, plus a plan_hash over the change rows.  Writes nothing.  SEO attributes are refused; a batch never touches them or any attribute it does not name.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **item_attribute_batch_request** | [**\ultracart\v2\models\SfvbItemAttributeBatchRequest**](../Model/SfvbItemAttributeBatchRequest.md)| The rows |

### Return type

[**\ultracart\v2\models\SfvbItemAttributeBatchResponse**](../Model/SfvbItemAttributeBatchResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: `application/json; charset=UTF-8`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `dryRunSfvbItemDefaultPage()`

```php
dryRunSfvbItemDefaultPage($storefront_oid, $item_default_page_request): \ultracart\v2\models\SfvbItemDefaultPageResponse
```

Check moving items' default (canonical) pages

Checks up to 2,000 rows on up to 200 items, each naming an item and a page it is already on, and saves nothing.  Each row answers ready, already_default, target_not_found, target_not_on_host, target_not_assigned, target_hidden (refused - a hidden page isn't served to shoppers), item_not_found, invalid or stale, with the item's current default and current_sha256.  rows_sha256 covers the ready rows - request item.default_page with exactly those rows, then apply them.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **item_default_page_request** | [**\ultracart\v2\models\SfvbItemDefaultPageRequest**](../Model/SfvbItemDefaultPageRequest.md)| The rows |

### Return type

[**\ultracart\v2\models\SfvbItemDefaultPageResponse**](../Model/SfvbItemDefaultPageResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: `application/json; charset=UTF-8`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `dryRunSfvbItemTranslationBatch()`

```php
dryRunSfvbItemTranslationBatch($storefront_oid, $item_translation_batch_request): \ultracart\v2\models\SfvbItemTranslationBatchResponse
```

Check hand translations across many items without storing them

Checks up to 100 rows on up to 25 items and answers each as change, skipped_hand (a hand translation is already there, in the store shoppers see or in the item editor's), not_found or invalid, with what shoppers see now and a current_sha256, plus a plan_hash over the change rows.  Stores nothing.  A translation belongs to the item, so it shows on every storefront of the account that renders the item; the storefront in the path only decides which languages are enabled.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **item_translation_batch_request** | [**\ultracart\v2\models\SfvbItemTranslationBatchRequest**](../Model/SfvbItemTranslationBatchRequest.md)| The rows |

### Return type

[**\ultracart\v2\models\SfvbItemTranslationBatchResponse**](../Model/SfvbItemTranslationBatchResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: `application/json; charset=UTF-8`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `dryRunSfvbPageTranslationBatch()`

```php
dryRunSfvbPageTranslationBatch($storefront_oid, $content_translation_batch_request): \ultracart\v2\models\SfvbContentTranslationBatchResponse
```

Check hand translations across many pages without storing them

Checks up to 100 rows on up to 25 pages and answers each as change, skipped_hand (a hand translation is already there), not_found or invalid, with what shoppers see now and a current_sha256, plus a plan_hash over the change rows.  Stores nothing.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **content_translation_batch_request** | [**\ultracart\v2\models\SfvbContentTranslationBatchRequest**](../Model/SfvbContentTranslationBatchRequest.md)| The rows |

### Return type

[**\ultracart\v2\models\SfvbContentTranslationBatchResponse**](../Model/SfvbContentTranslationBatchResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: `application/json; charset=UTF-8`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `dryRunSfvbRedirectDelete()`

```php
dryRunSfvbRedirectDelete($storefront_oid, $redirect_delete_request): \ultracart\v2\models\SfvbRedirectDeleteResponse
```

Check a batch delete of redirect rules without writing it

Checks up to 5,000 rules by redirect_id and returns each one as deletable, stale (its hash_sha256 differs from the one sent) or not_found, with its current hash, source, target, status, type and note, and a plan_hash.  Writes nothing.  Rows may leave out hash_sha256; the result carries the current one to send when deleting.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **redirect_delete_request** | [**\ultracart\v2\models\SfvbRedirectDeleteRequest**](../Model/SfvbRedirectDeleteRequest.md)| The request |

### Return type

[**\ultracart\v2\models\SfvbRedirectDeleteResponse**](../Model/SfvbRedirectDeleteResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: `application/json; charset=UTF-8`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `dryRunSfvbRedirectImport()`

```php
dryRunSfvbRedirectImport($storefront_oid, $redirect_import_request): \ultracart\v2\models\SfvbRedirectImportResponse
```

Check a redirect import without writing it

Checks up to 5,000 rows against the existing rules and each other, and returns the findings per row with a plan_hash.  Writes nothing.  Rows are merged with the existing rules; nothing is ever deleted.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **redirect_import_request** | [**\ultracart\v2\models\SfvbRedirectImportRequest**](../Model/SfvbRedirectImportRequest.md)| The request |

### Return type

[**\ultracart\v2\models\SfvbRedirectImportResponse**](../Model/SfvbRedirectImportResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: `application/json; charset=UTF-8`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `duplicateSfvbLibraryEntry()`

```php
duplicateSfvbLibraryEntry($storefront_oid, $library_oid, $name): \ultracart\v2\models\SfvbLibraryEntry
```

Copy a library entry into a new private entry

The copy is owned by the calling user and private.  From an entry you own it copies the draft; from one shared with you it copies the published revision.  It is scanned on its own and inherits nothing but content, its images and its screenshot.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **library_oid** | **int**|  |
 **name** | **string**| Name for the copy.  Defaults to Copy of and the source name. | [optional]

### Return type

[**\ultracart\v2\models\SfvbLibraryEntry**](../Model/SfvbLibraryEntry.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `duplicateSfvbPage()`

```php
duplicateSfvbPage($storefront_oid, $page_duplicate_request): \ultracart\v2\models\SfvbPageResponse
```

Copy a page to a new path

Copies what the store admin's duplicate copies - settings, items, blog posts, permissions, attributes, selectors, images and the page folder with its body.  The copy goes to the path you choose, under any existing page, with the same path rules as creating a page, and a 409 with the code sfvb.page_exists when that path is taken.  The root page and pages with pages under them cannot be copied.  A page whose folder holds a started experiment is refused, because the copy would share the experiment - end it first.  Translated title and description text is not copied.  Always needs because the copy is live as soon as it exists.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **page_duplicate_request** | [**\ultracart\v2\models\SfvbPageDuplicateRequest**](../Model/SfvbPageDuplicateRequest.md)| The page to copy and where |

### Return type

[**\ultracart\v2\models\SfvbPageResponse**](../Model/SfvbPageResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: `application/json; charset=UTF-8`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `duplicateSfvbTheme()`

```php
duplicateSfvbTheme($storefront_oid, $theme_oid, $duplicate_request): \ultracart\v2\models\SfvbThemeJobResponse
```

Duplicate a theme

Copies a theme into a new one and returns a job handle to poll.  Asynchronous, because copying a theme copies every file in it.  Needs sfvb_write rather than sfvb_publish, because the job explicitly does not activate what it creates, so the worst outcome of a mistaken call is a spare theme.  This is how you get somewhere safe to work - duplicate, edit the copy with an ordinary write scope, and let a human promote it.  The copy is named by its settings.json themeName, like every theme, so theme_name is ignored - edit themeName in the copy's settings.json to rename it.  Set upgrade_to_version to also upgrade the copy to a newer theme version, as the admin's Duplicate and Upgrade does - only the copy is upgraded.  Run getSfvbThemeUpgradeCheck first to see the available versions and the merge conflicts the upgrade will leave, then resolve those in the copy before anyone activates it.  Refused with sfvb.theme_limit_reached at the storefront's theme limit, sfvb.theme_upgrade_unavailable for a version that can't be used, and sfvb.theme_merge_conflicts while the source theme has unresolved conflicts.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **theme_oid** | **int**|  |
 **duplicate_request** | [**\ultracart\v2\models\SfvbThemeDuplicateRequest**](../Model/SfvbThemeDuplicateRequest.md)| Theme duplication details |

### Return type

[**\ultracart\v2\models\SfvbThemeJobResponse**](../Model/SfvbThemeJobResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `duplicateSfvbUpsellOffer()`

```php
duplicateSfvbUpsellOffer($storefront_oid, $upsell_offer_oid): \ultracart\v2\models\SfvbUpsellOffer
```

Duplicate an upsell offer

A copy named Copy of, switched off, with its own copy of the container.  Put it on a path with a path update to have it shown.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **upsell_offer_oid** | **int**|  |

### Return type

[**\ultracart\v2\models\SfvbUpsellOffer**](../Model/SfvbUpsellOffer.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `duplicateSfvbUpsellPath()`

```php
duplicateSfvbUpsellPath($storefront_oid, $upsell_path_oid, $duplicate_request): \ultracart\v2\models\SfvbUpsellPath
```

Duplicate an upsell path or one of its variations

Without a variation, copies the whole path right after it, switched off.  With a variation, appends a copy of that variation to the same path, which needs sfvb_publish when the path is running.  Every offer the copy uses is copied too and switched off.  Within this storefront only.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **upsell_path_oid** | **int**|  |
 **duplicate_request** | [**\ultracart\v2\models\SfvbUpsellPathDuplicateRequest**](../Model/SfvbUpsellPathDuplicateRequest.md)| What to duplicate | [optional]

### Return type

[**\ultracart\v2\models\SfvbUpsellPath**](../Model/SfvbUpsellPath.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: `application/json; charset=UTF-8`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `enableSfvbI18nLanguage()`

```php
enableSfvbI18nLanguage($storefront_oid, $code, $if_match, $language_enable_request): \ultracart\v2\models\SfvbI18nLanguagesResponse
```

Enable a language

Turns a language on.  It is served to shoppers and machine translated, which is billed per character, so acknowledge_cost must be true and the caller must be a person (device authorization).  Records the same billing note as the merchant admin.  Already enabled answers changed false.  Always needs sfvb_publish.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **code** | **string**|  |
 **if_match** | **string**| hash_sha256 from the last read.  Required; 428 when absent, 412 when stale. |
 **language_enable_request** | [**\ultracart\v2\models\SfvbI18nLanguageEnableRequest**](../Model/SfvbI18nLanguageEnableRequest.md)| The cost acknowledgement |

### Return type

[**\ultracart\v2\models\SfvbI18nLanguagesResponse**](../Model/SfvbI18nLanguagesResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: `application/json; charset=UTF-8`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `enableSfvbSmartAttribution()`

```php
enableSfvbSmartAttribution($storefront_oid): \ultracart\v2\models\SfvbSmartAttribution
```

Turn Smart Attribution on in report_only mode

What the admin's Enable button saves: report_only, position_based, a 40/20/40 split, a 7 day lookback and every detected platform.  report_only records decisions and changes nothing any platform is sent.  A storefront that already has a configuration is 409 sfvb.smart_attribution_configured.  Needs sfvb_publish.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |

### Return type

[**\ultracart\v2\models\SfvbSmartAttribution**](../Model/SfvbSmartAttribution.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `enableSfvbUpsellOffer()`

```php
enableSfvbUpsellOffer($storefront_oid, $upsell_offer_oid, $approval_id): \ultracart\v2\models\SfvbUpsellOffer
```

Enable an upsell offer

Switches the offer on.  The only way to switch one on - create and update refuse active true on an offer that is off.  Needs sfvb_publish and the approval of the person who signed in the CLI, an approved upsell.enable request for this offer (see POST /sfvb/approvals).  An offer that is already on is returned unchanged, and no approval is used.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **upsell_offer_oid** | **int**|  |
 **approval_id** | **string**| The approval_id of an approved upsell.enable request for this offer.  Required when the offer is off.  See POST /sfvb/approvals. | [optional]

### Return type

[**\ultracart\v2\models\SfvbUpsellOffer**](../Model/SfvbUpsellOffer.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `enableSfvbUpsellPath()`

```php
enableSfvbUpsellPath($storefront_oid, $upsell_path_oid, $approval_id): \ultracart\v2\models\SfvbUpsellPath
```

Enable an upsell path

Switches the path on, so it starts running.  The only way to switch one on - create, update and unarchive refuse to.  An archived path is refused; unarchive it first.  Needs sfvb_publish and the approval of the person who signed in the CLI, an approved upsell.enable request for this path (see POST /sfvb/approvals).  A path that is already on is returned unchanged, and no approval is used.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **upsell_path_oid** | **int**|  |
 **approval_id** | **string**| The approval_id of an approved upsell.enable request for this path.  Required when the path is off.  See POST /sfvb/approvals. | [optional]

### Return type

[**\ultracart\v2\models\SfvbUpsellPath**](../Model/SfvbUpsellPath.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `endSfvbExperiment()`

```php
endSfvbExperiment($storefront_oid, $experiment_oid, $approval_id, $experiment_end_request): \ultracart\v2\models\SfvbExperiment
```

End an experiment

Ends a running experiment.  With winner_variation_number the winner gets every visitor, including visitors already assigned to another variation, and a page experiment's winning content is promoted into the page by the completion job on its next run, which also emails the merchant.  Without a winner a page experiment's id is cleared from its page body so the page shows variation 0, and a url experiment sends everyone to variation 0.  Always needs and the approval of the person who signed in the CLI - an approved experiment.end request for this experiment and winner.  An end with a winner always needs a fresh authenticator code; an end without a winner can be covered by the person's approval session (see POST /sfvb/approvals).


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **experiment_oid** | **int**|  |
 **approval_id** | **string**| The approval_id of an approved experiment.end request for this experiment and winner.  Required.  See POST /sfvb/approvals. | [optional]
 **experiment_end_request** | [**\ultracart\v2\models\SfvbExperimentEndRequest**](../Model/SfvbExperimentEndRequest.md)| The winner, if any | [optional]

### Return type

[**\ultracart\v2\models\SfvbExperiment**](../Model/SfvbExperiment.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: `application/json; charset=UTF-8`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `exportSfvbNotFound()`

```php
exportSfvbNotFound($storefront_oid, $include_bots, $include_tokens): \ultracart\v2\models\SfvbNotFoundResponse
```

Export the open 404 paths

Up to 5,000 open paths, most hits first, as the admin's mapping spreadsheet reads them, each with where a redirect rule already sends it.  Fixed, mapped and ignored paths are never included.  Paths only bots have hit are left out unless include_bots is true.  Tokens in paths are redacted unless include_tokens is true.  Read only.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **include_bots** | **bool**|  | [optional]
 **include_tokens** | **bool**|  | [optional]

### Return type

[**\ultracart\v2\models\SfvbNotFoundResponse**](../Model/SfvbNotFoundResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `favoriteSfvbLibraryEntry()`

```php
favoriteSfvbLibraryEntry($storefront_oid, $library_oid)
```

Favorite a library entry

Bookmarks the entry for the calling user.  Idempotent.  Owner or anyone the entry is shared with.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **library_oid** | **int**|  |

### Return type

void (empty response body)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `fixSfvbNotFoundEntry()`

```php
fixSfvbNotFoundEntry($storefront_oid, $not_found_id): \ultracart\v2\models\SfvbNotFoundEntry
```

Mark a 404 path fixed

For a path fixed by creating the page rather than a redirect.  It leaves the list; the next hit on the path clears the mark and lists it again.  The admin's Mark Fixed.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **not_found_id** | **string**|  |

### Return type

[**\ultracart\v2\models\SfvbNotFoundEntry**](../Model/SfvbNotFoundEntry.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `flushSfvbStoreFrontCache()`

```php
flushSfvbStoreFrontCache($approval_id)
```

Flush the StoreFront page cache

Marks every cached page on every storefront of the account out of date, so each re-renders on its next visit.  Templates, settings and files are not changed.  Allowed once per account every 15 minutes; an earlier call answers 429.  Needs an approved storefront_cache.flush request (POST approvals with no storefront_oid and empty params), and every request needs a fresh code.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **approval_id** | **string**| The approval_id of an approved storefront_cache.flush request for this account.  See POST /sfvb/approvals. | [optional]

### Return type

void (empty response body)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getSfvbAffiliateNetwork()`

```php
getSfvbAffiliateNetwork($storefront_oid, $affiliate_network_oid): \ultracart\v2\models\SfvbAffiliateNetwork
```

Read one affiliate network

The network with its conversion_pixel, and the hash_sha256 an update or delete sends back as If-Match.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **affiliate_network_oid** | **int**|  |

### Return type

[**\ultracart\v2\models\SfvbAffiliateNetwork**](../Model/SfvbAffiliateNetwork.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getSfvbAffiliateNetworks()`

```php
getSfvbAffiliateNetworks($storefront_oid): \ultracart\v2\models\SfvbAffiliateNetworksResponse
```

List a storefront's affiliate networks

Every affiliate network pixel, by name, with its settings and hash_sha256.  conversion_pixel is left out; its size and hash are shown.  Read one network for it.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |

### Return type

[**\ultracart\v2\models\SfvbAffiliateNetworksResponse**](../Model/SfvbAffiliateNetworksResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getSfvbApproval()`

```php
getSfvbApproval($approval_id): \ultracart\v2\models\SfvbApproval
```

Read one approval request

Poll this every interval_seconds after requesting an approval.  status is pending until the person decides, then approved or denied, and expired if nobody acts in 10 minutes.  Once the gated call has used it, status is used and outcome says whether the call succeeded.  Used with no outcome means the result is unknown, so check the target - never repeat the call.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **approval_id** | **string**|  |

### Return type

[**\ultracart\v2\models\SfvbApproval**](../Model/SfvbApproval.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getSfvbApprovals()`

```php
getSfvbApprovals(): \ultracart\v2\models\SfvbApprovalsResponse
```

List this sign-in's approval requests

Requests made with this sign-in in the last 24 hours, newest first, at most 50, with their status and outcome.  Use it to find a request whose id was lost, or to see what an earlier run did.


### Example


(No example for this operation).


### Parameters

This endpoint does not need any parameter.

### Return type

[**\ultracart\v2\models\SfvbApprovalsResponse**](../Model/SfvbApprovalsResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getSfvbBlogPost()`

```php
getSfvbBlogPost($storefront_oid, $blog_post_oid): \ultracart\v2\models\SfvbBlogPostDetail
```

Read a blog post

The whole post - body, excerpt, tags, images and where it is shown.  An image's url is the address to use for it in the body.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **blog_post_oid** | **int**|  |

### Return type

[**\ultracart\v2\models\SfvbBlogPostDetail**](../Model/SfvbBlogPostDetail.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getSfvbBlogPostTranslations()`

```php
getSfvbBlogPostTranslations($storefront_oid, $blog_post_oid, $language): \ultracart\v2\models\SfvbContentTranslationsResponse
```

Read a blog post's title, body and excerpt translations

For the title, body and excerpt, the English and, per language enabled on the storefront (or the one asked for), what shoppers see (hand, machine, pending or none), what the admin's translation dialog shows, and whether a hand translation is there, which a batch never overwrites.  hash_sha256 is the If-Match for a change.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **blog_post_oid** | **int**|  |
 **language** | **string**|  | [optional]

### Return type

[**\ultracart\v2\models\SfvbContentTranslationsResponse**](../Model/SfvbContentTranslationsResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getSfvbCampaign()`

```php
getSfvbCampaign($storefront_oid, $campaign_uuid): \ultracart\v2\models\SfvbCampaign
```

Get a campaign

One campaign, the same object as its list entry, with its emails and postcards in step order.  A deleted campaign is returned with deleted true.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **campaign_uuid** | **string**|  |

### Return type

[**\ultracart\v2\models\SfvbCampaign**](../Model/SfvbCampaign.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getSfvbCjsonUsedElements()`

```php
getSfvbCjsonUsedElements($compile_request): \ultracart\v2\models\SfvbElementsResponse
```

Element types used by a container


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **compile_request** | [**\ultracart\v2\models\SfvbCompileRequest**](../Model/SfvbCompileRequest.md)| CJSON to inspect |

### Return type

[**\ultracart\v2\models\SfvbElementsResponse**](../Model/SfvbElementsResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getSfvbCodeLibraryEmail()`

```php
getSfvbCodeLibraryEmail($storefront_oid, $library_item_oid): \ultracart\v2\models\SfvbCodeLibraryEmailResponse
```

One code library email item, with its body and file list

Answers for an item this account owns, one shared with it, or one published for everyone, approved by UltraCart and free, the same items listSfvbCodeLibraryEmails lists; anything else is not found.  Returns the title, description, subject, preview text, the body as stored and the image files the item carries, without their contents (#2126).


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **library_item_oid** | **int**|  |

### Return type

[**\ultracart\v2\models\SfvbCodeLibraryEmailResponse**](../Model/SfvbCodeLibraryEmailResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getSfvbCommsCampaignFolder()`

```php
getSfvbCommsCampaignFolder($storefront_oid, $folder_uuid): \ultracart\v2\models\SfvbCommsSequenceFolderResponse
```

Read one campaign folder

The folder, with the name and uuid of each campaign filed in it.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **folder_uuid** | **string**|  |

### Return type

[**\ultracart\v2\models\SfvbCommsSequenceFolderResponse**](../Model/SfvbCommsSequenceFolderResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getSfvbCommsCampaignFolders()`

```php
getSfvbCommsCampaignFolders($storefront_oid): \ultracart\v2\models\SfvbCommsSequenceFoldersResponse
```

List the campaign folders

Each campaign folder with how many campaigns are filed in it, whether the admin made it, and its hash_sha256.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |

### Return type

[**\ultracart\v2\models\SfvbCommsSequenceFoldersResponse**](../Model/SfvbCommsSequenceFoldersResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getSfvbCommsDashboardStats()`

```php
getSfvbCommsDashboardStats($storefront_oid, $days): \ultracart\v2\models\SfvbCommsDashboardResponse
```

Read every flow's and campaign's counts over a window, with the account's daily sending

rows cover each flow and campaign with activity in the last days (1 to 365, default 30); daily is the account's last 31 days of sending, whatever the window.  Read only.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **days** | **int**| The window for the rows, 1 to 365 days (default 30). | [optional]

### Return type

[**\ultracart\v2\models\SfvbCommsDashboardResponse**](../Model/SfvbCommsDashboardResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getSfvbCommsEmailClicks()`

```php
getSfvbCommsEmailClicks($storefront_oid, $commseq_uuid, $email_uuid, $days): \ultracart\v2\models\SfvbCommsClicksResponse
```

Read each link in one email and how often it was clicked

The email must be sent by an email or experiment step of this flow's or campaign's sequence; any other is 404.  Most clicked first, over the last days (1 to 365, default 30).  Read only.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **commseq_uuid** | **string**|  |
 **email_uuid** | **string**|  |
 **days** | **int**| The window, 1 to 365 days (default 30). | [optional]

### Return type

[**\ultracart\v2\models\SfvbCommsClicksResponse**](../Model/SfvbCommsClicksResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getSfvbCommsFlowFolder()`

```php
getSfvbCommsFlowFolder($storefront_oid, $folder_uuid): \ultracart\v2\models\SfvbCommsSequenceFolderResponse
```

Read one flow folder

The folder, with the name and uuid of each flow filed in it.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **folder_uuid** | **string**|  |

### Return type

[**\ultracart\v2\models\SfvbCommsSequenceFolderResponse**](../Model/SfvbCommsSequenceFolderResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getSfvbCommsFlowFolders()`

```php
getSfvbCommsFlowFolders($storefront_oid): \ultracart\v2\models\SfvbCommsSequenceFoldersResponse
```

List the flow folders

Each flow folder with how many flows are filed in it, whether the admin made it, and its hash_sha256.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |

### Return type

[**\ultracart\v2\models\SfvbCommsSequenceFoldersResponse**](../Model/SfvbCommsSequenceFoldersResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getSfvbCommsFolder()`

```php
getSfvbCommsFolder($storefront_oid, $folder_uuid): \ultracart\v2\models\SfvbCommsFolderResponse
```

Read one list and segment folder

The folder, with the name and uuid of each list and segment filed in it.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **folder_uuid** | **string**|  |

### Return type

[**\ultracart\v2\models\SfvbCommsFolderResponse**](../Model/SfvbCommsFolderResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getSfvbCommsFolders()`

```php
getSfvbCommsFolders($storefront_oid): \ultracart\v2\models\SfvbCommsFoldersResponse
```

List the list and segment folders

Each folder with how many lists and segments are filed in it, whether the admin made it, and its hash_sha256.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |

### Return type

[**\ultracart\v2\models\SfvbCommsFoldersResponse**](../Model/SfvbCommsFoldersResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getSfvbCommsList()`

```php
getSfvbCommsList($storefront_oid, $list_uuid): \ultracart\v2\models\SfvbCommsListResponse
```

Read one email list

The list's name, folder, member count, public settings, and the campaigns and flows that use it, each with whether it is live.  hash_sha256 is the If-Match for a change or an archive.  Never its members.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **list_uuid** | **string**|  |

### Return type

[**\ultracart\v2\models\SfvbCommsListResponse**](../Model/SfvbCommsListResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getSfvbCommsListMembers()`

```php
getSfvbCommsListMembers($storefront_oid, $list_uuid, $page, $page_size, $show_customer_data): \ultracart\v2\models\SfvbCommsMembersResponse
```

Read one page of a list's members

Each member's customer uuid, email and the date they joined.  Email addresses are masked (w***a@example.com) and customer_data is masked, unless show_customer_data is true, which returns the real addresses and needs the sfvb_publish scope.  Every such read is logged.  Ask for them only when the merchant needs a person's address.  Read only.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **list_uuid** | **string**|  |
 **page** | **int**| The page, from 1 | [optional]
 **page_size** | **int**| Members per page, 1 to 100 (default 50) | [optional]
 **show_customer_data** | **bool**| True to return the real email addresses instead of masked ones | [optional]

### Return type

[**\ultracart\v2\models\SfvbCommsMembersResponse**](../Model/SfvbCommsMembersResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getSfvbCommsLookup()`

```php
getSfvbCommsLookup($uuid): \ultracart\v2\models\SfvbCommsLookupResponse
```

Find which storefront a communications uuid lives on

Takes a campaign, flow, sequence, step, email, postcard, list or segment uuid and says which of this account's storefronts it is on, what it is, the campaign or flow it belongs to, and the command that reads it.  An archived campaign or flow is found too, with archived true, and owner.archived is true when what was found belongs to one.  A uuid nothing on this account has, another account's included, and a deleted step, email, postcard, list or segment, is 404.  Read only.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **uuid** | **string**| The uuid to find. |

### Return type

[**\ultracart\v2\models\SfvbCommsLookupResponse**](../Model/SfvbCommsLookupResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getSfvbCommsPlan()`

```php
getSfvbCommsPlan($storefront_oid): \ultracart\v2\models\SfvbCommsPlanResponse
```

Read the account's communications plan and sending health

The plan, its customer and email caps, what has been sent against them, and the spam pause, with notes on anything that stops sends.  Account-wide.  Never a price, fee or upgrade option; the plan is changed in the admin.  Read only.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |

### Return type

[**\ultracart\v2\models\SfvbCommsPlanResponse**](../Model/SfvbCommsPlanResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getSfvbCommsProviders()`

```php
getSfvbCommsProviders($storefront_oid): \ultracart\v2\models\SfvbCommsProvidersResponse
```

List the email providers the account can import lists from

Each provider that can share list members, connected or not, with a connected one's lists.  Each call asks the providers themselves, so it is rate limited.  No credential or connect URL is returned.  import_allowed says whether the account may import.  Read only.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |

### Return type

[**\ultracart\v2\models\SfvbCommsProvidersResponse**](../Model/SfvbCommsProvidersResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getSfvbCommsSegment()`

```php
getSfvbCommsSegment($storefront_oid, $segment_uuid): \ultracart\v2\models\SfvbCommsSegmentResponse
```

Read one segment, with its rule

The segment's name, folder, rule, member count at its last rebuild, whether a rebuild is still due, and the campaigns and flows that use it, each with whether it is live.  hash_sha256 is the If-Match for an update.  Never its members, its Facebook audience, its ranking or its third party sync settings.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **segment_uuid** | **string**|  |

### Return type

[**\ultracart\v2\models\SfvbCommsSegmentResponse**](../Model/SfvbCommsSegmentResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getSfvbCommsSegmentMembers()`

```php
getSfvbCommsSegmentMembers($storefront_oid, $segment_uuid, $page, $page_size, $show_customer_data): \ultracart\v2\models\SfvbCommsMembersResponse
```

Read one page of a segment's members

Each member's customer uuid, email and the date they joined.  Email addresses are masked (w***a@example.com) and customer_data is masked, unless show_customer_data is true, which returns the real addresses and needs the sfvb_publish scope.  Every such read is logged.  Ask for them only when the merchant needs a person's address.  Read only.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **segment_uuid** | **string**|  |
 **page** | **int**| The page, from 1 | [optional]
 **page_size** | **int**| Members per page, 1 to 100 (default 50) | [optional]
 **show_customer_data** | **bool**| True to return the real email addresses instead of masked ones | [optional]

### Return type

[**\ultracart\v2\models\SfvbCommsMembersResponse**](../Model/SfvbCommsMembersResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getSfvbCommsSendingDomain()`

```php
getSfvbCommsSendingDomain($domain): \ultracart\v2\models\SfvbCommsSendingDomain
```

Read a sending domain

One sending domain as stored.  To check an amazon domain's DNS again, use the status call.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain** | **string**|  |

### Return type

[**\ultracart\v2\models\SfvbCommsSendingDomain**](../Model/SfvbCommsSendingDomain.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getSfvbCommsSendingDomains()`

```php
getSfvbCommsSendingDomains(): \ultracart\v2\models\SfvbCommsSendingDomainsResponse
```

List the sending domains

Every domain the account sends email from, with its provider, verification status and the DNS records an amazon domain needs.  mailgun_api_key is always a mask.


### Example


(No example for this operation).


### Parameters

This endpoint does not need any parameter.

### Return type

[**\ultracart\v2\models\SfvbCommsSendingDomainsResponse**](../Model/SfvbCommsSendingDomainsResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getSfvbCommsSequenceStats()`

```php
getSfvbCommsSequenceStats($storefront_oid, $commseq_uuid, $days): \ultracart\v2\models\SfvbCommsSequenceStatsResponse
```

Read a flow's or campaign's counts, overall and step by step

overall covers all time; each email, SMS, postcard and branch step covers the last days (1 to 365, default 30).  Each step reports only the counts its channel records and names the rest in not_measured, so a missing count is never zero.  Bounces, opens and spam are counts here, not separate reports.  Read only.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **commseq_uuid** | **string**|  |
 **days** | **int**| The window for the step counts, 1 to 365 days (default 30). | [optional]

### Return type

[**\ultracart\v2\models\SfvbCommsSequenceStatsResponse**](../Model/SfvbCommsSequenceStatsResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getSfvbCommsSettings()`

```php
getSfvbCommsSettings($storefront_oid): \ultracart\v2\models\SfvbCommsSettingsResponse
```

Read a storefront's communications settings

The postcard return address, the default marketing and transactional senders, and the default SMS number, with what each one drives in notes.  Read only.  hash_sha256 is the If-Match for an update.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |

### Return type

[**\ultracart\v2\models\SfvbCommsSettingsResponse**](../Model/SfvbCommsSettingsResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getSfvbCommsTemplate()`

```php
getSfvbCommsTemplate($storefront_oid, $email_template_oid): \ultracart\v2\models\SfvbCommsTemplateResponse
```

Read one saved email template's body

A system template or one saved on this storefront; any other is 404.  container_cjson is the body.  The Velocity template it renders inside is the theme file at template_path; read it with the files endpoints.  Read only.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **email_template_oid** | **int**|  |

### Return type

[**\ultracart\v2\models\SfvbCommsTemplateResponse**](../Model/SfvbCommsTemplateResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getSfvbCommsTemplates()`

```php
getSfvbCommsTemplates($storefront_oid): \ultracart\v2\models\SfvbCommsTemplatesResponse
```

List the email templates a new email can start from

One list: UltraCart's system templates and this storefront's saved ones (each with email_template_oid), then base templates, the active theme's files an email renders inside (each with path).  Read only.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |

### Return type

[**\ultracart\v2\models\SfvbCommsTemplatesResponse**](../Model/SfvbCommsTemplatesResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getSfvbCommsTwilioAccount()`

```php
getSfvbCommsTwilioAccount(): \ultracart\v2\models\SfvbCommsTwilioAccountResponse
```

Read the Twilio account

The account's Twilio account, used for SMS and the phone system, or none.  An account has at most one.  auth_token is always a mask.


### Example


(No example for this operation).


### Parameters

This endpoint does not need any parameter.

### Return type

[**\ultracart\v2\models\SfvbCommsTwilioAccountResponse**](../Model/SfvbCommsTwilioAccountResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getSfvbCommsUnreferenced()`

```php
getSfvbCommsUnreferenced($storefront_oid): \ultracart\v2\models\SfvbCommsUnreferencedResponse
```

List the emails and postcards on a storefront that no step names

An email or postcard no step of any sequence on this storefront names, an off or archived flow's included, so nothing sends it.  The admin's add can leave one when its second call fails.  Most recently changed first.  Read only, nothing is deleted.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |

### Return type

[**\ultracart\v2\models\SfvbCommsUnreferencedResponse**](../Model/SfvbCommsUnreferencedResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getSfvbContainer()`

```php
getSfvbContainer($storefront_oid, $owner_type, $owner_object_id, $container_name): \ultracart\v2\models\SfvbContainerResponse
```

Read a container stored outside the file system

owner_type is one of upsell, email, postcardfront, postcardback, item or itemid.  It also says how owner_object_id is read - item and upsell take an oid, itemid takes a merchant item id, and the rest take an esp uuid.  itemid reaches the same containers as item and is the way to address one from a storefront, where data-context-item-id carries the merchant item id and the oid appears nowhere.  Item containers also require container_name.  Theme and page containers are files; read those through files/content.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **owner_type** | **string**|  |
 **owner_object_id** | **string**|  |
 **container_name** | **string**|  | [optional]

### Return type

[**\ultracart\v2\models\SfvbContainerResponse**](../Model/SfvbContainerResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getSfvbContainerVersion()`

```php
getSfvbContainerVersion($storefront_oid, $container_history_oid, $owner_type, $owner_object_id, $container_name): \ultracart\v2\models\SfvbContainerVersion
```

Read the CJSON stored in one container history entry

Inspect or diff an earlier version without reverting to it.  The version is addressed through the container that owns it, so a history oid belonging to some other resource cannot be read through this route.  owner_type also says how owner_object_id is read, and itemid addresses an item container by merchant item id.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **container_history_oid** | **int**|  |
 **owner_type** | **string**|  | [optional]
 **owner_object_id** | **string**|  | [optional]
 **container_name** | **string**|  | [optional]

### Return type

[**\ultracart\v2\models\SfvbContainerVersion**](../Model/SfvbContainerVersion.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getSfvbCoupon()`

```php
getSfvbCoupon($coupon_oid): \ultracart\v2\models\SfvbCouponResponse
```

Read a coupon

One coupon in the coupon REST API's shape, with its hash_sha256, which an update or delete must send back, and its warnings.  The UltraCart user behind the token needs Edit Users or Manage Marketing.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **coupon_oid** | **int**| The coupon. |

### Return type

[**\ultracart\v2\models\SfvbCouponResponse**](../Model/SfvbCouponResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getSfvbCouponByCode()`

```php
getSfvbCouponByCode($merchant_code): \ultracart\v2\models\SfvbCouponResponse
```

Read a coupon by its code

The coupon with this merchant code, matched without regard to case, as GET coupons/{coupon_oid} answers it.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **merchant_code** | **string**| The merchant code. |

### Return type

[**\ultracart\v2\models\SfvbCouponResponse**](../Model/SfvbCouponResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getSfvbCouponHistory()`

```php
getSfvbCouponHistory($coupon_oid): \ultracart\v2\models\SfvbCouponHistoryResponse
```

Read a coupon's changes

The coupon's changes made through this API, newest first, up to 100, each with the coupon before and after, the approval and who signed in.  Works for a deleted coupon too.  Changes made in the admin or with the coupon REST API are not recorded here.  To undo a change, update the coupon with its before.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **coupon_oid** | **int**| The coupon. |

### Return type

[**\ultracart\v2\models\SfvbCouponHistoryResponse**](../Model/SfvbCouponHistoryResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getSfvbCoupons()`

```php
getSfvbCoupons($merchant_code, $coupon_type, $include_expired, $offset, $limit): \ultracart\v2\models\SfvbCouponsResponse
```

List coupons

Coupons on the account, by merchant code, each in the coupon REST API's shape with its hash_sha256 and warnings.  merchant_code matches anywhere in the code, without regard to case.  Expired coupons are left out unless include_expired is true.  The UltraCart user behind the token needs Edit Users or Manage Marketing.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **merchant_code** | **string**| Part of the merchant code, matched anywhere without regard to case. | [optional]
 **coupon_type** | **string**| Only coupons of this type, the coupon REST API&#39;s coupon_type. | [optional]
 **include_expired** | **bool**| True to include expired coupons. | [optional]
 **offset** | **int**| The first coupon to return, from 0. | [optional]
 **limit** | **int**| Coupons per page, 1 to 200.  Default 100. | [optional]

### Return type

[**\ultracart\v2\models\SfvbCouponsResponse**](../Model/SfvbCouponsResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getSfvbDocsGap()`

```php
getSfvbDocsGap($report_id): \ultracart\v2\models\SfvbDocsGap
```

Get a documentation-gap report's status

The status of a report this account sent.  received until UltraCart staff look at it, then accepted, declined or fixed.  The report text and UltraCart's internal notes are not returned.  A report from another account answers 404.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **report_id** | **string**|  |

### Return type

[**\ultracart\v2\models\SfvbDocsGap**](../Model/SfvbDocsGap.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getSfvbElement()`

```php
getSfvbElement($element_type): \ultracart\v2\models\SfvbElementSchemaResponse
```

Configuration schema and field card for one element type

schema is the draft-07 JSON schema for the element config object and doc is the markdown field card, both as strings.  Either is omitted when none has been published for the element, which is still a 200.  The catalog is published by the visual builder release process, and a republish can take up to an hour to appear here.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **element_type** | **string**|  |

### Return type

[**\ultracart\v2\models\SfvbElementSchemaResponse**](../Model/SfvbElementSchemaResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getSfvbEmail()`

```php
getSfvbEmail($storefront_oid, $email_uuid): \ultracart\v2\models\SfvbEmail
```

Get a flow or campaign email's subject and preview text

The subject, preview text and hash_sha256 to send as If-Match when updating them, with whether the email is live and its review state.  The body is the email container (owner type email).  The Velocity template it renders inside is the theme file at template_path; read it with the files endpoints, whose read reports valid and velocity_errors.  Find the uuid in the storefront's campaigns and flows.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **email_uuid** | **string**|  |

### Return type

[**\ultracart\v2\models\SfvbEmail**](../Model/SfvbEmail.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getSfvbEvents()`

```php
getSfvbEvents($after, $storefront_oid, $limit): \ultracart\v2\models\SfvbEventsResponse
```

Replay events

The signed-in person's events after the cursor, oldest first.  Events are kept 72 hours; an older cursor returns resync_required, and then the caller re-lists what it was waiting on.  Events about one sign-in's requests, such as approvals, are only returned to that sign-in.  limit is 1 to 500, default 100.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **after** | **string**| Return events after this event_id.  Leave it out for every event kept. | [optional]
 **storefront_oid** | **int**| Only events about this storefront, plus merchant-level ones. | [optional]
 **limit** | **int**| At most this many events, 1 to 500. | [optional]

### Return type

[**\ultracart\v2\models\SfvbEventsResponse**](../Model/SfvbEventsResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getSfvbEventsAuthorization()`

```php
getSfvbEventsAuthorization($events_auth_request): \ultracart\v2\models\SfvbEventsAuthResponse
```

Open the event stream

Returns a websocket URL and a single-use token, valid for 5 minutes, for the signed-in person's event stream.  Events are thin hints, type and ids only, and the stream is at most once.  Re-read the object before acting, and after every reconnect replay from the last event_id with GET events.  Send ping messages to keep the connection open, and reconnect with a new token before two hours.  Requires a token that resolves to a user, so use the device authorization flow.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **events_auth_request** | [**\ultracart\v2\models\SfvbEventsAuthRequest**](../Model/SfvbEventsAuthRequest.md)| Optional storefront filter | [optional]

### Return type

[**\ultracart\v2\models\SfvbEventsAuthResponse**](../Model/SfvbEventsAuthResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: `application/json; charset=UTF-8`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getSfvbExperiment()`

```php
getSfvbExperiment($storefront_oid, $experiment_oid, $daily): \ultracart\v2\models\SfvbExperiment
```

Read one experiment and its statistics

The experiment, its variations and their statistics, and with daily=true each variation's daily rows.  p95_sessions_needed is estimated only after 1000 sessions, and sessions_needed_computed_dts says when.  For a url experiment, router_url is the address visitors must enter through.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **experiment_oid** | **int**|  |
 **daily** | **bool**| Include each variation&#39;s daily statistics | [optional]

### Return type

[**\ultracart\v2\models\SfvbExperiment**](../Model/SfvbExperiment.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getSfvbExperimentObjectives()`

```php
getSfvbExperimentObjectives($storefront_oid): \ultracart\v2\models\SfvbExperimentObjectivesResponse
```

List the objectives an experiment can optimize

Each objective with what is measured per session and compared between variations, the usual optimization type, and whether it needs an event name.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |

### Return type

[**\ultracart\v2\models\SfvbExperimentObjectivesResponse**](../Model/SfvbExperimentObjectivesResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getSfvbFileContent()`

```php
getSfvbFileContent($storefront_oid, $path, $version): \ultracart\v2\models\SfvbFileContentResponse
```

Read a storefront file

Returns the current content, or an earlier version when version is supplied.  Send the body's hash_sha256 back as If-Match when writing.  The ETag header carries the same hash, but a compressing proxy may append a suffix such as -gzip to it, so prefer the body value.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **path** | **string**|  | [optional]
 **version** | **int**|  | [optional]

### Return type

[**\ultracart\v2\models\SfvbFileContentResponse**](../Model/SfvbFileContentResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getSfvbFileContents()`

```php
getSfvbFileContents($storefront_oid, $files_request): \ultracart\v2\models\SfvbFilesContentResponse
```

Read several storefront files

The current content of up to 50 files in one call, each answered exactly as the single file read answers it.  A file that can't be read carries its own error and the others are still read.  When the response reaches its size limit, the paths not yet read come back in remaining_paths; send them again.  Only reads - a POST because the list of paths can be long.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **files_request** | [**\ultracart\v2\models\SfvbFilesContentRequest**](../Model/SfvbFilesContentRequest.md)| The files to read |

### Return type

[**\ultracart\v2\models\SfvbFilesContentResponse**](../Model/SfvbFilesContentResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getSfvbFileUploadUrl()`

```php
getSfvbFileUploadUrl($storefront_oid, $extension): \ultracart\v2\models\SfvbFileUploadUrlResponse
```

Get a URL to upload a binary asset to

Binary content does not travel through this API as JSON, so uploading an image, font, video or PDF is two steps.  Ask here for a URL, PUT the raw bytes straight to it, then call uploadSfvbFile quoting the key you were given.  The bytes never pass through the API server.  The extension is checked against the accepted type list before a URL is issued, so an unsupported type fails here rather than after you have sent the file.  The URL is short lived and the key is bound to your account.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **extension** | **string**|  |

### Return type

[**\ultracart\v2\models\SfvbFileUploadUrlResponse**](../Model/SfvbFileUploadUrlResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getSfvbFlow()`

```php
getSfvbFlow($storefront_oid, $flow_uuid): \ultracart\v2\models\SfvbFlow
```

Get a flow

One flow, the same object as its list entry, with its emails and postcards in step order.  A deleted flow is returned with deleted true.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **flow_uuid** | **string**|  |

### Return type

[**\ultracart\v2\models\SfvbFlow**](../Model/SfvbFlow.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getSfvbI18nGlossary()`

```php
getSfvbI18nGlossary($storefront_oid): \ultracart\v2\models\SfvbI18nGlossary
```

Read the storefront's translation glossary

The storefront's glossary, plain markdown with terms not to translate, required translations, tone and words to avoid.  Read it before translating anything.  Empty when none has been saved.  Each storefront has its own, because a storefront is often its own brand.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |

### Return type

[**\ultracart\v2\models\SfvbI18nGlossary**](../Model/SfvbI18nGlossary.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getSfvbI18nLanguages()`

```php
getSfvbI18nLanguages($storefront_oid): \ultracart\v2\models\SfvbI18nLanguagesResponse
```

List a storefront's languages

Every language the storefront can be translated into, with UltraCart's three-letter code (ESP for Spanish), the other spellings accepted, whether it is enabled, the default and right to left.  Language maps in CJSON and render take the code.  English is the source of every string.  Also gives the machine translation estimate for one more language, and the hash_sha256 an enable or disable sends back.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |

### Return type

[**\ultracart\v2\models\SfvbI18nLanguagesResponse**](../Model/SfvbI18nLanguagesResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getSfvbI18nMachineTranslations()`

```php
getSfvbI18nMachineTranslations($storefront_oid, $theme_oid, $widget_id, $property): \ultracart\v2\models\SfvbI18nMachineTranslationsResponse
```

Read where a widget setting's translations come from

For one multilingual widget setting, named by widget_id and property on a theme (the active theme unless theme_oid is given), each enabled language's text and whether a shopper sees a hand translation from the language map, a machine translation, one still queued (pending) or none yet.  The setting is registered when its container is saved.  Nothing is generated by reading it.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **theme_oid** | **int**|  | [optional]
 **widget_id** | **string**|  | [optional]
 **property** | **string**|  | [optional]

### Return type

[**\ultracart\v2\models\SfvbI18nMachineTranslationsResponse**](../Model/SfvbI18nMachineTranslationsResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getSfvbI18nMessage()`

```php
getSfvbI18nMessage($storefront_oid, $key, $theme_oid): \ultracart\v2\models\SfvbI18nMessage
```

Read one built-in message

One message by key, with the hash_sha256 a set or reset sends back.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **key** | **string**|  |
 **theme_oid** | **int**|  | [optional]

### Return type

[**\ultracart\v2\models\SfvbI18nMessage**](../Model/SfvbI18nMessage.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getSfvbI18nMessageMachineTranslations()`

```php
getSfvbI18nMessageMachineTranslations($storefront_oid, $key, $theme_oid): \ultracart\v2\models\SfvbI18nMachineTranslationsResponse
```

Read where a message's translations come from

For one message, each enabled language's text and whether a shopper sees a hand translation, a machine translation, one still queued (pending) or none yet.  Nothing is generated by reading it.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **key** | **string**|  |
 **theme_oid** | **int**|  | [optional]

### Return type

[**\ultracart\v2\models\SfvbI18nMachineTranslationsResponse**](../Model/SfvbI18nMachineTranslationsResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getSfvbItem()`

```php
getSfvbItem($storefront_oid, $merchant_item_id, $merchant_item_oid): \ultracart\v2\models\SfvbItemResponse
```

Read an item's storefront facing content

The attributes, images, title, description and search metadata a StoreFront element can render, reconciled against the templates behind the pages this item sits on.  An attribute a template declares but nothing has set comes back present with an empty value, which is how you discover what the page is asking for.  Pricing and related items have their own calls, items/pricing and items/related.  Shipping, inventory, tax, variants and kit structure stay with the item API.  Address by merchant_item_id, the value data-context-item-id carries, or by merchant_item_oid.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **merchant_item_id** | **string**| The merchant item id, as a storefront carries it | [optional]
 **merchant_item_oid** | **int**| The item oid.  Send this or merchant_item_id, not both | [optional]

### Return type

[**\ultracart\v2\models\SfvbItemResponse**](../Model/SfvbItemResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getSfvbItemPages()`

```php
getSfvbItemPages($storefront_oid, $merchant_item_id, $merchant_item_oid): \ultracart\v2\models\SfvbItemPages
```

Read the pages an item is on and its default page

Every page the item is assigned to on this storefront, whether each is visible, and which is the default - the page the item's canonical link uses.  Another storefront's pages aren't listed.  hash_sha256 is the same value the default-page dry run reports as current_sha256.  Address the item by merchant_item_id or merchant_item_oid.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **merchant_item_id** | **string**|  | [optional]
 **merchant_item_oid** | **int**|  | [optional]

### Return type

[**\ultracart\v2\models\SfvbItemPages**](../Model/SfvbItemPages.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getSfvbItemPreorder()`

```php
getSfvbItemPreorder($storefront_oid, $merchant_item_id, $merchant_item_oid): \ultracart\v2\models\SfvbItemPreorder
```

Read an item's pre-order flag and ETA

Whether the item is on pre-order, its ETA, and what itempreorder shows shoppers because of them, with a hash_sha256 to send as If-Match when changing them.  A variation is an item of its own and can be read here; read a parent's variations together with GET items/preorder/children.  Address by merchant_item_id or merchant_item_oid.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **merchant_item_id** | **string**|  | [optional]
 **merchant_item_oid** | **int**|  | [optional]

### Return type

[**\ultracart\v2\models\SfvbItemPreorder**](../Model/SfvbItemPreorder.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getSfvbItemPreorderChildren()`

```php
getSfvbItemPreorderChildren($storefront_oid, $merchant_item_id, $merchant_item_oid): \ultracart\v2\models\SfvbItemPreorderListResponse
```

Read the pre-order flag and ETA of a parent item's variations

The parent's own values and each variation's, with the option values that pick it (such as Size 2T) and its hash_sha256 to send when changing it.  Read fresh, never from a cache.  Address the parent by merchant_item_id or merchant_item_oid.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **merchant_item_id** | **string**|  | [optional]
 **merchant_item_oid** | **int**|  | [optional]

### Return type

[**\ultracart\v2\models\SfvbItemPreorderListResponse**](../Model/SfvbItemPreorderListResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getSfvbItemPricing()`

```php
getSfvbItemPricing($storefront_oid, $merchant_item_id, $merchant_item_oid): \ultracart\v2\models\SfvbItemPricing
```

Read what an item charges

Price, sale (with whether it applies now), MSRP and retail volume pricing - what itemprice, itemsale, itemmsrp, itemsavings and itemvolumediscounts render - with a hash_sha256 to send as If-Match when changing it.  Wholesale pricing tiers are not shown.  Address by merchant_item_id or merchant_item_oid.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **merchant_item_id** | **string**|  | [optional]
 **merchant_item_oid** | **int**|  | [optional]

### Return type

[**\ultracart\v2\models\SfvbItemPricing**](../Model/SfvbItemPricing.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getSfvbItemRelated()`

```php
getSfvbItemRelated($storefront_oid, $merchant_item_id, $merchant_item_oid): \ultracart\v2\models\SfvbItemRelated
```

Read an item's related items

What itemrelateditemslist lists - the merchant's own related items (user, addon, complementary) and the ones UltraCart calculates (system), with a hash_sha256 to send as If-Match when changing them.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **merchant_item_id** | **string**|  | [optional]
 **merchant_item_oid** | **int**|  | [optional]

### Return type

[**\ultracart\v2\models\SfvbItemRelated**](../Model/SfvbItemRelated.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getSfvbItemTranslations()`

```php
getSfvbItemTranslations($storefront_oid, $merchant_item_id, $merchant_item_oid, $language): \ultracart\v2\models\SfvbItemTranslationsResponse
```

Read an item's title, extended description and text attribute translations

For the title, the extended description and each text or HTML attribute with a value (field is the word attribute, a colon and the attribute's name), the English and, per language enabled on the storefront (or the one asked for), what shoppers see (hand, machine, pending or none), what the item editor's translation dialog shows, and whether a hand translation is there, which a batch never overwrites.  hash_sha256 is the If-Match for a change.  Address by merchant_item_id or merchant_item_oid.  A translation belongs to the item, so it shows on every storefront of the account that renders the item; the storefront in the path only decides which languages are enabled.  An attribute's translation shows only where the template renders it with getAttributeValueI18N or getAttributeI18N.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **merchant_item_id** | **string**|  | [optional]
 **merchant_item_oid** | **int**|  | [optional]
 **language** | **string**|  | [optional]

### Return type

[**\ultracart\v2\models\SfvbItemTranslationsResponse**](../Model/SfvbItemTranslationsResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getSfvbItemVariations()`

```php
getSfvbItemVariations($storefront_oid, $merchant_item_id, $merchant_item_oid): \ultracart\v2\models\SfvbItemVariations
```

Read an item's variations

The variation axes, such as Size, with their options in the order shoppers see them, and every filled combination with the child item it sells and its quantity.  A combination not listed has no child, and storefronts show it as unavailable.  hash_sha256 goes back as If-Match on the update.  Address the parent by merchant_item_id or merchant_item_oid.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **merchant_item_id** | **string**|  | [optional]
 **merchant_item_oid** | **int**|  | [optional]

### Return type

[**\ultracart\v2\models\SfvbItemVariations**](../Model/SfvbItemVariations.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getSfvbLibraryEntry()`

```php
getSfvbLibraryEntry($storefront_oid, $library_oid, $revision_number): \ultracart\v2\models\SfvbLibraryEntry
```

Read one library entry including its CJSON

The owner gets the draft with its hash_sha256, which an update, delete or publish sends back as If-Match.  Everyone else gets the latest published revision.  Pin a published revision with revision_number.  Read content_manifest before installing.  If the fragment references images or other storefront files those paths will not resolve on this storefront until the entry is installed, so use install rather than this when the intent is to place the fragment.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **library_oid** | **int**|  |
 **revision_number** | **int**| A published revision to read instead of the default. | [optional]

### Return type

[**\ultracart\v2\models\SfvbLibraryEntry**](../Model/SfvbLibraryEntry.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getSfvbLibraryHistory()`

```php
getSfvbLibraryHistory($storefront_oid, $library_oid): \ultracart\v2\models\SfvbLibraryHistoryResponse
```

List a library entry's published revisions

Newest first, each with its release notes and hash.  Read one with getSfvbLibraryEntry and revision_number.  The owner and anyone the entry is shared with can list it.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **library_oid** | **int**|  |

### Return type

[**\ultracart\v2\models\SfvbLibraryHistoryResponse**](../Model/SfvbLibraryHistoryResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getSfvbLibraryShareTargets()`

```php
getSfvbLibraryShareTargets($storefront_oid): \ultracart\v2\models\SfvbLibraryShareTargetsResponse
```

List the accounts a library entry can be shared with

The calling account's linked accounts, each with its merchant id and company.  These are the only merchants a share can name.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |

### Return type

[**\ultracart\v2\models\SfvbLibraryShareTargetsResponse**](../Model/SfvbLibraryShareTargetsResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getSfvbLibraryTaxonomy()`

```php
getSfvbLibraryTaxonomy($storefront_oid): \ultracart\v2\models\SfvbLibraryTaxonomyCatalog
```

List the allowed library tags

The fixed tag list for purpose, section, industry and style, each tag with a one line description.  Saving an entry refuses any tag not on it with sfvb.library_taxonomy_unknown, naming the closest one.  The same tags are the facet_purpose, facet_section, facet_industry and facet_style search facets.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |

### Return type

[**\ultracart\v2\models\SfvbLibraryTaxonomyCatalog**](../Model/SfvbLibraryTaxonomyCatalog.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getSfvbMenu()`

```php
getSfvbMenu($storefront_oid, $code): \ultracart\v2\models\SfvbMenu
```

Read one store menu and its entries

The whole tree, in render order.  Page entries carry the page_path they resolve to and item entries the merchant_item_id, rather than the oids the storage keeps.  Menu item oids are not returned at all because a write regenerates every one of them.  Keep hash_sha256 - it is the If-Match a write needs.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **code** | **string**| Menu code, matched without regard to case |

### Return type

[**\ultracart\v2\models\SfvbMenu**](../Model/SfvbMenu.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getSfvbMenus()`

```php
getSfvbMenus($storefront_oid, $include_entries): \ultracart\v2\models\SfvbMenusResponse
```

List a storefront's store menus

The menus a menu element's menuName can name, sorted by code.  Without include_entries each menu is listed without its entries; with include_entries=true each carries the tree the single-menu read returns, so one call reads every menu.  A code the active theme's templates ask for but nothing has created is included with unconfigured true - that code renders an empty list today, and writing it creates it.  A menu no template names is marked undeclared, which usually means a menuName is misspelled.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **include_entries** | **bool**| True to include each menu&#39;s entries | [optional]

### Return type

[**\ultracart\v2\models\SfvbMenusResponse**](../Model/SfvbMenusResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getSfvbNotFound()`

```php
getSfvbNotFound($storefront_oid, $since, $sort, $include_bots, $include_tokens, $q, $limit, $redirected): \ultracart\v2\models\SfvbNotFoundResponse
```

List the paths that answered 404

The paths shoppers asked for that answered 404, most hits first or by last_seen.  Paths only, never query strings.  Bots are left out unless include_bots.  Token-like path segments show as {token} unless include_tokens.  A path stays listed after a redirect rule catches it, with redirected_to set.  redirected=false lists only paths no rule catches yet, and redirected=true only those one does.  limit is 1 to 100, default 50.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **since** | **string**|  | [optional]
 **sort** | **string**|  | [optional]
 **include_bots** | **bool**|  | [optional]
 **include_tokens** | **bool**|  | [optional]
 **q** | **string**|  | [optional]
 **limit** | **int**|  | [optional]
 **redirected** | **bool**|  | [optional]

### Return type

[**\ultracart\v2\models\SfvbNotFoundResponse**](../Model/SfvbNotFoundResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getSfvbNotFoundEntry()`

```php
getSfvbNotFoundEntry($storefront_oid, $not_found_id, $include_tokens): \ultracart\v2\models\SfvbNotFoundEntryResponse
```

Read one 404 path with its recent hits

One entry with up to 100 recent hits, each with its time, the linking host, the user agent and whether it was a bot.  Client IP addresses are never returned.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **not_found_id** | **string**|  |
 **include_tokens** | **bool**|  | [optional]

### Return type

[**\ultracart\v2\models\SfvbNotFoundEntryResponse**](../Model/SfvbNotFoundEntryResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getSfvbNotFoundPage()`

```php
getSfvbNotFoundPage($storefront_oid): \ultracart\v2\models\SfvbNotFoundPage
```

What renders the storefront's 404 page

The site_404.vm the active theme renders for a 404, found the way the storefront finds it, and whether it exists.  Without it the storefront serves a plain fallback.  Edit it with the file endpoints.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |

### Return type

[**\ultracart\v2\models\SfvbNotFoundPage**](../Model/SfvbNotFoundPage.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getSfvbNotFoundSummary()`

```php
getSfvbNotFoundSummary($storefront_oid): \ultracart\v2\models\SfvbNotFoundSummary
```

The 404 log's trend

The admin's 404 charts: hits per day for 30 and 7 days and per hour for 24 hours, bots included, plus up to 10 open paths first seen in the last 30 days.  Read only.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |

### Return type

[**\ultracart\v2\models\SfvbNotFoundSummary**](../Model/SfvbNotFoundSummary.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getSfvbOrderPageViewHistory()`

```php
getSfvbOrderPageViewHistory($storefront_oid, $order_id, $approval_id): \ultracart\v2\models\SfvbOrderPageViewHistoryResponse
```

Read an order's page view history and the analytics provider events of its session

The pages the shopper viewed before buying, in time order, with any upsell closer rows, and one entry per analytics provider event (platform and event id) with its browser pixel and server to server legs, status, response or skip reason, value, currency, items and identity checks.  The order must have been placed on this storefront, and the signed-in user needs the Review Order permission.  Provider events are complete only for sessions from December 1 2026.  Without customer details, page paths keep only marketing parameters, the referrer is its host and payloads are masked; identity_checks still say whether each provider received the order's own email and phone.  With an approved order.pii_read naming the order in the Approval-Id header, everything is returned exactly as recorded, including the customer's email; the approval covers any number of reads for one hour and each read is audited.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **order_id** | **string**|  |
 **approval_id** | **string**| The approval_id of an approved order.pii_read request naming this order, to include customer details.  Optional; without it nothing that may identify the shopper is returned.  See POST /sfvb/approvals. | [optional]

### Return type

[**\ultracart\v2\models\SfvbOrderPageViewHistoryResponse**](../Model/SfvbOrderPageViewHistoryResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getSfvbPage()`

```php
getSfvbPage($storefront_oid, $path, $catalog_group_oid): \ultracart\v2\models\SfvbPageResponse
```

Read a page's attributes and images

What the pageattribute and pageimage elements render for this page.  These are not in any file, which is why a page folder can be empty and its elements still render something.  Attributes and image codes a template declares but nothing has set are included, so the response describes what the page can show rather than only what has been saved.  Name the page by path or by catalog_group_oid, not both.  The oid is the id the page list and menu reads return, and it stays the same when the page moves.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **path** | **string**| Page path, for example /catalog/dispensers/.  Required unless catalog_group_oid is given. | [optional]
 **catalog_group_oid** | **int**| The page&#39;s id, in place of path | [optional]

### Return type

[**\ultracart\v2\models\SfvbPageResponse**](../Model/SfvbPageResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getSfvbPageBlogPosts()`

```php
getSfvbPageBlogPosts($storefront_oid, $path): \ultracart\v2\models\SfvbPageBlogPostsResponse
```

Read the blog posts assigned to a page

The posts the page shows.  uses_selectors is true when the page's blog post selectors choose them instead.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **path** | **string**| Page path, for example /blog/ |

### Return type

[**\ultracart\v2\models\SfvbPageBlogPostsResponse**](../Model/SfvbPageBlogPostsResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getSfvbPageItems()`

```php
getSfvbPageItems($storefront_oid, $path): \ultracart\v2\models\SfvbPageItemsResponse
```

Read the items assigned to a page

The items on the page with their sort order and url part.  uses_selectors is true when the page's selectors choose its items instead.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **path** | **string**| Page path, for example /lp/spring-sale/ |

### Return type

[**\ultracart\v2\models\SfvbPageItemsResponse**](../Model/SfvbPageItemsResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getSfvbPageSelectors()`

```php
getSfvbPageSelectors($storefront_oid, $path): \ultracart\v2\models\SfvbPageSelectors
```

Read a page's selectors

The conditions that choose the page's items and blog posts, and whether each set must all match.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **path** | **string**| Page path, for example /lp/spring-sale/ |

### Return type

[**\ultracart\v2\models\SfvbPageSelectors**](../Model/SfvbPageSelectors.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getSfvbPageTranslations()`

```php
getSfvbPageTranslations($storefront_oid, $path, $language): \ultracart\v2\models\SfvbContentTranslationsResponse
```

Read a page's title, description and text attribute translations

For the title, the description and each text or HTML page attribute with a value (field is the word attribute, a colon and the attribute's name), the English and, per language enabled on the storefront (or the one asked for), what shoppers see (hand, machine, pending or none), what the admin's translation dialog shows, and whether a hand translation is there, which a batch never overwrites.  hash_sha256 is the If-Match for a change.  A page attribute's translation shows only where the template renders it with getAttributeI18N.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **path** | **string**|  | [optional]
 **language** | **string**|  | [optional]

### Return type

[**\ultracart\v2\models\SfvbContentTranslationsResponse**](../Model/SfvbContentTranslationsResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getSfvbPostcardTracking()`

```php
getSfvbPostcardTracking($storefront_oid, $postcard_uuid, $page, $page_size, $show_customer_data): \ultracart\v2\models\SfvbPostcardTrackingResponse
```

Read one page of the cards mailed for a postcard

Every printed card mailed for the postcard, newest first, with its status, cost, dates and the order it converted to.  Recipients are masked (the name an initial, the street lines hidden, city, state and postal code kept) and the vendor's status text is left out, unless show_customer_data is true, which needs the sfvb_publish scope and is logged.  The return address is the merchant's own.  Read only.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **postcard_uuid** | **string**|  |
 **page** | **int**| The page, from 1 | [optional]
 **page_size** | **int**| Cards per page, 1 to 100 (default 50) | [optional]
 **show_customer_data** | **bool**| True to return the recipients&#39; real names and street addresses | [optional]

### Return type

[**\ultracart\v2\models\SfvbPostcardTrackingResponse**](../Model/SfvbPostcardTrackingResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getSfvbPreviewUrl()`

```php
getSfvbPreviewUrl($storefront_oid, $preview_session_id, $path): \ultracart\v2\models\SfvbPreviewUrlResponse
```

URL that renders a preview session

Refuses a session that does not exist, so a URL you receive is for a session that was really there.  expires_in_seconds is the time actually remaining, not the configured lifetime.  Needs a token that resolves to a user, because a preview session belongs to the person who created it.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **preview_session_id** | **string**|  |
 **path** | **string**|  | [optional]

### Return type

[**\ultracart\v2\models\SfvbPreviewUrlResponse**](../Model/SfvbPreviewUrlResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getSfvbRecording()`

```php
getSfvbRecording($storefront_oid, $screen_recording_uuid): \ultracart\v2\models\SfvbRecordingResponse
```

Get a screen recording

One recorded visitor session and its page views, with each page view's named events such as rage clicks, script errors and checkout errors, but without the replay data.  Fetch a page view's replay events separately.  Find recordings to look at from the heatmaps or the analytics warehouse.  The visitor's email, IP address and visitor id are not returned, nor what they typed into form fields.  Reading a recording does not mark it watched.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **screen_recording_uuid** | **string**|  |

### Return type

[**\ultracart\v2\models\SfvbRecordingResponse**](../Model/SfvbRecordingResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getSfvbRecordingPageViewEvents()`

```php
getSfvbRecordingPageViewEvents($storefront_oid, $screen_recording_uuid, $screen_recording_page_view_uuid): \ultracart\v2\models\SfvbRecordingEventsResponse
```

Get one recorded page view's replay events

The rrweb events for one page view, as a JSON array in a string, for replaying on the caller's own machine.  Card fields are masked by the recorder, but other text the visitor typed can appear.  Limited per account to 30 page views a minute, 300 an hour and 1000 a day.  Reading the events does not mark the recording watched.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **screen_recording_uuid** | **string**|  |
 **screen_recording_page_view_uuid** | **string**|  |

### Return type

[**\ultracart\v2\models\SfvbRecordingEventsResponse**](../Model/SfvbRecordingEventsResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getSfvbRecordingSettings()`

```php
getSfvbRecordingSettings($storefront_oid): \ultracart\v2\models\SfvbRecordingSettingsResponse
```

Get the storefront's screen recording settings

Whether real shoppers' sessions on this storefront are being recorded, what recording costs per 1,000 sessions after the 14 day free trial, how long recordings are kept, and how many sessions were recorded in the current and last billing periods.  Recording only collects from the moment it is turned on, so when it is on but was turned on recently, check the analytics warehouse for rows before reporting that there is no data.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |

### Return type

[**\ultracart\v2\models\SfvbRecordingSettingsResponse**](../Model/SfvbRecordingSettingsResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getSfvbRedirect()`

```php
getSfvbRedirect($storefront_oid, $redirect_id): \ultracart\v2\models\SfvbRedirect
```

Read one redirect rule

One rule, with the hash_sha256 to send as If-Match when updating or deleting it.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **redirect_id** | **int**|  |

### Return type

[**\ultracart\v2\models\SfvbRedirect**](../Model/SfvbRedirect.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getSfvbRedirects()`

```php
getSfvbRedirects($storefront_oid, $q, $type, $status): \ultracart\v2\models\SfvbRedirectsResponse
```

List the storefront's redirect rules

Every redirect rule, exact and pattern.  Filter with q (searches source, target and note), type (exact or pattern) and status (301, 302 or rewrite).  count and limit say how close the storefront is to its rule limit.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **q** | **string**|  | [optional]
 **type** | **string**|  | [optional]
 **status** | **string**|  | [optional]

### Return type

[**\ultracart\v2\models\SfvbRedirectsResponse**](../Model/SfvbRedirectsResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getSfvbSearchFacets()`

```php
getSfvbSearchFacets($storefront_oid): \ultracart\v2\models\SfvbSearchFacetsResponse
```

Read the storefront's faceted search configuration

Every facet the storefront can offer shoppers - the standard ones and one per item attribute on the storefront - with its heading and whether it is on, in the fixed order shoppers see them, and the Cost facet's price breaks.  The same settings as the store admin's Faceted Search Results.  Send hash_sha256 as If-Match to change them.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |

### Return type

[**\ultracart\v2\models\SfvbSearchFacetsResponse**](../Model/SfvbSearchFacetsResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getSfvbSecretKinds()`

```php
getSfvbSecretKinds(): \ultracart\v2\models\SfvbSecretKindsResponse
```

List the secrets this server collects

The kinds of secret value, with what each looks like, and the secret fields (sinks) a handle can be written to.  Request a handle for a sink with POST secrets.


### Example


(No example for this operation).


### Parameters

This endpoint does not need any parameter.

### Return type

[**\ultracart\v2\models\SfvbSecretKindsResponse**](../Model/SfvbSecretKindsResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getSfvbSecretRequest()`

```php
getSfvbSecretRequest($request_id): \ultracart\v2\models\SfvbSecretRequest
```

Read one secret request

Poll this every interval_seconds after making a request.  status is pending until a person enters the values, then fulfilled, and expired if nobody does within 24 hours.  handles lists each handle with its own status, and a fingerprint (the last few characters as a mask shows them) once its value is entered.  Never a value.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **request_id** | **string**|  |

### Return type

[**\ultracart\v2\models\SfvbSecretRequest**](../Model/SfvbSecretRequest.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getSfvbSecretRequests()`

```php
getSfvbSecretRequests(): \ultracart\v2\models\SfvbSecretRequestsResponse
```

List this sign-in's secret requests

Requests made with this sign-in in the last 24 hours, newest first, at most 50, without their handles.  Read one request for its handles.


### Example


(No example for this operation).


### Parameters

This endpoint does not need any parameter.

### Return type

[**\ultracart\v2\models\SfvbSecretRequestsResponse**](../Model/SfvbSecretRequestsResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getSfvbSequence()`

```php
getSfvbSequence($storefront_oid, $sequence_uuid, $waiting): \ultracart\v2\models\SfvbSequence
```

Get a campaign's or flow's steps as a tree

The communication sequence named by a campaign's or flow's communication_sequence_uuid, with its steps from the start in order.  Only condition, split and InboxGeek steps branch, and each holds its two sides in branches.  Each step has its type, the admin's label, its settings (a webhook's header and parameter values masked), its audience filter, the emails, postcard, lists or items it names, and the hash_sha256 to send as If-Match when changing it.  waiting adds how many customers are waiting on each step now.  Read only.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **sequence_uuid** | **string**|  |
 **waiting** | **bool**| Include how many customers are waiting on each step | [optional]

### Return type

[**\ultracart\v2\models\SfvbSequence**](../Model/SfvbSequence.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getSfvbSequenceStepDispatchLogs()`

```php
getSfvbSequenceStepDispatchLogs($storefront_oid, $sequence_uuid, $step_uuid, $since, $limit, $offset): \ultracart\v2\models\SfvbStepDispatchLogsResponse
```

Read a flow or campaign step's dispatch log and counts

Why customers were sent, skipped or ended at this step, newest first, as the admin's Dispatch Logs screen shows it, with the step's counts.  An email step's counts are its email's; any other step's are its own over 90 days.  Email addresses and phone numbers in the text are masked.  since is 15m, 2h or 7d, or an ISO-8601 time, default 7d; entries are kept 90 days.  limit is 1 to 200, default 50; send next_offset as offset for the next page.  Read only.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **sequence_uuid** | **string**|  |
 **step_uuid** | **string**|  |
 **since** | **string**|  | [optional]
 **limit** | **int**|  | [optional]
 **offset** | **int**|  | [optional]

### Return type

[**\ultracart\v2\models\SfvbStepDispatchLogsResponse**](../Model/SfvbStepDispatchLogsResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getSfvbServerLog()`

```php
getSfvbServerLog($storefront_oid, $log_id, $min_level): \ultracart\v2\models\SfvbServerLogDetail
```

Get one storefront render log

One render's server log with its lines, each with a level, a category such as VELOCITY or FLOW, and the message.  log_id comes from the list, or from the X-UltraCart-Storefront-Log-Id header a page sends inside an SFVB preview session.  min_level is debug, info, warn or error, default debug.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **log_id** | **string**|  |
 **min_level** | **string**|  | [optional]

### Return type

[**\ultracart\v2\models\SfvbServerLogDetail**](../Model/SfvbServerLogDetail.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getSfvbSession()`

```php
getSfvbSession(): \ultracart\v2\models\SfvbWhoamiResponse
```

Who this token is

Returns the merchant, user, granted scopes and reachable storefronts for the calling token.  Declared for any scope so an application can always discover which account it is connected to.


### Example


(No example for this operation).


### Parameters

This endpoint does not need any parameter.

### Return type

[**\ultracart\v2\models\SfvbWhoamiResponse**](../Model/SfvbWhoamiResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getSfvbSiteAttributes()`

```php
getSfvbSiteAttributes($storefront_oid): \ultracart\v2\models\SfvbSiteAttributesResponse
```

Read a storefront's site attributes

The values the siteattribute element and $site.attr render.  These are not in any file or theme.  Attributes a template declares but nothing has set are included with the template's default, so the response describes what the templates can render rather than only what has been saved.  Credentials stored as site attributes are never included.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |

### Return type

[**\ultracart\v2\models\SfvbSiteAttributesResponse**](../Model/SfvbSiteAttributesResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getSfvbSiteSeo()`

```php
getSfvbSiteSeo($storefront_oid): \ultracart\v2\models\SfvbSiteSeo
```

Read a storefront's search engine settings

Canonical Links, Schema.org and Prevent Indexing as true or false, with the default meta description and keywords and the hash to send as If-Match on a change.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |

### Return type

[**\ultracart\v2\models\SfvbSiteSeo**](../Model/SfvbSiteSeo.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getSfvbSitemaps()`

```php
getSfvbSitemaps($storefront_oid): \ultracart\v2\models\SfvbSitemapsResponse
```

Read a storefront's sitemaps and robots.txt

The sitemaps the admin SEO Sitemaps screen lists, with their child files and build times, the Sitemap lines robots.txt serves, and whether Prevent Indexing is on.  Read only.  The files are rebuilt nightly, so a page change shows in them after the next build.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |

### Return type

[**\ultracart\v2\models\SfvbSitemapsResponse**](../Model/SfvbSitemapsResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getSfvbSmartAttribution()`

```php
getSfvbSmartAttribution($storefront_oid): \ultracart\v2\models\SfvbSmartAttribution
```

Read a storefront's Smart Attribution configuration

The mode, model, global credit split, lookback and platforms, the platforms detected from the tracking integrations that are not configured yet, and the hash_sha256 a change or delete sends back as If-Match.  When configured is false the values are the defaults an enable would save.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |

### Return type

[**\ultracart\v2\models\SfvbSmartAttribution**](../Model/SfvbSmartAttribution.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getSfvbTestOrders()`

```php
getSfvbTestOrders($storefront_oid, $limit, $digital_items, $auto_order): \ultracart\v2\models\SfvbTestOrdersResponse
```

List recent test orders

Test orders on this account only, newest first, with no customer details, so an agent can render the order pages (receipt, order tracking, digital downloads, auto order pages) with one.  Use an order_id as a render's context_order_id; a real customer's order is refused there.  The last 7 days are searched, widening to 30 and then 90 until enough are found.  digital_items and auto_order keep only orders with downloads or an auto order.  limit is 1 to 25, default 10.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **limit** | **int**|  | [optional]
 **digital_items** | **bool**|  | [optional]
 **auto_order** | **bool**|  | [optional]

### Return type

[**\ultracart\v2\models\SfvbTestOrdersResponse**](../Model/SfvbTestOrdersResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getSfvbTheme()`

```php
getSfvbTheme($storefront_oid, $theme_oid): \ultracart\v2\models\SfvbTheme
```

Get a theme


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **theme_oid** | **int**|  |

### Return type

[**\ultracart\v2\models\SfvbTheme**](../Model/SfvbTheme.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getSfvbThemeAttributes()`

```php
getSfvbThemeAttributes($storefront_oid, $theme_oid): \ultracart\v2\models\SfvbThemeAttributesResponse
```

Read a theme's colors, fonts and settings

The values theme.css and the compiled containers resolve at render time.  These do NOT live in any file.  settings.json contains a palette and looks like the answer, but it is the theme's factory template - it supplies defaults for slots that have never been set and is ignored for slots that have, so editing it will not change a color and reading it will not tell you the current one.  Slots a template declares but nothing has ever set are included here, carrying the default they will render with, so the response describes the whole theme rather than the rows that happen to exist.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **theme_oid** | **int**|  |

### Return type

[**\ultracart\v2\models\SfvbThemeAttributesResponse**](../Model/SfvbThemeAttributesResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getSfvbThemeJob()`

```php
getSfvbThemeJob($storefront_oid, $job_id): \ultracart\v2\models\SfvbThemeJobResponse
```

Status of an asynchronous theme job

Poll until complete is true, then check success.  A successful job reports the new theme as theme_oid.  After a duplicate with upgrade_to_version, success also means the copy reached that version, and merge_conflicts lists the copy's files that still need resolving - read fresh on every poll.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **job_id** | **int**|  |

### Return type

[**\ultracart\v2\models\SfvbThemeJobResponse**](../Model/SfvbThemeJobResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getSfvbThemeUpgradeCheck()`

```php
getSfvbThemeUpgradeCheck($storefront_oid, $theme_oid, $version): \ultracart\v2\models\SfvbThemeUpgradeCheckResponse
```

Check what upgrading a theme would do

The same dry run the admin shows before an upgrade, and nothing is changed.  Lists the newer versions this account may use, and for one of them (version, or the newest when omitted) which customized files the upgrade would merge cleanly, leave with merge conflicts, or overwrite, plus the change log.  Use it before duplicateSfvbTheme with upgrade_to_version.  When no upgrade is possible the response says why in reason with can_duplicate_and_upgrade false.  A version that was asked for and is not available is refused with sfvb.theme_upgrade_unavailable.  Limited to 10 a minute and 100 an hour per account.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **theme_oid** | **int**|  |
 **version** | **string**|  | [optional]

### Return type

[**\ultracart\v2\models\SfvbThemeUpgradeCheckResponse**](../Model/SfvbThemeUpgradeCheckResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getSfvbTrackingCheckPlan()`

```php
getSfvbTrackingCheckPlan($storefront_oid, $path, $event, $order_id, $consent, $region): \ultracart\v2\models\SfvbTrackingCheckPlan
```

Plan a browser check of a storefront's tracking

What each tracking provider should load on one page, for page_view or a test order's purchase, under a consent state and region, with the requests and calls to look for and the ones that must not appear.  Built from the same rules the storefront's tracking templates follow, never by running them, so nothing is sent to any provider.  Includes the hosts the storefront's custom and affiliate network HTML loads, the sends made from UltraCart servers, and a snippet that collects what the browser saw.  Grade the results locally; they are never sent here.  With neither consent nor region, every provider is listed with the gate that holds it back.  A purchase needs a test order on this account.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **path** | **string**| A storefront page path, such as / or /checkout/receipt.html, with an optional query |
 **event** | **string**| page_view (the default) or purchase | [optional]
 **order_id** | **string**| For purchase, a test order on this account | [optional]
 **consent** | **string**| none, all, or a comma list of statistics, preferences and marketing | [optional]
 **region** | **string**| Where the browser is.  eea, non-us or other | [optional]

### Return type

[**\ultracart\v2\models\SfvbTrackingCheckPlan**](../Model/SfvbTrackingCheckPlan.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getSfvbTrackingHtml()`

```php
getSfvbTrackingHtml($storefront_oid, $slot): \ultracart\v2\models\SfvbTrackingHtml
```

Read one custom tracking HTML slot

The HTML with its Velocity tokens as stored, and the hash_sha256 a write sends back as If-Match.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **slot** | **string**| tracking or conversion |

### Return type

[**\ultracart\v2\models\SfvbTrackingHtml**](../Model/SfvbTrackingHtml.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getSfvbTrackingHtmlSlots()`

```php
getSfvbTrackingHtmlSlots($storefront_oid): \ultracart\v2\models\SfvbTrackingHtmlResponse
```

List a storefront's custom tracking HTML slots

tracking (every page but the receipt) and conversion (the receipt only), each with its size and hash_sha256.  Read one slot for its content.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |

### Return type

[**\ultracart\v2\models\SfvbTrackingHtmlResponse**](../Model/SfvbTrackingHtmlResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getSfvbTrackingProvider()`

```php
getSfvbTrackingProvider($storefront_oid, $provider): \ultracart\v2\models\SfvbTrackingProvider
```

Read one tracking provider

The provider as the list shows it, with the hash_sha256 a change or clear sends back as If-Match.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **provider** | **string**|  |

### Return type

[**\ultracart\v2\models\SfvbTrackingProvider**](../Model/SfvbTrackingProvider.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getSfvbTrackingProviders()`

```php
getSfvbTrackingProviders($storefront_oid, $configured): \ultracart\v2\models\SfvbTrackingProvidersResponse
```

List a storefront's tracking providers

Every provider on the admin's Google and Other tabs, with each field's type and value, its consent gate, events, OAuth connection state and hash_sha256.  A secret's value is never returned, only whether one is set, its mask and the sink to request a handle for.  configured=true lists only the providers that are on.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **configured** | **bool**|  | [optional]

### Return type

[**\ultracart\v2\models\SfvbTrackingProvidersResponse**](../Model/SfvbTrackingProvidersResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getSfvbTrackingSettings()`

```php
getSfvbTrackingSettings($storefront_oid): \ultracart\v2\models\SfvbTrackingSettingsResponse
```

Read a storefront's privacy rules and advanced conversion settings

The five privacy rules (which shoppers each applies to) and the advanced conversion settings, each section with the hash_sha256 a write sends back as If-Match.  The order hash secret key is shared by every storefront on the account and is reported only as set or not.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |

### Return type

[**\ultracart\v2\models\SfvbTrackingSettingsResponse**](../Model/SfvbTrackingSettingsResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getSfvbTransactionalEmail()`

```php
getSfvbTransactionalEmail($storefront_oid, $file_name): \ultracart\v2\models\SfvbTransactionalEmailResponse
```

Read a transactional email's subject, delivery options, sender and text message

file_name is the template file from the transactional email list, such as receipt_html.vm, or its display name.  The sender is shared by every storefront on the same screen branding theme (sender_shared_with); a sender that sends through the merchant's own mail server shows smtp true and never its credentials.  sms, left out for an email that can't send one, is its text message, with enabled, phone_number, content (the stock message while none is saved, content_is_stock), the tokens it can use and max_length.  hash_sha256 is the If-Match for an update.  The template itself is a theme file.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **file_name** | **string**|  |

### Return type

[**\ultracart\v2\models\SfvbTransactionalEmailResponse**](../Model/SfvbTransactionalEmailResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getSfvbTransactionalEmails()`

```php
getSfvbTransactionalEmails($storefront_oid): \ultracart\v2\models\SfvbTransactionalEmailsResponse
```

List the transactional emails a storefront sends

The order, shipment, auto order and other transactional emails this storefront sends, with their template files and the body container a draft replaces.  Forgot password and chat verification are not listed, because they have no preview.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |

### Return type

[**\ultracart\v2\models\SfvbTransactionalEmailsResponse**](../Model/SfvbTransactionalEmailsResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getSfvbUpsellOffer()`

```php
getSfvbUpsellOffer($storefront_oid, $upsell_offer_oid, $stats, $stats_start, $stats_end, $stats_weekdays): \ultracart\v2\models\SfvbUpsellOffer
```

Get an upsell offer

The whole offer, with the hash an update sends back in If-Match, which upsell items are out of stock now, and whether loyalty, TowerData and Everflow are set up.  Stats as on the path list.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **upsell_offer_oid** | **int**|  |
 **stats** | **bool**| Include stats | [optional]
 **stats_start** | **string**| Stats window start, YYYY-MM-DD | [optional]
 **stats_end** | **string**| Stats window end, YYYY-MM-DD | [optional]
 **stats_weekdays** | **string**| Only these weekdays, comma separated mon to sun | [optional]

### Return type

[**\ultracart\v2\models\SfvbUpsellOffer**](../Model/SfvbUpsellOffer.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getSfvbUpsellPath()`

```php
getSfvbUpsellPath($storefront_oid, $upsell_path_oid, $stats, $stats_start, $stats_end, $stats_weekdays): \ultracart\v2\models\SfvbUpsellPath
```

Get an upsell path

The whole path, with the hash an update sends back in If-Match.  Stats as on the list.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **upsell_path_oid** | **int**|  |
 **stats** | **bool**| Include stats | [optional]
 **stats_start** | **string**| Stats window start, YYYY-MM-DD | [optional]
 **stats_end** | **string**| Stats window end, YYYY-MM-DD | [optional]
 **stats_weekdays** | **string**| Only these weekdays, comma separated mon to sun | [optional]

### Return type

[**\ultracart\v2\models\SfvbUpsellPath**](../Model/SfvbUpsellPath.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getSfvbUtmShortcode()`

```php
getSfvbUtmShortcode($storefront_oid, $shortcode_oid): \ultracart\v2\models\SfvbUtmShortcode
```

Read one UTM shortcode

The shortcode with the hash_sha256 an update or delete sends back as If-Match.  A deleted shortcode is 404.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **shortcode_oid** | **int**|  |

### Return type

[**\ultracart\v2\models\SfvbUtmShortcode**](../Model/SfvbUtmShortcode.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getSfvbUtmShortcodes()`

```php
getSfvbUtmShortcodes($storefront_oid, $q): \ultracart\v2\models\SfvbUtmShortcodesResponse
```

List a storefront's UTM shortcodes

Every live shortcode, sorted by code, each with its hash_sha256.  q matches the code or the description, ignoring case.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **q** | **string**|  | [optional]

### Return type

[**\ultracart\v2\models\SfvbUtmShortcodesResponse**](../Model/SfvbUtmShortcodesResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getSfvbVersion()`

```php
getSfvbVersion(): \ultracart\v2\models\SfvbVersionResponse
```

Compiler version for this merchant

The visual builder release channel is per merchant, so a CLI holding cached schema or element data should compare against this to know when it has gone stale.


### Example


(No example for this operation).


### Parameters

This endpoint does not need any parameter.

### Return type

[**\ultracart\v2\models\SfvbVersionResponse**](../Model/SfvbVersionResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `ignoreSfvbNotFoundEntry()`

```php
ignoreSfvbNotFoundEntry($storefront_oid, $not_found_id): \ultracart\v2\models\SfvbNotFoundEntry
```

Ignore a 404 path

Hides one path from the list and stops counting its hits, for example scanner noise.  Reversible.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **not_found_id** | **string**|  |

### Return type

[**\ultracart\v2\models\SfvbNotFoundEntry**](../Model/SfvbNotFoundEntry.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `importSfvbCommsProviderLists()`

```php
importSfvbCommsProviderLists($storefront_oid, $provider_import_request, $approval_id): \ultracart\v2\models\SfvbCommsProviderImportResponse
```

Import lists from another email provider

Each list becomes a new list of the same name on this storefront and every member is subscribed, in the background; the signed-in user is emailed when it finishes.  Needs the account to be allowed to import, sfvb_publish, and an approved comms_list.import request for exactly these lists.  At most 20 lists.  dry_run checks the provider and the list ids and names what would be created, without importing or using an approval.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **provider_import_request** | [**\ultracart\v2\models\SfvbCommsProviderImportRequest**](../Model/SfvbCommsProviderImportRequest.md)| The provider and lists to import |
 **approval_id** | **string**| The approval_id of an approved comms_list.import request for exactly these lists.  See POST /sfvb/approvals. | [optional]

### Return type

[**\ultracart\v2\models\SfvbCommsProviderImportResponse**](../Model/SfvbCommsProviderImportResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `importSfvbRedirects()`

```php
importSfvbRedirects($storefront_oid, $redirect_import_request): \ultracart\v2\models\SfvbRedirectImportResponse
```

Apply a reviewed redirect import

Applies exactly the rows of a dry run, given its plan_hash, in one transaction.  Refused with 412 when the rows or the storefront's rules changed since the dry run, and refused when any row has a blocking finding.  Always needs sfvb_publish.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **redirect_import_request** | [**\ultracart\v2\models\SfvbRedirectImportRequest**](../Model/SfvbRedirectImportRequest.md)| The request |

### Return type

[**\ultracart\v2\models\SfvbRedirectImportResponse**](../Model/SfvbRedirectImportResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: `application/json; charset=UTF-8`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `insertSfvbAffiliateNetwork()`

```php
insertSfvbAffiliateNetwork($storefront_oid, $affiliate_network_request, $approval_id): \ultracart\v2\models\SfvbAffiliateNetwork
```

Add an affiliate network

network_name, parameter_name and parameter_value are required; the rest start from the admin's defaults.  Internal affiliate oids must be the account's own.  Needs sfvb_publish.  A network with a conversion_pixel that a custom or server_to_server network will use needs an approved affiliate_network.change request for exactly this create (Approval-Id), which UltraCart reviews first.  dry_run says whether it needs one, without saving.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **affiliate_network_request** | [**\ultracart\v2\models\SfvbAffiliateNetworkRequest**](../Model/SfvbAffiliateNetworkRequest.md)| The network |
 **approval_id** | **string**| For a network with a conversion pixel it will use, the approval_id of an approved affiliate_network.change request for exactly this create.  See POST /sfvb/approvals. | [optional]

### Return type

[**\ultracart\v2\models\SfvbAffiliateNetwork**](../Model/SfvbAffiliateNetwork.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: `application/json; charset=UTF-8`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `insertSfvbApproval()`

```php
insertSfvbApproval($approval_request, $storefront_oid): \ultracart\v2\models\SfvbApproval
```

Request a human approval

Asks the person who signed in the CLI to approve one gated action on one exact target, or with delegate_email a colleague on the account who holds a permission covering the action.  Name the storefront with the storefront_oid query parameter.  The target is checked the way the action will check it, so nobody is asked to approve a call that would fail.  Show the person approval_url and user_code, poll GET approvals/{approval_id} every interval_seconds, and once it is approved repeat the gated call with the approval_id in the Approval-Id header.  Asking again for the same thing returns the pending request (200) rather than a new one (201).  A request lapses after 10 minutes.  Requires a token that resolves to a user, so use the device authorization flow.  For file.put_script and file.put_template send the file as content, or params.version for a revert; for tracking_html.put send the HTML as content and params.slot; for affiliate_network.change send affiliate_network.  These four start as reviewing while UltraCart's scanner and two AI models read the content, then become pending with the review attached, or refused.  Keep polling, and show approval_url only once it is pending.  Only the hash is kept, so the write must send the same content.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **approval_request** | [**\ultracart\v2\models\SfvbApprovalCreateRequest**](../Model/SfvbApprovalCreateRequest.md)| The request |
 **storefront_oid** | **int**| The storefront the action runs on.  Required for storefront actions, left out for account-wide ones. | [optional]

### Return type

[**\ultracart\v2\models\SfvbApproval**](../Model/SfvbApproval.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: `application/json; charset=UTF-8`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `insertSfvbBlogPost()`

```php
insertSfvbBlogPost($storefront_oid, $blog_post_request): \ultracart\v2\models\SfvbBlogPostDetail
```

Create a blog post

title and url_part are required.  The post is a draft unless visibility says otherwise, and anything but a draft needs sfvb_publish.  The body and excerpt are refused with sfvb.unsafe_html if they could run script, and a url_part another post uses is refused with a 409 and sfvb.blog_post_exists.  Assign the post to a page with pages/blog_posts/add, or let the page's selectors choose it.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **blog_post_request** | [**\ultracart\v2\models\SfvbBlogPostRequest**](../Model/SfvbBlogPostRequest.md)| The blog post to create |

### Return type

[**\ultracart\v2\models\SfvbBlogPostDetail**](../Model/SfvbBlogPostDetail.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: `application/json; charset=UTF-8`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `insertSfvbCodeLibraryEmail()`

```php
insertSfvbCodeLibraryEmail($storefront_oid, $code_library_email_create_request): \ultracart\v2\models\SfvbCodeLibraryEmailResponse
```

Save a reusable email to this account's code library

Saves a whole email (body, subject and preview text) as a code library email item that the admin's \"start from library\" picker and the step insert's library_item_oid can start a new email from (#2126).  No flow, campaign, sequence or step is made, and nothing sends.  The item is private to this account, never published or shared.  The body must pass the library content scanner and the email container rules.  Image files the body names by a path starting with / are carried with the item when they are PNG, JPEG or GIF and their contents are that image, up to 25 files, 5 MB each and 20 MB in all; any other file is listed in files_skipped with the reason.  Make a new uuid for each save.  Sending the same uuid again returns the item it saved, unchanged, with created false, so a retry after an uncertain response is safe.  Titles may repeat.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **code_library_email_create_request** | [**\ultracart\v2\models\SfvbCodeLibraryEmailCreateRequest**](../Model/SfvbCodeLibraryEmailCreateRequest.md)| The email to save, with the uuid that makes a retry safe |

### Return type

[**\ultracart\v2\models\SfvbCodeLibraryEmailResponse**](../Model/SfvbCodeLibraryEmailResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `insertSfvbCommsCampaignFolder()`

```php
insertSfvbCommsCampaignFolder($storefront_oid, $folder_write_request): \ultracart\v2\models\SfvbCommsSequenceFolderResponse
```

Create a campaign folder

A new, empty folder.  File a campaign in it by setting its folder_uuid.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **folder_write_request** | [**\ultracart\v2\models\SfvbCommsFolderWriteRequest**](../Model/SfvbCommsFolderWriteRequest.md)| The new folder&#39;s name |

### Return type

[**\ultracart\v2\models\SfvbCommsSequenceFolderResponse**](../Model/SfvbCommsSequenceFolderResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `insertSfvbCommsFlowFolder()`

```php
insertSfvbCommsFlowFolder($storefront_oid, $folder_write_request): \ultracart\v2\models\SfvbCommsSequenceFolderResponse
```

Create a flow folder

A new, empty folder.  File a flow in it by setting its folder_uuid.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **folder_write_request** | [**\ultracart\v2\models\SfvbCommsFolderWriteRequest**](../Model/SfvbCommsFolderWriteRequest.md)| The new folder&#39;s name |

### Return type

[**\ultracart\v2\models\SfvbCommsSequenceFolderResponse**](../Model/SfvbCommsSequenceFolderResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `insertSfvbCommsFolder()`

```php
insertSfvbCommsFolder($storefront_oid, $folder_write_request): \ultracart\v2\models\SfvbCommsFolderResponse
```

Create a list and segment folder

A new, empty folder.  File a list or segment in it by setting its folder_uuid.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **folder_write_request** | [**\ultracart\v2\models\SfvbCommsFolderWriteRequest**](../Model/SfvbCommsFolderWriteRequest.md)| The new folder&#39;s name |

### Return type

[**\ultracart\v2\models\SfvbCommsFolderResponse**](../Model/SfvbCommsFolderResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `insertSfvbCommsList()`

```php
insertSfvbCommsList($storefront_oid, $list_write_request): \ultracart\v2\models\SfvbCommsListResponse
```

Create an email list

A new, empty list with the name, folder and public settings given.  public_description is plain text, since subscribers see it on the email preferences page.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **list_write_request** | [**\ultracart\v2\models\SfvbCommsListWriteRequest**](../Model/SfvbCommsListWriteRequest.md)| The new list&#39;s name, folder and public settings |

### Return type

[**\ultracart\v2\models\SfvbCommsListResponse**](../Model/SfvbCommsListResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `insertSfvbCommsSegment()`

```php
insertSfvbCommsSegment($storefront_oid, $segment_write_request): \ultracart\v2\models\SfvbCommsSegmentResponse
```

Create a segment

A new segment with the name, rule and folder given.  The rule needs at least one group, each with at least one function of a rule type the segment rebuild knows, and any list or segment it names must be on this storefront.  The segment starts empty and rebuilds in the background; member_count is out of date until rebuild_required is false.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **segment_write_request** | [**\ultracart\v2\models\SfvbCommsSegmentWriteRequest**](../Model/SfvbCommsSegmentWriteRequest.md)| The new segment&#39;s name, rule and folder |

### Return type

[**\ultracart\v2\models\SfvbCommsSegmentResponse**](../Model/SfvbCommsSegmentResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `insertSfvbCommsSendingDomain()`

```php
insertSfvbCommsSendingDomain($sending_domain): \ultracart\v2\models\SfvbCommsSendingDomain
```

Add a sending domain

Adds a domain to send email from.  An amazon domain starts verification with Amazon SES and returns the DNS records to publish; the person signed in also gets them by email.  A mailgun domain needs mailgun_api_key as a secret handle made for the domain (POST secrets, sink mailgun.domain.api_key), never the key itself.  UltraCart sets up its webhooks on the Mailgun domain with the key; if Mailgun refuses, nothing is saved and the handle is given back unused.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **sending_domain** | [**\ultracart\v2\models\SfvbCommsSendingDomain**](../Model/SfvbCommsSendingDomain.md)| The sending domain |

### Return type

[**\ultracart\v2\models\SfvbCommsSendingDomain**](../Model/SfvbCommsSendingDomain.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: `application/json; charset=UTF-8`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `insertSfvbCommsTwilioAccount()`

```php
insertSfvbCommsTwilioAccount($twilio_account): \ultracart\v2\models\SfvbCommsTwilioAccountResponse
```

Connect the Twilio account

Connects the account's Twilio account with account_sid and auth_token.  Send auth_token as a secret handle made for that account SID (POST secrets, sink twilio.account.auth_token), never the token itself.  UltraCart checks the token with Twilio, then makes its API key, TwiML apps and voice encryption key on the account, as the admin does.  If Twilio refuses, nothing is saved and the handle is given back unused.  An account has at most one Twilio account, so this is refused when one exists; update it instead.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **twilio_account** | [**\ultracart\v2\models\SfvbCommsTwilioAccount**](../Model/SfvbCommsTwilioAccount.md)| The Twilio account |

### Return type

[**\ultracart\v2\models\SfvbCommsTwilioAccountResponse**](../Model/SfvbCommsTwilioAccountResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: `application/json; charset=UTF-8`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `insertSfvbCoupon()`

```php
insertSfvbCoupon($coupon_write, $approval_id): \ultracart\v2\models\SfvbCouponResponse
```

Create a coupon

Creates a coupon from the coupon REST API's shape, with that API's checks, and every item id must name an item exactly as stored, case included.  Shoppers can use it at once, within its dates.  Needs Edit Users or Manage Marketing on the UltraCart user, and an approved coupon.create request for exactly this body in the Approval-Id header.  The change is recorded in the coupon's history.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **coupon_write** | [**\ultracart\v2\models\SfvbCouponWrite**](../Model/SfvbCouponWrite.md)| The coupon |
 **approval_id** | **string**| The approval_id of an approved coupon.create request for exactly this coupon.  Required.  See POST /sfvb/approvals. | [optional]

### Return type

[**\ultracart\v2\models\SfvbCouponResponse**](../Model/SfvbCouponResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: `application/json; charset=UTF-8`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `insertSfvbDocsGap()`

```php
insertSfvbDocsGap($docs_gap_report, $storefront_oid): \ultracart\v2\models\SfvbDocsGap
```

Send UltraCart a documentation-gap report

Reports a place where docs.ultracart.com is wrong or missing, for UltraCart staff to triage.  Send the report uc-storefront docs gap review checked, in this form.  Optionally name the storefront the agent was working on with storefront_oid.  The server checks the report again and refuses one that holds a credential or an email address (an ultracart.com address may stay), without keeping it.  Sending the same report again returns the earlier report_id with 200 and duplicate true rather than a second report.  An account may send 20 reports a UTC day.  Requires a token that resolves to a user, so use the device authorization flow.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **docs_gap_report** | [**\ultracart\v2\models\SfvbDocsGapReport**](../Model/SfvbDocsGapReport.md)| The report |
 **storefront_oid** | **int**| The storefront the agent was working on, recorded for context.  Leave it out when none applies. | [optional]

### Return type

[**\ultracart\v2\models\SfvbDocsGap**](../Model/SfvbDocsGap.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: `application/json; charset=UTF-8`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `insertSfvbItemChild()`

```php
insertSfvbItemChild($storefront_oid, $item_child_request): \ultracart\v2\models\SfvbItemChildCreateResponse
```

Create a child item for a parent's variations

Creates a new item copying the parent's description, cost, weight, dimensions and item folder, so it can be assigned to a combination with the variations update.  It is not assigned here and nothing else is copied.  merchant_item_id may use letters, digits, dot, underscore and dash, at most 20 characters; an id already on the account is 409 sfvb.item_exists.  Needs sfvb_publish when items are live.  dry_run checks without creating.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **item_child_request** | [**\ultracart\v2\models\SfvbItemChildCreateRequest**](../Model/SfvbItemChildCreateRequest.md)| The child to create |

### Return type

[**\ultracart\v2\models\SfvbItemChildCreateResponse**](../Model/SfvbItemChildCreateResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: `application/json; charset=UTF-8`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `insertSfvbLocation()`

```php
insertSfvbLocation($approval_id)
```

Add the caller's address to this StoreFront CLI sign-in

Spends an approved cli.location approval, named in the Approval-Id header, from the address it was asked for.  From then on the sign-in may be used from that address until it ends.  An approval asked for from another address is refused with sfvb.approval_mismatch.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **approval_id** | **string**| The approval_id of an approved cli.location request asked for from this address.  See POST /sfvb/location/approval. | [optional]

### Return type

void (empty response body)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `insertSfvbLocationApproval()`

```php
insertSfvbLocationApproval(): \ultracart\v2\models\SfvbApproval
```

Ask to use this StoreFront CLI sign-in from the caller's address

For a StoreFront CLI sign-in refused with sfvb.location_approval_required.  Asks the person who signed in to approve the address this call comes from (a cli.location approval).  Show them approval_url and user_code, poll GET approvals/{approval_id}, and once it is approved call POST location from the same address with the approval_id in the Approval-Id header.  Asking again returns the pending request (200).  The person is also emailed, so a request they didn't expect warns them.


### Example


(No example for this operation).


### Parameters

This endpoint does not need any parameter.

### Return type

[**\ultracart\v2\models\SfvbApproval**](../Model/SfvbApproval.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `insertSfvbPage()`

```php
insertSfvbPage($storefront_oid, $page_create_request, $dry_run): \ultracart\v2\models\SfvbPageResponse
```

Create a page

Creates the page and its folder, the way the store admin's add page does.  The parent page must already exist, and the last part of the path may only contain letters, digits, hyphens and underscores - it is refused, not cleaned.  A path that already has a page is refused with a 409 and the code sfvb.page_exists.  Without a group_template the page inherits its parent's templates, or catalog_group.vm directly under the root.  Set attributes and images afterwards with the page attribute and image endpoints, and push the body to the page folder.  Always needs because the page is live as soon as it exists.  Deleting, moving and renaming pages stay in the store admin.  dry_run runs every check and returns the page that would be created with a 200, without creating it.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **page_create_request** | [**\ultracart\v2\models\SfvbPageCreateRequest**](../Model/SfvbPageCreateRequest.md)| The page to create |
 **dry_run** | **bool**|  | [optional]

### Return type

[**\ultracart\v2\models\SfvbPageResponse**](../Model/SfvbPageResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: `application/json; charset=UTF-8`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `insertSfvbRedirect()`

```php
insertSfvbRedirect($storefront_oid, $redirect_request): \ultracart\v2\models\SfvbRedirectResponse
```

Create a 301 redirect rule

Creates one permanent (301) redirect, live for shoppers at once.  Refused for a loop, a chain longer than the storefront follows, a duplicate source, a target that is missing or on another site, a system path, a live page (unless over_live_page) and a full storefront.  A chain is allowed with a warning naming the final target.  Always needs sfvb_publish.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **redirect_request** | [**\ultracart\v2\models\SfvbRedirectRequest**](../Model/SfvbRedirectRequest.md)| The request |

### Return type

[**\ultracart\v2\models\SfvbRedirectResponse**](../Model/SfvbRedirectResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: `application/json; charset=UTF-8`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `insertSfvbSecretRequest()`

```php
insertSfvbSecretRequest($secret_request): \ultracart\v2\models\SfvbSecretRequest
```

Ask a person to enter secret values

Never ask for a credential in the conversation.  This makes a handle for each sink (and each key, for a bulk request) at once, pending until a person enters the values on request_url.  Show the person request_url and user_code and never open or fill in the page yourself.  Poll GET secrets/{request_id} every interval_seconds until status is fulfilled, then send each handle in its secret field.  The server writes the value in its place.  A handle works only for this sign-in, its sink and its target, for ttl_seconds and uses writes.  A request lapses after 24 hours, and shares the five pending requests a sign-in has with approvals.  Asking again for the same thing returns the pending request (200) rather than a new one (201).  Requires a token that resolves to a user, so use the device authorization flow.  A secret request is never an approval.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **secret_request** | [**\ultracart\v2\models\SfvbSecretRequestCreate**](../Model/SfvbSecretRequestCreate.md)| The request |

### Return type

[**\ultracart\v2\models\SfvbSecretRequest**](../Model/SfvbSecretRequest.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: `application/json; charset=UTF-8`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `insertSfvbSequenceStep()`

```php
insertSfvbSequenceStep($storefront_oid, $sequence_uuid, $if_match, $sequence_step_create_request): \ultracart\v2\models\SfvbSequenceStepCreateResponse
```

Add an email step, with its new email, a wait step, a postcard step, with its new postcard, or a split or condition step

type email (the default) creates a new email with the subject and preview text and adds the email step that sends it, together, so a failure leaves neither.  The email has no body yet, and gets the content review flags the admin gives a new email here.  With library_item_oid the email starts from a code library email item instead (listSfvbCodeLibraryEmails): its body with new element ids, and its subject and preview text where the request gives none.  The item must be this account's own, shared with it, or published, approved by UltraCart and free; it must pass the library content scanner and the email container rules, and executable elements need acknowledge_executable true.  Its PNG, JPEG and GIF image files are copied into the storefront first, never over an existing file; any other file is skipped and listed.  type wait adds a wait step with config_json as its settings: delay_duration and delay_duration_unit (minutes, hours, days, weeks or months), or a delay_until option; a wait that would pass customers on at once is refused.  type post_card creates a new postcard with the admin's default front and back and adds the postcard step that mails it, together; the step starts disabled, so nothing is printed or mailed until it is turned on with set-config, and the response names the front and back containers.  type split or condition (#2017) adds the step with its two sides, as the admin's editor adds one: the left or yes side starts with a continue step (customers there carry on after it) and the right or no side with an end step (customers there leave the sequence).  config_json overrides the admin's default settings (a split's percentage_left, 0.01 to 0.99); a condition needs its rule in filter_profile_equation_json, checked as a segment's rule is.  Any goes right after after_step_uuid, or first on one side of a condition, split or inboxgeek step (branch_step_uuid with side).  Send that step's hash_sha256 as If-Match.  A sequence with no steps yet takes neither place and If-Match *, and gets begin and end steps around the new step, as the admin's editor adds them.  A sequence whose campaign or flow is live needs sfvb_publish.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **sequence_uuid** | **string**|  |
 **if_match** | **string**| The hash_sha256 of the step it goes after, or of the branching step, or * for the first step of a sequence with no steps.  Required; 428 when absent, 412 when stale. |
 **sequence_step_create_request** | [**\ultracart\v2\models\SfvbSequenceStepCreateRequest**](../Model/SfvbSequenceStepCreateRequest.md)| Where the step goes, and the new email&#39;s subject and preview text or code library item, the wait&#39;s config_json, or the postcard step&#39;s name |

### Return type

[**\ultracart\v2\models\SfvbSequenceStepCreateResponse**](../Model/SfvbSequenceStepCreateResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `insertSfvbUpsellOffer()`

```php
insertSfvbUpsellOffer($storefront_oid, $upsell_offer): \ultracart\v2\models\SfvbUpsellOffer
```

Create an upsell offer

Every item it names must exist, and every shipping method, payment method and loyalty tier must be one the merchant has.  Put it on a path with a path update to have it shown.  It must be created with active false, and switched on with the enable call, which needs approval.  upsell_item_id_javascript or offsite_content_url needs sfvb_publish.  Its page content is its container, written with the container endpoints and owner type upsell.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **upsell_offer** | [**\ultracart\v2\models\SfvbUpsellOffer**](../Model/SfvbUpsellOffer.md)| The offer to create |

### Return type

[**\ultracart\v2\models\SfvbUpsellOffer**](../Model/SfvbUpsellOffer.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: `application/json; charset=UTF-8`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `insertSfvbUpsellPath()`

```php
insertSfvbUpsellPath($storefront_oid, $upsell_path): \ultracart\v2\models\SfvbUpsellPath
```

Create an upsell path

Placed last in path order.  Every offer a step names must be an offer of this storefront, and every item in the item logic must exist.  It must be created with active false, and switched on with the enable call, which needs approval.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **upsell_path** | [**\ultracart\v2\models\SfvbUpsellPath**](../Model/SfvbUpsellPath.md)| The path to create |

### Return type

[**\ultracart\v2\models\SfvbUpsellPath**](../Model/SfvbUpsellPath.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: `application/json; charset=UTF-8`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `insertSfvbUtmShortcode()`

```php
insertSfvbUtmShortcode($storefront_oid, $utm_shortcode_request): \ultracart\v2\models\SfvbUtmShortcode
```

Create a UTM shortcode

code is letters, digits, underscore and hyphen, 1 to 50 characters, and at least one UTM or ITM value is required.  A code another live shortcode has, ignoring case, is 409 sfvb.utm_shortcode_exists.  A code that is one of the account's affiliate short codes is 409 sfvb.utm_shortcode_affiliate_conflict, because the storefront checks those first and this one would never fire.  Up to 5,000 per storefront.  Needs sfvb_write only, because no link sent before it existed changes.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **utm_shortcode_request** | [**\ultracart\v2\models\SfvbUtmShortcodeRequest**](../Model/SfvbUtmShortcodeRequest.md)| The shortcode |

### Return type

[**\ultracart\v2\models\SfvbUtmShortcode**](../Model/SfvbUtmShortcode.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: `application/json; charset=UTF-8`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `installSfvbLibraryEntry()`

```php
installSfvbLibraryEntry($storefront_oid, $library_oid, $install_request): \ultracart\v2\models\SfvbLibraryInstallReceipt
```

Install a library entry into a storefront

Copies the fragment's referenced files into the storefront file system and returns a receipt with the CJSON's paths resolved, ready to place.  It never places the CJSON.  Read content_manifest first; executable content needs acknowledge_executable true.  A file that already exists with different content is a conflict - on_conflict fail (the default) refuses with 409 and writes nothing, skip keeps the existing file, overwrite replaces it.  A recipient installs a published revision.  This writes, which is why it is a POST, and it requires sfvb_publish because the files land in the shared storefront file system, which is served to shoppers whichever theme is active.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **library_oid** | **int**|  |
 **install_request** | [**\ultracart\v2\models\SfvbLibraryInstallRequest**](../Model/SfvbLibraryInstallRequest.md)| Revision, conflict handling and acknowledgement | [optional]

### Return type

[**\ultracart\v2\models\SfvbLibraryInstallReceipt**](../Model/SfvbLibraryInstallReceipt.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: `application/json; charset=UTF-8`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listSfvbBlogPosts()`

```php
listSfvbBlogPosts($storefront_oid, $search, $page, $page_size): \ultracart\v2\models\SfvbBlogPostsResponse
```

List the storefront's blog posts

One page of blog posts, newest first, without their bodies.  search matches the title, body, excerpt, url part or author, or a tag exactly.  unassigned marks posts no page shows yet.  Use a post's blog_post_oid to assign it to a page.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **search** | **string**| Text to search for | [optional]
 **page** | **int**| Page number, starting at 1 | [optional]
 **page_size** | **int**| Posts per page, 1 to 100, default 50 | [optional]

### Return type

[**\ultracart\v2\models\SfvbBlogPostsResponse**](../Model/SfvbBlogPostsResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listSfvbCampaigns()`

```php
listSfvbCampaigns($storefront_oid, $search, $page, $page_size, $include_deleted): \ultracart\v2\models\SfvbCampaignsResponse
```

List the storefront's campaigns

One page of campaigns, newest first, each with its emails and postcards in step order, without their container JSON.  search matches the campaign name.  Deleted campaigns are left out unless include_deleted is true.  live is true unless the status sends nothing (draft or archived), so a change to one of its emails reaches customers at once.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **search** | **string**| Text to search for in the name | [optional]
 **page** | **int**| Page number, starting at 1 | [optional]
 **page_size** | **int**| Campaigns per page, 1 to 100, default 50 | [optional]
 **include_deleted** | **bool**| Include deleted campaigns | [optional]

### Return type

[**\ultracart\v2\models\SfvbCampaignsResponse**](../Model/SfvbCampaignsResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listSfvbCodeLibraryEmails()`

```php
listSfvbCodeLibraryEmails($storefront_oid, $search): \ultracart\v2\models\SfvbCodeLibraryEmailsResponse
```

Email items from the code library that can start a new email step

The code library is the one the admin's \"start from library\" uses; it isn't the Visual Builder element library.  Lists the email items this account may use, by title: its own (source owned), those shared with it (shared), and those published for everyone, approved by UltraCart and free (public).  search matches part of the title, with case.  Each kind is capped at 100 items, and truncated says when there were more.  Send an item's library_item_oid on the step insert to start a new email from it.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **search** | **string**| Part of the title to match, with case.  Up to 100 characters. | [optional]

### Return type

[**\ultracart\v2\models\SfvbCodeLibraryEmailsResponse**](../Model/SfvbCodeLibraryEmailsResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listSfvbCommsLists()`

```php
listSfvbCommsLists($storefront_oid): \ultracart\v2\models\SfvbCommsListsResponse
```

List the storefront's email lists

Each list's uuid, name and member count, by name, for a campaign's memberships or a list trigger.  Never its members.  Archived lists are left out.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |

### Return type

[**\ultracart\v2\models\SfvbCommsListsResponse**](../Model/SfvbCommsListsResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listSfvbCommsSegments()`

```php
listSfvbCommsSegments($storefront_oid): \ultracart\v2\models\SfvbCommsSegmentsResponse
```

List the storefront's segments

Each segment's uuid, name and member count at its last rebuild, by name, for a campaign's memberships or a segment trigger.  Never its members or its rule.  Archived segments are left out.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |

### Return type

[**\ultracart\v2\models\SfvbCommsSegmentsResponse**](../Model/SfvbCommsSegmentsResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listSfvbContainerVersions()`

```php
listSfvbContainerVersions($storefront_oid, $owner_type, $owner_object_id, $container_name): \ultracart\v2\models\SfvbContainerVersionsResponse
```

Version history for a container stored outside the file system

Addressed the same way as the container itself, so owner_type also says how owner_object_id is read and itemid lists the history of the item container that merchant item id names.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **owner_type** | **string**|  | [optional]
 **owner_object_id** | **string**|  | [optional]
 **container_name** | **string**|  | [optional]

### Return type

[**\ultracart\v2\models\SfvbContainerVersionsResponse**](../Model/SfvbContainerVersionsResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listSfvbElements()`

```php
listSfvbElements(): \ultracart\v2\models\SfvbElementsResponse
```

List every SFVB element type

The authoritative vocabulary, taken from the same lookup the compiler uses.  A type absent from this list compiles to a literal placeholder line in the page rather than failing, which is why validation treats an unknown type as an error.


### Example


(No example for this operation).


### Parameters

This endpoint does not need any parameter.

### Return type

[**\ultracart\v2\models\SfvbElementsResponse**](../Model/SfvbElementsResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listSfvbExperiments()`

```php
listSfvbExperiments($storefront_oid, $status, $type, $path): \ultracart\v2\models\SfvbExperimentsResponse
```

List the storefront's experiments

Every experiment that is not deleted, with its variations and their statistics - the same numbers the store admin shows.  Filter by status, by type (page, url, theme, openai), or by the page an experiment runs on.  auto_ends_at says when the engine will end an experiment by itself, and p_value is a one-way ANOVA across all variations.  Read one experiment for its daily statistics.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **status** | **string**| Running or Ended | [optional]
 **type** | **string**| page, url, theme or openai | [optional]
 **path** | **string**| Only experiments on this page, for example /lp/spring-sale/ | [optional]

### Return type

[**\ultracart\v2\models\SfvbExperimentsResponse**](../Model/SfvbExperimentsResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listSfvbFileVersions()`

```php
listSfvbFileVersions($storefront_oid, $path): \ultracart\v2\models\SfvbFileVersionsResponse
```

Version history for a storefront file

Version history is the undo for anything in the storefront file system, which is what makes an agent's writes recoverable.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **path** | **string**|  | [optional]

### Return type

[**\ultracart\v2\models\SfvbFileVersionsResponse**](../Model/SfvbFileVersionsResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listSfvbFiles()`

```php
listSfvbFiles($storefront_oid, $path, $storefront_fs_directory_oid, $theme_oid, $max_entries): \ultracart\v2\models\SfvbFilesResponse
```

List a storefront directory

Directories first, then files, each sorted by name.  Address by path or by directory oid; supplying theme_oid also retries a path that does not resolve at the storefront root relative to that theme, so /theme/css/ works without knowing the theme's directory name.  Each file carries its content hash, so a listing is enough to start an If-Match write without a separate read.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **path** | **string**|  | [optional]
 **storefront_fs_directory_oid** | **int**|  | [optional]
 **theme_oid** | **int**|  | [optional]
 **max_entries** | **int**|  | [optional]

### Return type

[**\ultracart\v2\models\SfvbFilesResponse**](../Model/SfvbFilesResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listSfvbFlows()`

```php
listSfvbFlows($storefront_oid, $search, $page, $page_size, $include_deleted): \ultracart\v2\models\SfvbFlowsResponse
```

List the storefront's flows

One page of flows, newest first, each with its trigger and its emails and postcards in step order, without their container JSON.  search matches the flow name.  Deleted flows are left out unless include_deleted is true.  live is true unless the status sends nothing (draft or inactive); a paused flow still holds enrolled customers, so it counts as live.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **search** | **string**| Text to search for in the name | [optional]
 **page** | **int**| Page number, starting at 1 | [optional]
 **page_size** | **int**| Flows per page, 1 to 100, default 50 | [optional]
 **include_deleted** | **bool**| Include deleted flows | [optional]

### Return type

[**\ultracart\v2\models\SfvbFlowsResponse**](../Model/SfvbFlowsResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listSfvbI18nMessages()`

```php
listSfvbI18nMessages($storefront_oid, $theme_oid, $q, $language, $overridden, $offset, $limit): \ultracart\v2\models\SfvbI18nMessagesResponse
```

List built-in messages

The system text templates render by key, such as checkout labels, for one theme (the active theme unless theme_oid is given).  Each message has its English, whether it was edited, and each enabled language's text with its source (hand, machine, pending or none).  A message appears the first time a page renders it.  q matches the key or the English.  overridden keeps messages with an edited English or a hand translation.  Paged by offset and limit (default 200, at most 500).


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **theme_oid** | **int**|  | [optional]
 **q** | **string**|  | [optional]
 **language** | **string**|  | [optional]
 **overridden** | **bool**|  | [optional]
 **offset** | **int**|  | [optional]
 **limit** | **int**|  | [optional]

### Return type

[**\ultracart\v2\models\SfvbI18nMessagesResponse**](../Model/SfvbI18nMessagesResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listSfvbItemContainers()`

```php
listSfvbItemContainers($storefront_oid, $merchant_item_id, $merchant_item_oid, $container_name, $max_results, $offset): \ultracart\v2\models\SfvbItemContainersResponse
```

List the item containers on the account

An itemcontainer element renders nothing of its own.  It names a slot, and a separate container is resolved per item for that slot, so a catalog of five hundred products with three slots is fifteen hundred containers.  This says which of them exist.  Filter by container_name to find every item carrying one slot, or by merchant_item_id to see what one item has.  Which items are missing a slot is a set difference against pages/items, because a listing can only report containers that exist.  Each row carries hash_sha256, so a listing is enough to start an If-Match write without reading the container first.  Item containers are stored per account rather than per storefront, so storefront_oid identifies the caller's storefront but does not narrow the result.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **merchant_item_id** | **string**| Restrict to one item, by the merchant item id a storefront carries | [optional]
 **merchant_item_oid** | **int**| Restrict to one item, by oid.  Send this or merchant_item_id, not both | [optional]
 **container_name** | **string**| Restrict to one slot name, matched without regard to case | [optional]
 **max_results** | **int**|  | [optional]
 **offset** | **int**|  | [optional]

### Return type

[**\ultracart\v2\models\SfvbItemContainersResponse**](../Model/SfvbItemContainersResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listSfvbLibraryInstalls()`

```php
listSfvbLibraryInstalls($storefront_oid): \ultracart\v2\models\SfvbLibraryInstallsResponse
```

List the library entries installed on a storefront

Each entry's most recently installed revision, its latest published revision and update_available.  Nothing updates automatically.  An entry this account can no longer see is listed without its name.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |

### Return type

[**\ultracart\v2\models\SfvbLibraryInstallsResponse**](../Model/SfvbLibraryInstallsResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listSfvbPages()`

```php
listSfvbPages($storefront_oid, $under, $detail, $offset, $limit): \ultracart\v2\models\SfvbPageListResponse
```

List the storefront's pages

Every page with its settings, sorted by path with the root first.  Hidden pages are included.  Pass under to list one page and everything below it.  Read from the same cached catalog the admin page tree uses, so a page created a moment ago can take a moment to appear here - read it directly with the single-page read to confirm a write.  Pass detail=true to get each page's single-page read in detail as well, at most 25 pages a call.  Page through with offset and limit, following next_offset until it is omitted.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **under** | **string**| Only this page and the pages below it, for example /lp/ | [optional]
 **detail** | **bool**| True to include each page&#39;s single-page read, a window at a time | [optional]
 **offset** | **int**| Where the window starts, with detail&#x3D;true.  Default 0. | [optional]
 **limit** | **int**| Pages in the window, 1 to 25, with detail&#x3D;true.  Default 25. | [optional]

### Return type

[**\ultracart\v2\models\SfvbPageListResponse**](../Model/SfvbPageListResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listSfvbServerLogs()`

```php
listSfvbServerLogs($storefront_oid, $uri, $since, $errors_only, $limit): \ultracart\v2\models\SfvbServerLogsResponse
```

List recent storefront render logs

The server log the storefront Developer Tools panel shows, one per page render, newest first and without the log text.  Each carries counts of error and warning lines, including Velocity problems such as a null #set, so a failing render stands out without reading every log.  Filter by uri (a case insensitive contains match on the rendered address) and errors_only.  since is 15m, 2h or 1d, or an ISO-8601 time, default 1h; logs are kept for seven days and only the newest 1000.  With a filter the newest 200 logs in the window are searched, and more_available says whether older ones were left unread.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **uri** | **string**|  | [optional]
 **since** | **string**|  | [optional]
 **errors_only** | **bool**|  | [optional]
 **limit** | **int**|  | [optional]

### Return type

[**\ultracart\v2\models\SfvbServerLogsResponse**](../Model/SfvbServerLogsResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listSfvbStorefronts()`

```php
listSfvbStorefronts(): \ultracart\v2\models\SfvbStorefrontsResponse
```

List storefronts


### Example


(No example for this operation).


### Parameters

This endpoint does not need any parameter.

### Return type

[**\ultracart\v2\models\SfvbStorefrontsResponse**](../Model/SfvbStorefrontsResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listSfvbTemplates()`

```php
listSfvbTemplates($storefront_oid, $page_type): \ultracart\v2\models\SfvbTemplatesResponse
```

List the active theme's templates

Each template with the page type it declares and what it can render - items, sub-pages, blog posts, pagination, visual builder containers.  A page's group_template names one of these.  The storefront's fixed templates, such as checkout and my account, are flagged system and must never be assigned to a page.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **page_type** | **string**| Only templates declaring this page type, for example group | [optional]

### Return type

[**\ultracart\v2\models\SfvbTemplatesResponse**](../Model/SfvbTemplatesResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listSfvbThemes()`

```php
listSfvbThemes($storefront_oid): \ultracart\v2\models\SfvbThemesResponse
```

List themes for a storefront

Exactly one theme is flagged active.  Writing to the active theme is writing live and requires the sfvb_publish scope.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |

### Return type

[**\ultracart\v2\models\SfvbThemesResponse**](../Model/SfvbThemesResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listSfvbUpsellOffers()`

```php
listSfvbUpsellOffers($storefront_oid, $stats, $stats_start, $stats_end, $stats_weekdays): \ultracart\v2\models\SfvbUpsellOffersResponse
```

List upsell offers

Every offer on one of this storefront's paths that are not archived, the same list the admin shows, with each offer's full settings but not its container JSON.  An offer on no path yet is still read by oid.  A large container size alongside a small element count is the signature of markup pasted into a single html element.  Stats as on the path list.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **stats** | **bool**| Include stats | [optional]
 **stats_start** | **string**| Stats window start, YYYY-MM-DD | [optional]
 **stats_end** | **string**| Stats window end, YYYY-MM-DD | [optional]
 **stats_weekdays** | **string**| Only these weekdays, comma separated mon to sun | [optional]

### Return type

[**\ultracart\v2\models\SfvbUpsellOffersResponse**](../Model/SfvbUpsellOffersResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listSfvbUpsellPaths()`

```php
listSfvbUpsellPaths($storefront_oid, $status, $location, $search, $stats, $stats_start, $stats_end, $stats_weekdays, $max_results, $offset): \ultracart\v2\models\SfvbUpsellPathsResponse
```

List upsell paths

In path order, first to last.  status current (the default) leaves out archived paths.  Stats are computed only with stats=true, over stats_start to stats_end (YYYY-MM-DD, the last 30 days when both are omitted, at most 366 days), because they are the expensive part of the read.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **status** | **string**| current, archived or all | [optional]
 **location** | **string**| pre checkout or post checkout | [optional]
 **search** | **string**| Only paths whose name contains this | [optional]
 **stats** | **bool**| Include stats | [optional]
 **stats_start** | **string**| Stats window start, YYYY-MM-DD | [optional]
 **stats_end** | **string**| Stats window end, YYYY-MM-DD | [optional]
 **stats_weekdays** | **string**| Only these weekdays, comma separated mon to sun | [optional]
 **max_results** | **int**| Page size, 1 to 500, default 100 | [optional]
 **offset** | **int**| Offset of the first path returned | [optional]

### Return type

[**\ultracart\v2\models\SfvbUpsellPathsResponse**](../Model/SfvbUpsellPathsResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `moveSfvbPage()`

```php
moveSfvbPage($storefront_oid, $page_move_request, $approval_id): \ultracart\v2\models\SfvbPageMoveResponse
```

Move or rename a page

Moves a page to a new path - a new parent, a new last part, or both, so a rename is a move under the same parent.  Its sub-pages, their items and the page folder with its body move with it.  Refused for the root page, a path inside the page itself, a path where a page or folder already exists, a parent that does not exist, and a page whose folder holds a started experiment.  With redirect_old_url 301 the same call adds one pattern redirect from the old path to the new one, so every old address, sub-pages and items included, keeps working; the redirect is checked before anything moves, and if it is refused after the move the move is undone, so the page moves with its redirect or not at all.  dry_run runs every check and reports what would move.  Needs plus the approval of the person who signed in the CLI, as an approved page.move request for exactly this path, new path and redirect in the Approval-Id header.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **page_move_request** | [**\ultracart\v2\models\SfvbPageMoveRequest**](../Model/SfvbPageMoveRequest.md)| The page and where it goes |
 **approval_id** | **string**| The approval_id of an approved page.move request for exactly this path, new path and redirect.  Required unless dry_run.  See POST /sfvb/approvals. | [optional]

### Return type

[**\ultracart\v2\models\SfvbPageMoveResponse**](../Model/SfvbPageMoveResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: `application/json; charset=UTF-8`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `moveSfvbSequenceStep()`

```php
moveSfvbSequenceStep($storefront_oid, $sequence_uuid, $step_uuid, $if_match, $sequence_step_move_request, $approval_id): \ultracart\v2\models\SfvbSequenceStepMoveResponse
```

Move one step

Moves the step, in one transaction, to right after after_step_uuid (the begin step puts it first in the sequence) or to the start of one side of a condition, split or inboxgeek step (branch_step_uuid with side).  The step keeps its uuid, settings and the email or postcard it sends: nothing is archived or created.  Refused for the begin, end, continue and merge markers, for a condition, split or inboxgeek step, while any customer is waiting on the step, and when the new place is the one it is in.  Send the step's hash_sha256 as If-Match, and the hash_sha256 of after_step_uuid or branch_step_uuid as anchor_hash_sha256.  A sequence whose campaign or flow is live needs sfvb_publish and an approved sequence_step.move approval (Approval-Id); a draft or inactive one needs neither.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **sequence_uuid** | **string**|  |
 **step_uuid** | **string**|  |
 **if_match** | **string**| The moved step&#39;s hash_sha256 from the last read.  Required; 428 when absent, 412 when stale. |
 **sequence_step_move_request** | [**\ultracart\v2\models\SfvbSequenceStepMoveRequest**](../Model/SfvbSequenceStepMoveRequest.md)| Where the step moves, and the hash of the step it goes next to |
 **approval_id** | **string**| When the sequence is live, the approval_id of an approved sequence_step.move request for exactly this move.  See POST /sfvb/approvals. | [optional]

### Return type

[**\ultracart\v2\models\SfvbSequenceStepMoveResponse**](../Model/SfvbSequenceStepMoveResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `moveSfvbUpsellPath()`

```php
moveSfvbUpsellPath($storefront_oid, $upsell_path_oid, $move_request): \ultracart\v2\models\SfvbUpsellPath
```

Move an upsell path

Up, down, to the top or to the bottom of the storefront's paths.  Order decides which running path a shopper meets first, so moving a running path needs sfvb_publish.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **upsell_path_oid** | **int**|  |
 **move_request** | [**\ultracart\v2\models\SfvbUpsellPathMoveRequest**](../Model/SfvbUpsellPathMoveRequest.md)| Where to move it |

### Return type

[**\ultracart\v2\models\SfvbUpsellPath**](../Model/SfvbUpsellPath.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: `application/json; charset=UTF-8`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `proofSfvbSequencePostcard()`

```php
proofSfvbSequencePostcard($storefront_oid, $sequence_uuid, $step_uuid, $postcard_proof_request): \ultracart\v2\models\SfvbPostcardProofResponse
```

Proof a postcard step without mailing it

Renders both sides of the step's postcard as a send renders them, then has the print vendor render the card as a dry run.  Returns the HTML of each side, the PNG image of each side that the vendor prints from, the vendor's thumbnails and its proof PDF.  The QR code is the short link a send prints.  No card is printed or mailed, nothing is billed, the step is not changed, and no coupon is created.  A unique coupon code shows as PREVIEW-UNIQUE.  The image urls are public.  html_only returns the HTML alone, with no vendor render.  An order must be a test order.  cart_item_ids fills the cart a cart flow card shows.  Works whether the step is on or off.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **sequence_uuid** | **string**|  |
 **step_uuid** | **string**|  |
 **postcard_proof_request** | [**\ultracart\v2\models\SfvbPostcardProofRequest**](../Model/SfvbPostcardProofRequest.md)| Who the card is addressed to, and the order or cart it shows |

### Return type

[**\ultracart\v2\models\SfvbPostcardProofResponse**](../Model/SfvbPostcardProofResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `publishSfvbLibraryEntry()`

```php
publishSfvbLibraryEntry($storefront_oid, $library_oid, $if_match, $publish_request): \ultracart\v2\models\SfvbLibraryEntry
```

Publish a library entry's draft

Freezes the draft as a published revision at its revision_number and sets who can see it.  Owner only, with the draft's hash_sha256 as If-Match.  Always needs because it changes what other merchants can install.  Images, fonts, stylesheets and media must be relative paths, and credential shaped strings are refused.  Public also needs the library publisher property on the account and no executable content at all - no script, html, embed, css or velocity elements.  After those checks an automated AI review reads the fragment, which can take up to about a minute.  A clear violation both of its models agree on refuses any publish with sfvb.library_ai_review_blocked.  A public publish also needs its approval, otherwise sfvb.library_ai_review_inconclusive.  The result is in content_manifest.ai_review.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **library_oid** | **int**|  |
 **if_match** | **string**| hash_sha256 from the last read.  Required; 428 when absent, 412 when stale. |
 **publish_request** | [**\ultracart\v2\models\SfvbLibraryPublishRequest**](../Model/SfvbLibraryPublishRequest.md)| Visibility and release notes |

### Return type

[**\ultracart\v2\models\SfvbLibraryEntry**](../Model/SfvbLibraryEntry.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: `application/json; charset=UTF-8`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `putSfvbBlogPostTranslation()`

```php
putSfvbBlogPostTranslation($storefront_oid, $blog_post_oid, $if_match, $blog_post_translation_write_request): \ultracart\v2\models\SfvbContentTranslationsResponse
```

Set or remove one hand translation of a blog post's title, body or excerpt

Stores the text as a hand translation in the given language, the same way the admin's translation dialog saves.  An empty text removes the translation so machine translation fills it again.  The language must be enabled on the storefront.  The text gets the HTML safety check.  Shoppers see it at once.  Needs sfvb_publish.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **blog_post_oid** | **int**|  |
 **if_match** | **string**| hash_sha256 from the last read of the translations.  Required; 428 when absent, 412 when stale. |
 **blog_post_translation_write_request** | [**\ultracart\v2\models\SfvbContentTranslationWriteRequest**](../Model/SfvbContentTranslationWriteRequest.md)| The translation |

### Return type

[**\ultracart\v2\models\SfvbContentTranslationsResponse**](../Model/SfvbContentTranslationsResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: `application/json; charset=UTF-8`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `putSfvbContainer()`

```php
putSfvbContainer($storefront_oid, $owner_type, $owner_object_id, $if_match, $container_write_request, $container_name): \ultracart\v2\models\SfvbContainerResponse
```

Write a container stored outside the file system

Validation is mandatory and runs here regardless of whether the caller validated first.  The previous value is snapshotted before the write, so the change can be reverted.  Side effects the visual builder performs on save, such as upsell screenshot regeneration and email content review flagging, are applied too.  owner_type also says how owner_object_id is read; send itemid to address an item container by merchant item id rather than by oid.  Either way the history records the one canonical address, so a container written under one spelling is listed and reverted under the other.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **owner_type** | **string**|  |
 **owner_object_id** | **string**|  |
 **if_match** | **string**| CJSON hash from the last read.  Required; 428 when absent, 412 when stale. |
 **container_write_request** | [**\ultracart\v2\models\SfvbContainerWriteRequest**](../Model/SfvbContainerWriteRequest.md)| Container CJSON to write |
 **container_name** | **string**|  | [optional]

### Return type

[**\ultracart\v2\models\SfvbContainerResponse**](../Model/SfvbContainerResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `putSfvbExperimentVariation()`

```php
putSfvbExperimentVariation($storefront_oid, $experiment_oid, $variation_number, $experiment_variation_update_request): \ultracart\v2\models\SfvbExperiment
```

Pause or resume a variation

Stops or resumes sending new visitors to one variation of a running experiment.  Visitors already assigned keep seeing it.  Variation 0 cannot be paused, because the split falls back to it, and the last variation still receiving visitors cannot be paused.  Always needs sfvb_publish.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **experiment_oid** | **int**|  |
 **variation_number** | **int**|  |
 **experiment_variation_update_request** | [**\ultracart\v2\models\SfvbExperimentVariationUpdateRequest**](../Model/SfvbExperimentVariationUpdateRequest.md)| Pause or resume |

### Return type

[**\ultracart\v2\models\SfvbExperiment**](../Model/SfvbExperiment.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: `application/json; charset=UTF-8`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `putSfvbFileContent()`

```php
putSfvbFileContent($storefront_oid, $if_match, $file_write_request, $path, $approval_id): \ultracart\v2\models\SfvbFileWriteResponse
```

Write a storefront file

Runs the template sandbox, Velocity validation and the internationalization check, records a version, and compiles the sibling .vm when the file is a .cjson under a theme.  Send If-Match with the hash from the last read to avoid clobbering a concurrent change.  Writing into the active theme requires sfvb_publish.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **if_match** | **string**| Content hash from the last read.  Required; 428 when absent, 412 when stale. |
 **file_write_request** | [**\ultracart\v2\models\SfvbFileWriteRequest**](../Model/SfvbFileWriteRequest.md)| File content to write |
 **path** | **string**|  | [optional]
 **approval_id** | **string**| For a .js or .mjs file, the approval_id of an approved file.put_script request for exactly these bytes, and for a .vm or .html file inside a theme, of an approved file.put_template request.  Required for scripts and templates.  See POST /sfvb/approvals. | [optional]

### Return type

[**\ultracart\v2\models\SfvbFileWriteResponse**](../Model/SfvbFileWriteResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `putSfvbI18nGlossary()`

```php
putSfvbI18nGlossary($storefront_oid, $glossary_request, $if_match): \ultracart\v2\models\SfvbI18nGlossary
```

Replace the storefront's translation glossary

Replaces the whole glossary, plain markdown up to 64 KB.  The server stores it and never interprets it; the agent follows it.  Send the hash_sha256 you read as If-Match, except for the first save.  Always needs sfvb_publish.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **glossary_request** | [**\ultracart\v2\models\SfvbI18nGlossaryRequest**](../Model/SfvbI18nGlossaryRequest.md)| The glossary |
 **if_match** | **string**| hash_sha256 from the last read.  Not needed for the first save; otherwise 428 when absent, 412 when stale. | [optional]

### Return type

[**\ultracart\v2\models\SfvbI18nGlossary**](../Model/SfvbI18nGlossary.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: `application/json; charset=UTF-8`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `putSfvbI18nMessage()`

```php
putSfvbI18nMessage($storefront_oid, $key, $if_match, $message_write_request, $theme_oid): \ultracart\v2\models\SfvbI18nMessage
```

Change one built-in message

Sets one message in any number of languages.  ENG replaces the English, which drops its machine translations so they regenerate.  Any other language becomes a hand translation.  Languages not named are left alone.  Empty text removes that language's translation so machine translation fills it again (not allowed for ENG); it is the undo for an imported message, which can't be reset.  Shoppers see it at once.  Always needs sfvb_publish.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **key** | **string**|  |
 **if_match** | **string**| hash_sha256 from the last read.  Required; 428 when absent, 412 when stale. |
 **message_write_request** | [**\ultracart\v2\models\SfvbI18nMessageWriteRequest**](../Model/SfvbI18nMessageWriteRequest.md)| The languages to change |
 **theme_oid** | **int**|  | [optional]

### Return type

[**\ultracart\v2\models\SfvbI18nMessage**](../Model/SfvbI18nMessage.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: `application/json; charset=UTF-8`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `putSfvbItemAttributes()`

```php
putSfvbItemAttributes($storefront_oid, $item_attribute_update_request, $merchant_item_id, $merchant_item_oid): \ultracart\v2\models\SfvbItemResponse
```

Change some of an item's attributes

Partial - only the attributes named change, and an empty value empties one but keeps it on the item.  To remove an attribute no template declares, use the attribute DELETE.  Every entry is validated before any is written, so a refusal leaves the item untouched.  The list types are checked against the shape their renderer actually parses, which matters more than it sounds: a definition list is a bare array with one letter keys, a video list is a wrapper object with keys spelled out, and an item set is comma separated text rather than JSON.  A shape the renderer cannot read is not reported at render time - it renders exactly like an attribute nobody ever set.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **item_attribute_update_request** | [**\ultracart\v2\models\SfvbItemAttributeUpdateRequest**](../Model/SfvbItemAttributeUpdateRequest.md)| Attributes to change |
 **merchant_item_id** | **string**|  | [optional]
 **merchant_item_oid** | **int**|  | [optional]

### Return type

[**\ultracart\v2\models\SfvbItemResponse**](../Model/SfvbItemResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `putSfvbItemContent()`

```php
putSfvbItemContent($storefront_oid, $item_content_request, $merchant_item_id, $merchant_item_oid): \ultracart\v2\models\SfvbItemResponse
```

Change an item's title or long description

Partial - a field left out is untouched, a field sent empty is cleared, and those are different things.  These are what itemtitle and itemdescription render.  Writing the matching config keys into a container does nothing, because they are dialog buffers bound to the item and the render never reads them.  Both are the catalog's own fields, so a change here reaches the item everywhere, not only on this storefront.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **item_content_request** | [**\ultracart\v2\models\SfvbItemContentRequest**](../Model/SfvbItemContentRequest.md)| Title and description to change |
 **merchant_item_id** | **string**|  | [optional]
 **merchant_item_oid** | **int**|  | [optional]

### Return type

[**\ultracart\v2\models\SfvbItemResponse**](../Model/SfvbItemResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `putSfvbItemMultimedia()`

```php
putSfvbItemMultimedia($storefront_oid, $item_multimedia_request, $merchant_item_id, $merchant_item_oid): \ultracart\v2\models\SfvbItemResponse
```

Attach an image to an item

One slot at a time - the default image or one code - and every other image on the item is left alone.  That is the difference from the item API, where images are reachable only through a full item update whose multimedia array is reconciled destructively, so adding one means resending the rest or losing them.  Upload the file with files/upload first and name its storefront path here; unlike a page image it does not have to live in any particular folder, because the bytes are copied into the item's own storage on attach.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **item_multimedia_request** | [**\ultracart\v2\models\SfvbItemMultimediaRequest**](../Model/SfvbItemMultimediaRequest.md)| Image to attach |
 **merchant_item_id** | **string**|  | [optional]
 **merchant_item_oid** | **int**|  | [optional]

### Return type

[**\ultracart\v2\models\SfvbItemResponse**](../Model/SfvbItemResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `putSfvbItemMultimediaDescription()`

```php
putSfvbItemMultimediaDescription($storefront_oid, $item_multimedia_description_request, $merchant_item_id, $merchant_item_oid): \ultracart\v2\models\SfvbItemResponse
```

Change an item image's description

Changes the description (alt text) of one image already attached to the item, in place.  The image is not touched.  Name it by merchant_item_multimedia_oid, or by exactly one of code or default; gallery images often have no code.  An empty description clears it, so the render falls back again.  Send the description_sha256 you read as current_sha256 so a change made since is not overwritten.  A description written here takes the place of the machine description, and image recognition never overwrites it.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **item_multimedia_description_request** | [**\ultracart\v2\models\SfvbItemMultimediaDescriptionRequest**](../Model/SfvbItemMultimediaDescriptionRequest.md)| The image and its new description |
 **merchant_item_id** | **string**|  | [optional]
 **merchant_item_oid** | **int**|  | [optional]

### Return type

[**\ultracart\v2\models\SfvbItemResponse**](../Model/SfvbItemResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `putSfvbItemPreorder()`

```php
putSfvbItemPreorder($storefront_oid, $if_match, $item_preorder_request, $merchant_item_id, $merchant_item_oid, $approval_id): \ultracart\v2\models\SfvbItemPreorder
```

Change an item's pre-order flag or ETA

Partial - a field left out is untouched, and nothing else on the item changes.  eta is YYYY-MM-DD; clear_eta removes it.  Needs sfvb_publish when items are live and If-Match with the hash_sha256 from the read.  Putting the item on or off pre-order also needs the approval of the person who signed in the CLI - an approved item.preorder request for this item and exactly this change - because a pre-order item can be ordered while out of stock and its orders go to the Pre-ordered stage.  An ETA-only change needs no approval.  A change that sets every field to what it already is returns the item unchanged.  The answer has the values before and after, what shoppers now see, and warnings such as an ETA in the past.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **if_match** | **string**| hash_sha256 from the pre-order read.  Required; 428 when absent, 412 when stale. |
 **item_preorder_request** | [**\ultracart\v2\models\SfvbItemPreorderRequest**](../Model/SfvbItemPreorderRequest.md)| The change |
 **merchant_item_id** | **string**|  | [optional]
 **merchant_item_oid** | **int**|  | [optional]
 **approval_id** | **string**| The approval_id of an approved item.preorder request for this item and change.  Required when the change puts the item on or off pre-order.  See POST /sfvb/approvals. | [optional]

### Return type

[**\ultracart\v2\models\SfvbItemPreorder**](../Model/SfvbItemPreorder.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: `application/json; charset=UTF-8`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `putSfvbItemPreorderChildren()`

```php
putSfvbItemPreorderChildren($storefront_oid, $item_preorder_children_request, $merchant_item_id, $merchant_item_oid, $approval_id): \ultracart\v2\models\SfvbItemPreorderListResponse
```

Change the pre-order flag or ETA of several variations of one parent

The same change for each variation named, 1 to 100, by its merchant item id or by an option value only one variation has (such as 2T), each with the hash_sha256 from the children read.  All or nothing - every row is checked before any variation is saved, and an unknown, ambiguous, repeated or stale row refuses the whole call.  Putting any of them on or off pre-order needs one approved item.preorder request for the parent and exactly this change; an ETA-only change needs none.  Needs sfvb_publish when items are live.  Each variation is saved on its own, so if a save itself fails part way the error names the variations already saved.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **item_preorder_children_request** | [**\ultracart\v2\models\SfvbItemPreorderChildrenRequest**](../Model/SfvbItemPreorderChildrenRequest.md)| The change and the variations |
 **merchant_item_id** | **string**|  | [optional]
 **merchant_item_oid** | **int**|  | [optional]
 **approval_id** | **string**| The approval_id of an approved item.preorder request for the parent and this change.  Required when the change puts any variation on or off pre-order.  See POST /sfvb/approvals. | [optional]

### Return type

[**\ultracart\v2\models\SfvbItemPreorderListResponse**](../Model/SfvbItemPreorderListResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: `application/json; charset=UTF-8`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `putSfvbItemPricing()`

```php
putSfvbItemPricing($storefront_oid, $if_match, $item_pricing_request, $merchant_item_id, $merchant_item_oid, $approval_id): \ultracart\v2\models\SfvbItemPricing
```

Change what an item charges

Partial - a field left out is untouched.  A sale needs sale_cost, sale_start and sale_end together, the end after the start; clear_sale removes it.  msrp must be more than 0 (0 only when the price is 0); clear_msrp removes it.  volume_discounts replaces the retail quantity breaks.  Shoppers pay the new price at once, so this needs If-Match with the pricing hash_sha256, and the approval of the person who signed in the CLI - an approved item.pricing request for this item and exactly this change.  A change that sets every field to what it already is returns the pricing unchanged and uses no approval.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **if_match** | **string**| hash_sha256 from the pricing read.  Required; 428 when absent, 412 when stale. |
 **item_pricing_request** | [**\ultracart\v2\models\SfvbItemPricingRequest**](../Model/SfvbItemPricingRequest.md)| The change |
 **merchant_item_id** | **string**|  | [optional]
 **merchant_item_oid** | **int**|  | [optional]
 **approval_id** | **string**| The approval_id of an approved item.pricing request for this item and change.  Required.  See POST /sfvb/approvals. | [optional]

### Return type

[**\ultracart\v2\models\SfvbItemPricing**](../Model/SfvbItemPricing.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: `application/json; charset=UTF-8`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `putSfvbItemRelated()`

```php
putSfvbItemRelated($storefront_oid, $if_match, $item_related_request, $merchant_item_id, $merchant_item_oid): \ultracart\v2\models\SfvbItemRelated
```

Replace an item's related items

Replaces the merchant's own related items, in order, and keeps the ones UltraCart calculates.  Each must be an item of this account and not the item itself, named once, up to 50.  No link back is added to the other items.  Needs sfvb_publish and If-Match with the related hash_sha256.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **if_match** | **string**| hash_sha256 from the related read.  Required; 428 when absent, 412 when stale. |
 **item_related_request** | [**\ultracart\v2\models\SfvbItemRelatedRequest**](../Model/SfvbItemRelatedRequest.md)| The related items |
 **merchant_item_id** | **string**|  | [optional]
 **merchant_item_oid** | **int**|  | [optional]

### Return type

[**\ultracart\v2\models\SfvbItemRelated**](../Model/SfvbItemRelated.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: `application/json; charset=UTF-8`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `putSfvbItemSeo()`

```php
putSfvbItemSeo($storefront_oid, $item_seo_request, $merchant_item_id, $merchant_item_oid): \ultracart\v2\models\SfvbItemResponse
```

Change an item's search metadata

Partial - a field left out is untouched, a field sent empty is cleared and the page falls back to what it fell back to before.  Underneath these are three item attributes with reserved names, so this and the attributes endpoint reach the same storage; it exists separately because the names are not discoverable from the templates.  Two things worth knowing.  A title set here changes the document title only - og:title and twitter:title render the item's description either way.  And there is no canonical or noindex field, because both are site wide switches rather than per item values.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **item_seo_request** | [**\ultracart\v2\models\SfvbItemSeoRequest**](../Model/SfvbItemSeoRequest.md)| Search metadata to change |
 **merchant_item_id** | **string**|  | [optional]
 **merchant_item_oid** | **int**|  | [optional]

### Return type

[**\ultracart\v2\models\SfvbItemResponse**](../Model/SfvbItemResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `putSfvbItemTranslation()`

```php
putSfvbItemTranslation($storefront_oid, $if_match, $item_translation_write_request): \ultracart\v2\models\SfvbItemTranslationsResponse
```

Set or remove one hand translation of an item's title, extended description or text attribute

Stores the text as a hand translation in the given language, the same way the item editor's translation dialog saves, so the dialog shows it afterwards.  An empty text removes the translation so machine translation fills it again.  The language must be enabled on the storefront.  The text gets the HTML safety check.  Shoppers see it at once.  A translation belongs to the item, so it shows on every storefront of the account that renders the item; the storefront in the path only decides which languages are enabled.  A text or HTML attribute without a translated text instance gets one, as the storefront would assign on first render.  Needs Edit Items and sfvb_publish.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **if_match** | **string**| hash_sha256 from the last read of the item&#39;s translations.  Required; 428 when absent, 412 when stale. |
 **item_translation_write_request** | [**\ultracart\v2\models\SfvbItemTranslationWriteRequest**](../Model/SfvbItemTranslationWriteRequest.md)| The translation |

### Return type

[**\ultracart\v2\models\SfvbItemTranslationsResponse**](../Model/SfvbItemTranslationsResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: `application/json; charset=UTF-8`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `putSfvbItemVariations()`

```php
putSfvbItemVariations($storefront_oid, $if_match, $item_variations_request, $merchant_item_id, $merchant_item_oid, $approval_id): \ultracart\v2\models\SfvbItemVariationsResponse
```

Change an item's variations

A list of changes applied in order - add_axis, remove_axis, rename_axis, add_option, remove_option, rename_option, reorder_options, set_default, set_default_text, set_option_multimedia and set_combination.  Every change is checked before anything is saved, and nothing the list doesn't mention changes.  Child items must already exist; create one with POST items/children.  Needs sfvb_publish when items are live and If-Match with the hash_sha256 from the read.  Removing an axis, removing an option whose combinations sell a child, or re-pointing or clearing a combination shoppers can buy today also needs the approval of the person who signed in the CLI - an approved item.variations request for this item and exactly this list.  Adding never does.  dry_run returns the planned variations, what each change does, and whether approval is needed.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **if_match** | **string**| hash_sha256 from the variations read.  Required; 428 when absent, 412 when stale. |
 **item_variations_request** | [**\ultracart\v2\models\SfvbItemVariationsRequest**](../Model/SfvbItemVariationsRequest.md)| The changes |
 **merchant_item_id** | **string**|  | [optional]
 **merchant_item_oid** | **int**|  | [optional]
 **approval_id** | **string**| The approval_id of an approved item.variations request for this item and list.  Required when the list removes or re-points something shoppers can buy.  See POST /sfvb/approvals. | [optional]

### Return type

[**\ultracart\v2\models\SfvbItemVariationsResponse**](../Model/SfvbItemVariationsResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: `application/json; charset=UTF-8`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `putSfvbMenu()`

```php
putSfvbMenu($storefront_oid, $code, $menu_write_request, $if_match): \ultracart\v2\models\SfvbMenu
```

Replace a store menu's entries

A whole menu replace, not a merge - what you send is what the menu holds afterwards, so read it, change the tree and send it back.  Omitting items changes only the title; sending an empty array empties the menu.  Writing a code that does not exist creates it.  Every entry is checked before any of it is written, including that a merchant_item_id and a page_path actually resolve, so a tree with one bad entry changes nothing.  Always needs because a menu is shared by every theme and there is no dormant copy to change instead.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **code** | **string**| Menu code, matched without regard to case |
 **menu_write_request** | [**\ultracart\v2\models\SfvbMenuWriteRequest**](../Model/SfvbMenuWriteRequest.md)| The menu&#39;s replacement contents |
 **if_match** | **string**| Content hash from the last read.  Required when the menu already exists; 428 when absent, 412 when stale. | [optional]

### Return type

[**\ultracart\v2\models\SfvbMenu**](../Model/SfvbMenu.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `putSfvbPageAttributes()`

```php
putSfvbPageAttributes($storefront_oid, $path, $page_attribute_update_request): \ultracart\v2\models\SfvbPageResponse
```

Change a page's attributes

A partial update.  Only the attributes you name are changed.  Every entry is checked before any is written.  List, slider, item set, page collection and video list attributes are refused - edit those in the page editor.  Always needs because a page's attributes are shared by every theme and there is no dormant copy to change instead.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **path** | **string**| Page path, for example /catalog/dispensers/ |
 **page_attribute_update_request** | [**\ultracart\v2\models\SfvbPageAttributeUpdateRequest**](../Model/SfvbPageAttributeUpdateRequest.md)| Attributes to change |

### Return type

[**\ultracart\v2\models\SfvbPageResponse**](../Model/SfvbPageResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `putSfvbPageMultimedia()`

```php
putSfvbPageMultimedia($storefront_oid, $path, $page_multimedia_request): \ultracart\v2\models\SfvbPageResponse
```

Attach an image to a page

Upload the image with files/upload to the page path followed by a filename first, then name that filename here as either the default image or an image code.  The default image is what a pageimage element with no pageImageCode renders, and what a subgroup tile shows.  Replaces whatever that slot held.  Always needs sfvb_publish.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **path** | **string**| Page path, for example /catalog/dispensers/ |
 **page_multimedia_request** | [**\ultracart\v2\models\SfvbPageMultimediaRequest**](../Model/SfvbPageMultimediaRequest.md)| Image to attach |

### Return type

[**\ultracart\v2\models\SfvbPageResponse**](../Model/SfvbPageResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `putSfvbPageSelectors()`

```php
putSfvbPageSelectors($storefront_oid, $path, $page_selectors_request): \ultracart\v2\models\SfvbPageSelectors
```

Replace a page's selectors

Each list you send replaces that whole set, and an empty list clears it.  A list you leave out is not touched.  The page's items or blog posts are recalculated from the new selectors straight away.  While a page has item selectors its items cannot be assigned by hand.  Always needs sfvb_publish.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **path** | **string**| Page path, for example /lp/spring-sale/ |
 **page_selectors_request** | [**\ultracart\v2\models\SfvbPageSelectors**](../Model/SfvbPageSelectors.md)| The selector sets to replace |

### Return type

[**\ultracart\v2\models\SfvbPageSelectors**](../Model/SfvbPageSelectors.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: `application/json; charset=UTF-8`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `putSfvbPageSettings()`

```php
putSfvbPageSettings($storefront_oid, $path, $page_settings_request): \ultracart\v2\models\SfvbPageResponse
```

Change a page's settings

A partial update.  Only the fields you send change - title, description, templates, visibility, sitemap exclusion, sort orders, items per page and page type.  Unlike the store admin's page save, the page's attributes, images, items, selectors and permissions are left exactly as they are.  Fields that would move or rename the page, and fields this endpoint does not know, are refused.  The root page cannot be hidden.  Always needs because page settings are live.  Hiding a page with redirect_old_url 301 and redirect_target also adds a 301 redirect from its address, checked first like any redirect rule.  The page is hidden and the rule added together, or neither.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **path** | **string**| Page path, for example /lp/spring-sale/ |
 **page_settings_request** | [**\ultracart\v2\models\SfvbPageSettingsRequest**](../Model/SfvbPageSettingsRequest.md)| The settings to change |

### Return type

[**\ultracart\v2\models\SfvbPageResponse**](../Model/SfvbPageResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: `application/json; charset=UTF-8`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `putSfvbPageTranslation()`

```php
putSfvbPageTranslation($storefront_oid, $if_match, $page_translation_write_request): \ultracart\v2\models\SfvbContentTranslationsResponse
```

Set or remove one hand translation of a page's title, description or text attribute

Stores the text as a hand translation in the given language, the same way the admin's translation dialog saves.  The page is named by path in the body.  An empty text removes the translation so machine translation fills it again.  The language must be enabled on the storefront.  The text gets the HTML safety check.  Shoppers see it at once.  Needs sfvb_publish.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **if_match** | **string**| hash_sha256 from the last read of the translations.  Required; 428 when absent, 412 when stale. |
 **page_translation_write_request** | [**\ultracart\v2\models\SfvbContentTranslationWriteRequest**](../Model/SfvbContentTranslationWriteRequest.md)| The translation |

### Return type

[**\ultracart\v2\models\SfvbContentTranslationsResponse**](../Model/SfvbContentTranslationsResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: `application/json; charset=UTF-8`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `putSfvbPreviewSession()`

```php
putSfvbPreviewSession($storefront_oid, $preview_session_id, $preview_session, $theme_oid): \ultracart\v2\models\SfvbPreviewSessionResponse
```

Push containers into a preview session

Stores compiled containers against a session created by createSfvbPreviewSession.  Replaces whatever the session held.  The session must exist - this does not create one, so a deleted, expired or never issued id is a 404 rather than a new session.  Nothing durable is written.  Requires a token that resolves to a user, so use the device authorization flow.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **preview_session_id** | **string**|  |
 **preview_session** | [**\ultracart\v2\models\SfvbPreviewSessionRequest**](../Model/SfvbPreviewSessionRequest.md)| Containers to stage in the preview session |
 **theme_oid** | **int**|  | [optional]

### Return type

[**\ultracart\v2\models\SfvbPreviewSessionResponse**](../Model/SfvbPreviewSessionResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `putSfvbPreviewTrackingHtml()`

```php
putSfvbPreviewTrackingHtml($storefront_oid, $preview_session_id, $preview_tracking_html): \ultracart\v2\models\SfvbTrackingHtmlResponse
```

Stage custom tracking HTML in a preview session

Runs Tracking HTML, Conversion HTML or both instead of the storefront's live slots, only in a browser that opened this session's preview access link, so a page can be checked before the write is approved.  Staged Conversion HTML runs only on a test order's receipt.  Each slot gets the same checks as a write.  An empty string unstages a slot; a slot left out is left as it is.  Containers pushed to the session later keep what is staged.  Needs sfvb_write and a token that resolves to a user; no approval, since nothing durable is written and only that user's own session runs it.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **preview_session_id** | **string**|  |
 **preview_tracking_html** | [**\ultracart\v2\models\SfvbPreviewTrackingHtmlRequest**](../Model/SfvbPreviewTrackingHtmlRequest.md)| The HTML to stage |

### Return type

[**\ultracart\v2\models\SfvbTrackingHtmlResponse**](../Model/SfvbTrackingHtmlResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: `application/json; charset=UTF-8`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `putSfvbRecordingSettings()`

```php
putSfvbRecordingSettings($storefront_oid, $recording_settings_request): \ultracart\v2\models\SfvbRecordingSettingsResponse
```

Turn the storefront's screen recording on or off

Turning it on records real shoppers' sessions from that moment, with no history before it.  The first time starts a 14 day free trial, after which recorded sessions are billed per 1,000.  Only change it when the merchant has asked for it.  Asking for the state it is already in changes nothing, and changed comes back false.  Always needs in both directions, because it decides whether live shoppers are recorded.  Limited per storefront to 5 changes a minute, 20 an hour and 50 a day.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **recording_settings_request** | [**\ultracart\v2\models\SfvbRecordingSettingsRequest**](../Model/SfvbRecordingSettingsRequest.md)| Whether to record |

### Return type

[**\ultracart\v2\models\SfvbRecordingSettingsResponse**](../Model/SfvbRecordingSettingsResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: `application/json; charset=UTF-8`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `putSfvbSiteAttributes()`

```php
putSfvbSiteAttributes($storefront_oid, $site_attribute_update_request): \ultracart\v2\models\SfvbSiteAttributesResponse
```

Change a storefront's site attributes

A partial update.  Only the attributes you name are changed.  Every entry is checked before any is written.  List, video list, mailing list and item set attributes are refused, and so are the General screen settings other than the title, the SEO description and keywords and the social account names.  Credentials are refused.  Always needs because every theme reads the same attributes and there is no dormant copy to change instead.  The admin General screen saves the whole storefront, so a merchant with it open can still overwrite a change made here.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **site_attribute_update_request** | [**\ultracart\v2\models\SfvbSiteAttributeUpdateRequest**](../Model/SfvbSiteAttributeUpdateRequest.md)| Attributes to change |

### Return type

[**\ultracart\v2\models\SfvbSiteAttributesResponse**](../Model/SfvbSiteAttributesResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `putSfvbThemeAttributes()`

```php
putSfvbThemeAttributes($storefront_oid, $theme_oid, $attribute_update_request): \ultracart\v2\models\SfvbThemeAttributesResponse
```

Change a theme's colors, fonts and settings

A partial update.  Only the slots you name are changed and every other slot on the theme keeps its value, so there is no need to send the whole set back to change one color.  Send a whole palette in one call rather than one call per color - they are applied together, so the storefront never renders half of a change.  Needs sfvb_publish when the theme is the one serving live traffic, because a color is referenced by name from every template that uses it and one write repaints the whole storefront at once.  On a dormant theme sfvb_write is enough, which is what makes duplicate-then-restyle work.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **theme_oid** | **int**|  |
 **attribute_update_request** | [**\ultracart\v2\models\SfvbThemeAttributeUpdateRequest**](../Model/SfvbThemeAttributeUpdateRequest.md)| Slots to change |

### Return type

[**\ultracart\v2\models\SfvbThemeAttributesResponse**](../Model/SfvbThemeAttributesResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `refreshSfvbCommsSendingDomainStatus()`

```php
refreshSfvbCommsSendingDomainStatus($domain): \ultracart\v2\models\SfvbCommsSendingDomain
```

Check a sending domain's verification

Asks Amazon SES again whether an amazon domain's DNS records are in place, and restarts a verification that failed (its records then change).  A mailgun domain comes back as it is; Mailgun checks its own records.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain** | **string**|  |

### Return type

[**\ultracart\v2\models\SfvbCommsSendingDomain**](../Model/SfvbCommsSendingDomain.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `refreshSfvbPage()`

```php
refreshSfvbPage($storefront_oid, $page_refresh_request): \ultracart\v2\models\SfvbPageRefreshResponse
```

Drop one page's cached copy

The next request renders the page fresh.  Use it when a write succeeded, a read shows the new value, and the public page still shows the old one.  Writes normally refresh the pages they affect, so a stale page after a write is a bug worth reporting with its URL.  One page per request.  The response says whether the page had a cached copy and whether anything was dropped.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **page_refresh_request** | [**\ultracart\v2\models\SfvbPageRefreshRequest**](../Model/SfvbPageRefreshRequest.md)| The page to refresh |

### Return type

[**\ultracart\v2\models\SfvbPageRefreshResponse**](../Model/SfvbPageRefreshResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `removeSfvbPageBlogPosts()`

```php
removeSfvbPageBlogPosts($storefront_oid, $path, $page_blog_posts_request): \ultracart\v2\models\SfvbPageBlogPostsResponse
```

Take blog posts off a page

Removes posts by blog_post_oid, at most 500 at a time.  Every oid must be on the page, and one that is not changes nothing.  The posts themselves are not touched.  Always needs sfvb_publish.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **path** | **string**| Page path, for example /blog/ |
 **page_blog_posts_request** | [**\ultracart\v2\models\SfvbPageBlogPostsRequest**](../Model/SfvbPageBlogPostsRequest.md)| Blog posts to take off the page |

### Return type

[**\ultracart\v2\models\SfvbPageBlogPostsResponse**](../Model/SfvbPageBlogPostsResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: `application/json; charset=UTF-8`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `removeSfvbPageItems()`

```php
removeSfvbPageItems($storefront_oid, $path, $page_items_remove_request): \ultracart\v2\models\SfvbPageItemsResponse
```

Take items off a page

Removes items by item id, at most 500 at a time.  Every id must be on the page, and one that is not changes nothing.  The items themselves are not touched.  Refused on a page whose selectors choose its items.  Always needs sfvb_publish.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **path** | **string**| Page path, for example /lp/spring-sale/ |
 **page_items_remove_request** | [**\ultracart\v2\models\SfvbPageItemsRemoveRequest**](../Model/SfvbPageItemsRemoveRequest.md)| Items to take off the page |

### Return type

[**\ultracart\v2\models\SfvbPageItemsResponse**](../Model/SfvbPageItemsResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: `application/json; charset=UTF-8`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `renderSfvbEmail()`

```php
renderSfvbEmail($storefront_oid, $email_uuid, $email_render_request): \ultracart\v2\models\SfvbEmailRenderResponse
```

Render a flow or campaign email without sending it

Renders a flow or campaign email exactly as its send would, and returns the subject, preview text, HTML and text.  Nothing is sent, saved or created.  A unique coupon code, click id and magic link token are placeholders.  A missing footer token, which a send skips the email for, is a warning.  Give cjson to render an unsaved draft of the email container in place of the saved one.  An order must be a test order.  cart_item_ids fills the cart a cart flow email shows.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **email_uuid** | **string**|  |
 **email_render_request** | [**\ultracart\v2\models\SfvbEmailRenderRequest**](../Model/SfvbEmailRenderRequest.md)| What to render the email with |

### Return type

[**\ultracart\v2\models\SfvbEmailRenderResponse**](../Model/SfvbEmailRenderResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `renderSfvbTrackingHtml()`

```php
renderSfvbTrackingHtml($storefront_oid, $slot, $tracking_html_render_request): \ultracart\v2\models\SfvbTrackingHtmlRenderResponse
```

Render the Conversion HTML against a test order

The Conversion HTML as the receipt of that order would inject it: order tokens filled, then Velocity run with $order, $conversion and $formatHelper.  Renders the stored slot, or content when it is sent (a draft, checked as a write is).  Only a test order on this account may be used; a real or unknown order is refused the same way.  Nothing is saved, injected or sent: the receipt's provider pixels, analytics and postbacks do not run, and a token that would write something ([CouponForNewAffiliate=...]) is left as written.  Only the conversion slot renders; tracking HTML is checked by staging it in a preview session.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **slot** | **string**| conversion |
 **tracking_html_render_request** | [**\ultracart\v2\models\SfvbTrackingHtmlRenderRequest**](../Model/SfvbTrackingHtmlRenderRequest.md)| The test order, and optionally a draft |

### Return type

[**\ultracart\v2\models\SfvbTrackingHtmlRenderResponse**](../Model/SfvbTrackingHtmlRenderResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: `application/json; charset=UTF-8`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `renderSfvbTransactionalEmail()`

```php
renderSfvbTransactionalEmail($storefront_oid, $file_name, $email_render_request): \ultracart\v2\models\SfvbEmailRenderResponse
```

Render a transactional email without sending it

Renders a transactional email, such as the order receipt, exactly as it is sent, and returns the subject, HTML and text.  Nothing is sent or saved.  file_name is the template file, such as receipt_html.vm, or the display name.  Give cjson to render an unsaved draft of the email's body container in place of the saved one.  The order must be a test order.  Without one the email renders with a made up order.  For an email that can send a text message, sms is that message for the same order (the saved one, the stock one, or sms_content as a draft) with its length, segments, encoding and any tokens that came out empty; it is sent to no one and its links aren't shortened.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **file_name** | **string**|  |
 **email_render_request** | [**\ultracart\v2\models\SfvbEmailRenderRequest**](../Model/SfvbEmailRenderRequest.md)| What to render the email with |

### Return type

[**\ultracart\v2\models\SfvbEmailRenderResponse**](../Model/SfvbEmailRenderResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `renderSfvbWidgets()`

```php
renderSfvbWidgets($storefront_oid, $theme_oid, $render_request): \ultracart\v2\models\SfvbRenderResponse
```

Render a CJSON node to HTML

Renders one node in the context of a theme and a page.  Unlike compile this is stateful.  Rendering resolves merchant data, so an element bound to an item renders wrongly, and silently, without a context item id.  One node per call, so a node that fails to render fails on its own rather than taking a batch with it, and a failure says why.  By default the node renders as a shopper sees it, with conditions, prices and sale state evaluated against the context item.  Set edit_mode to render every branch the way the builder shows it, for styling content a shopper only sometimes sees.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **theme_oid** | **int**|  |
 **render_request** | [**\ultracart\v2\models\SfvbRenderRequest**](../Model/SfvbRenderRequest.md)| Widgets to render |

### Return type

[**\ultracart\v2\models\SfvbRenderResponse**](../Model/SfvbRenderResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `reserveSfvbWidgetIds()`

```php
reserveSfvbWidgetIds($storefront_oid, $count): \ultracart\v2\models\SfvbWidgetIdsResponse
```

Reserve a block of widget ids

Widget ids are allocated by the server, not invented by the caller.  Reserve a block, then form ids as elementType-number.  This is the single most likely thing to get wrong on a first write.  A POST rather than a GET because it consumes a sequence.  A GET that mutates will eventually be prefetched, retried or cached by something that assumed it was safe.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **count** | **int**|  | [optional]

### Return type

[**\ultracart\v2\models\SfvbWidgetIdsResponse**](../Model/SfvbWidgetIdsResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `resetSfvbI18nMessage()`

```php
resetSfvbI18nMessage($storefront_oid, $key, $if_match, $theme_oid): \ultracart\v2\models\SfvbI18nResetResponse
```

Reset one built-in message

Puts a message back to the template's text.  The merchant's English edit and hand translations stop serving at once and every language falls back to machine translation; the message comes back the next time a page renders it.  A message imported from an older theme's locale file is refused.  Always needs sfvb_publish.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **key** | **string**|  |
 **if_match** | **string**| hash_sha256 from the last read.  Required; 428 when absent, 412 when stale. |
 **theme_oid** | **int**|  | [optional]

### Return type

[**\ultracart\v2\models\SfvbI18nResetResponse**](../Model/SfvbI18nResetResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `resolveSfvbRedirect()`

```php
resolveSfvbRedirect($storefront_oid, $path): \ultracart\v2\models\SfvbRedirectResolveResponse
```

What a shopper gets for a path

Follows the redirect rules for a path exactly as the storefront does and reports each step, the final path, its status and what it lands on (a live page, a hidden page, an item, a 404 or something else).  Read only.  Use it to check every change.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **path** | **string**|  | [optional]

### Return type

[**\ultracart\v2\models\SfvbRedirectResolveResponse**](../Model/SfvbRedirectResolveResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `resolveSfvbRedirectBatch()`

```php
resolveSfvbRedirectBatch($storefront_oid, $redirect_resolve_batch_request): \ultracart\v2\models\SfvbRedirectResolveBatchResponse
```

What a shopper gets for each of many paths

Up to 1,000 paths in one call, each followed through the redirect rules exactly as the single resolve does, with counts of how many redirect and how many end on a 404.  For checking every old URL of a migrated store.  Read only.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **redirect_resolve_batch_request** | [**\ultracart\v2\models\SfvbRedirectResolveBatchRequest**](../Model/SfvbRedirectResolveBatchRequest.md)| The paths |

### Return type

[**\ultracart\v2\models\SfvbRedirectResolveBatchResponse**](../Model/SfvbRedirectResolveBatchResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: `application/json; charset=UTF-8`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `resolveSfvbTemplate()`

```php
resolveSfvbTemplate($storefront_oid, $name, $theme_oid): \ultracart\v2\models\SfvbTemplateResolveResponse
```

Resolve a template name to the file a page renders

A page stores only its template's file name.  This runs the storefront's own template search for that name and returns the file a page naming it renders, relative to the theme.  It also lists the theme's resource paths in search order with every file of that name below each, so a theme copy overriding a shared core copy, or a copy in a snippets folder that is never used, is visible.  exists is false when a page naming the template cannot render.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **name** | **string**| The template file name, such as catalog.vm |
 **theme_oid** | **int**| Resolve in this theme instead of the active theme | [optional]

### Return type

[**\ultracart\v2\models\SfvbTemplateResolveResponse**](../Model/SfvbTemplateResolveResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `revertSfvbContainer()`

```php
revertSfvbContainer($storefront_oid, $owner_type, $owner_object_id, $if_match, $container_revert_request, $container_name): \ultracart\v2\models\SfvbContainerResponse
```

Revert a container stored outside the file system

The restore is itself snapshotted, so a revert can be undone in turn.  Reverting to an entry recorded before the container existed removes it again.  Addressed through the owning container and guarded by If-Match, because a revert overwrites live content just as much as an ordinary write does.  owner_type also says how owner_object_id is read, so a version written by oid can be reverted by merchant item id and the other way round.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **owner_type** | **string**|  |
 **owner_object_id** | **string**|  |
 **if_match** | **string**| CJSON hash of the container being reverted.  Required while the container holds content; 428 when absent, 412 when stale.  Leave it out when the container has been removed, since there is nothing to match. |
 **container_revert_request** | [**\ultracart\v2\models\SfvbContainerRevertRequest**](../Model/SfvbContainerRevertRequest.md)| Version to revert the container to |
 **container_name** | **string**|  | [optional]

### Return type

[**\ultracart\v2\models\SfvbContainerResponse**](../Model/SfvbContainerResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `revertSfvbFile()`

```php
revertSfvbFile($storefront_oid, $if_match, $file_revert_request, $approval_id): \ultracart\v2\models\SfvbFileWriteResponse
```

Revert a storefront file to an earlier version

The revert lands as a new version, so it is itself undoable.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **if_match** | **string**| Content hash of the file being reverted.  Required; 428 when absent, 412 when stale. |
 **file_revert_request** | [**\ultracart\v2\models\SfvbFileRevertRequest**](../Model/SfvbFileRevertRequest.md)| Version to revert the file to |
 **approval_id** | **string**| For a .js or .mjs file, the approval_id of an approved file.put_script request naming this version, and for a .vm or .html file inside a theme, of an approved file.put_template request.  Required for scripts and templates.  See POST /sfvb/approvals. | [optional]

### Return type

[**\ultracart\v2\models\SfvbFileWriteResponse**](../Model/SfvbFileWriteResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `reviewSfvbEmail()`

```php
reviewSfvbEmail($storefront_oid, $email_uuid, $email_review_request): \ultracart\v2\models\SfvbEmail
```

Request a content review of a flow or campaign email

Starts a review the way the admin's Request Review does.  The review runs in the background and no test copy is sent.  The email is marked pending_review at once, and the signed-in user gets the approved or rejected notice, so read the email again for the ruling.  Refused with sfvb.review_not_needed when it doesn't need review, is already waiting for one, or was rejected and not changed since.  An email in a flow triggered by an order or an auto order needs order_id, a test order.  Needs a signed-in user, not an API key alone.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **email_uuid** | **string**|  |
 **email_review_request** | [**\ultracart\v2\models\SfvbEmailReviewRequest**](../Model/SfvbEmailReviewRequest.md)| The test order, for an email in an order-triggered flow |

### Return type

[**\ultracart\v2\models\SfvbEmail**](../Model/SfvbEmail.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `revokeSfvbSecretRequest()`

```php
revokeSfvbSecretRequest($request_id): \ultracart\v2\models\SfvbSecretRequest
```

Revoke a fulfilled request's unused handles

Every handle of the request that no write has used up stops working at once, and its value is deleted.  A handle a write is using right now is left to that write.  Use it when the plan changed, or a handle may have leaked.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **request_id** | **string**|  |

### Return type

[**\ultracart\v2\models\SfvbSecretRequest**](../Model/SfvbSecretRequest.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `searchSfvbFiles()`

```php
searchSfvbFiles($storefront_oid, $search_request): \ultracart\v2\models\SfvbFileSearchResponse
```

Search storefront files

Searches names and, when text is supplied, file contents.  Text search covers text files, including .cjson and .json, and skips binaries such as images, fonts and PDFs.  For a CLI with no local copy this is the only way to answer where something is defined without walking the whole tree.  Results are capped and truncation is always reported.  merge_conflicts true with a theme's path lists the files an upgrade left with unresolved conflicts, as the admin file manager's merge conflicts search does.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **search_request** | [**\ultracart\v2\models\SfvbFileSearchRequest**](../Model/SfvbFileSearchRequest.md)| File search |

### Return type

[**\ultracart\v2\models\SfvbFileSearchResponse**](../Model/SfvbFileSearchResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `searchSfvbLibrary()`

```php
searchSfvbLibrary($storefront_oid, $segment, $search, $page_number, $results_per_page, $label, $external_key): \ultracart\v2\models\SfvbLibraryResponse
```

Search the element library

Known-good CJSON fragments a human already built out of real elements.  This is what a lint warning about a monolithic html element should point at - a warning that names a fragment solving the same problem is an instruction, where a warning on its own is only criticism.  Results are terse; fetch a single entry for its CJSON.  Narrow with a query parameter named after a facet, such as facet_purpose, whose value is the facet name, a colon and one of its options.  Besides element type and author, the facets include purpose, section, industry and style from library/taxonomy, and the search text matches those tags too.  label and external_key narrow to entries on your own merchant account carrying that label or key.  Results follow the same rules as reading one entry, so others see published revisions only.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **segment** | **string**|  | [optional]
 **search** | **string**|  | [optional]
 **page_number** | **int**|  | [optional]
 **results_per_page** | **int**|  | [optional]
 **label** | **string**| Only entries with this label, ignoring case | [optional]
 **external_key** | **string**| Only the entry with exactly this external key | [optional]

### Return type

[**\ultracart\v2\models\SfvbLibraryResponse**](../Model/SfvbLibraryResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `setSfvbLibraryScreenshot()`

```php
setSfvbLibraryScreenshot($storefront_oid, $library_oid, $if_match, $screenshot_request): \ultracart\v2\models\SfvbLibraryEntry
```

Set a library entry's screenshot

Three calls, like the other uploads.  Request an upload URL with files/upload_url/png, PUT the PNG bytes to it, then call this with the key, the sha256 of those bytes and where the image came from.  Owner only, with the draft's hash_sha256 as If-Match.  The PNG must be at most 5 MB and 4096 pixels a side; it is re-encoded, which drops any metadata, and a thumbnail is made from it before this returns.  Capture it with test data only.  A refused image leaves the previous screenshot in place.  Other merchants see a new screenshot only after the next publish, whose review checks it.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **library_oid** | **int**|  |
 **if_match** | **string**| hash_sha256 from the last read.  Required; 428 when absent, 412 when stale. |
 **screenshot_request** | [**\ultracart\v2\models\SfvbLibraryScreenshotRequest**](../Model/SfvbLibraryScreenshotRequest.md)| The staged PNG |

### Return type

[**\ultracart\v2\models\SfvbLibraryEntry**](../Model/SfvbLibraryEntry.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: `application/json; charset=UTF-8`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `shareSfvbLibraryEntry()`

```php
shareSfvbLibraryEntry($storefront_oid, $library_oid, $share_request): \ultracart\v2\models\SfvbLibraryEntry
```

Share a published library entry with a linked account

Owner only, and always needs sfvb_publish.  The merchant must be one share_targets lists, and the entry must have a published revision, which is what the recipient sees.  The published revision is checked again for absolute asset URLs and credentials.  Idempotent.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **library_oid** | **int**|  |
 **share_request** | [**\ultracart\v2\models\SfvbLibraryShareRequest**](../Model/SfvbLibraryShareRequest.md)| The linked account |

### Return type

[**\ultracart\v2\models\SfvbLibraryEntry**](../Model/SfvbLibraryEntry.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: `application/json; charset=UTF-8`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `startSfvbExperiment()`

```php
startSfvbExperiment($storefront_oid, $experiment_start_request, $approval_id): \ultracart\v2\models\SfvbExperiment
```

Start an experiment

type page starts an experiment element already saved in a page body - send path, slot and widget_id, and its name, objective, duration and variations are read from the element with the builder's rules (2 to 5 variations numbered 0 up with no gaps, 3 to 90 days, traffic on all or none adding up to 100).  The new id is written into the element and the body is saved, so pull it again before the next edit.  type url splits visitors between existing pages at router_url, and always ends by itself after duration_days.  Always needs because visitors are split as soon as it starts, and the approval of the person who signed in the CLI - an approved experiment.start request for exactly this start (see POST /sfvb/approvals).


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **experiment_start_request** | [**\ultracart\v2\models\SfvbExperimentStartRequest**](../Model/SfvbExperimentStartRequest.md)| The experiment to start |
 **approval_id** | **string**| The approval_id of an approved experiment.start request for exactly this start.  Required.  See POST /sfvb/approvals. | [optional]

### Return type

[**\ultracart\v2\models\SfvbExperiment**](../Model/SfvbExperiment.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: `application/json; charset=UTF-8`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `testSfvbCommsEmail()`

```php
testSfvbCommsEmail($storefront_oid, $commseq_uuid, $step_uuid, $test_email_request): \ultracart\v2\models\SfvbCommsTestSendResponse
```

Send one test of an email step's email to a user on this account

to_email must be the email address of a user on this account; a test is never sent to customers or anyone else.  It reaches a real inbox and counts against the plan's email quota.  Needs sfvb_publish and the sign-in of a person.  Rate limited per merchant to 10 an hour and 50 a day.  The email render shows the same email without sending it.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **commseq_uuid** | **string**|  |
 **step_uuid** | **string**|  |
 **test_email_request** | [**\ultracart\v2\models\SfvbCommsTestEmailRequest**](../Model/SfvbCommsTestEmailRequest.md)| The email and the recipient |

### Return type

[**\ultracart\v2\models\SfvbCommsTestSendResponse**](../Model/SfvbCommsTestSendResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `testSfvbCommsPostcard()`

```php
testSfvbCommsPostcard($storefront_oid, $commseq_uuid, $step_uuid, $test_postcard_request, $approval_id): \ultracart\v2\models\SfvbCommsTestSendResponse
```

Print and mail one real test postcard

It is printed and mailed at the account's cost and can't be recalled.  mail_card must be true; the postcard proof shows the card without mailing it.  Postcards must be turned on for the account by UltraCart.  Needs sfvb_publish, the sign-in of a person, and an approved postcard.test_mail request for exactly this card and address, with a fresh code every time.  dry_run checks everything and shows the cost.  Rate limited per merchant to 3 an hour and 10 a day.  The answer says whether a card was mailed.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **commseq_uuid** | **string**|  |
 **step_uuid** | **string**|  |
 **test_postcard_request** | [**\ultracart\v2\models\SfvbCommsTestPostcardRequest**](../Model/SfvbCommsTestPostcardRequest.md)| The address and mail_card |
 **approval_id** | **string**| The approval_id of an approved postcard.test_mail request for exactly this card and address.  See POST /sfvb/approvals. | [optional]

### Return type

[**\ultracart\v2\models\SfvbCommsTestSendResponse**](../Model/SfvbCommsTestSendResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `testSfvbCommsSms()`

```php
testSfvbCommsSms($storefront_oid, $commseq_uuid, $step_uuid, $test_sms_request): \ultracart\v2\models\SfvbCommsTestSendResponse
```

Send one test of an SMS step to a user on this account

to_phone must be the cell phone of a user on this account, in E.164 form.  It is billed per segment through the account's Twilio account, from the flow's or campaign's SMS number; with none it is refused.  Needs sfvb_publish and the sign-in of a person.  Rate limited per merchant to 5 an hour and 20 a day.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **commseq_uuid** | **string**|  |
 **step_uuid** | **string**|  |
 **test_sms_request** | [**\ultracart\v2\models\SfvbCommsTestSmsRequest**](../Model/SfvbCommsTestSmsRequest.md)| The recipient |

### Return type

[**\ultracart\v2\models\SfvbCommsTestSendResponse**](../Model/SfvbCommsTestSendResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `unarchiveSfvbUpsellPath()`

```php
unarchiveSfvbUpsellPath($storefront_oid, $upsell_path_oid): \ultracart\v2\models\SfvbUpsellPath
```

Unarchive an upsell path

Brings the path back into the default list.  A path that is switched on is refused, because unarchiving it would start it without approval - disable it, unarchive it, then enable it.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **upsell_path_oid** | **int**|  |

### Return type

[**\ultracart\v2\models\SfvbUpsellPath**](../Model/SfvbUpsellPath.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `unfavoriteSfvbLibraryEntry()`

```php
unfavoriteSfvbLibraryEntry($storefront_oid, $library_oid)
```

Remove a library entry from favorites

Removes the calling user's bookmark.  Idempotent.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **library_oid** | **int**|  |

### Return type

void (empty response body)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `unignoreSfvbNotFoundEntry()`

```php
unignoreSfvbNotFoundEntry($storefront_oid, $not_found_id): \ultracart\v2\models\SfvbNotFoundEntry
```

Stop ignoring a 404 path

The path lists and counts hits again.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **not_found_id** | **string**|  |

### Return type

[**\ultracart\v2\models\SfvbNotFoundEntry**](../Model/SfvbNotFoundEntry.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `unpublishSfvbLibraryEntry()`

```php
unpublishSfvbLibraryEntry($storefront_oid, $library_oid, $unpublish_request): \ultracart\v2\models\SfvbLibraryEntry
```

Narrow who can see a library entry

Sets visibility to shared or private.  Owner only, and always needs sfvb_publish.  Published revisions are kept and storefronts that already installed the entry keep their copies.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **library_oid** | **int**|  |
 **unpublish_request** | [**\ultracart\v2\models\SfvbLibraryPublishRequest**](../Model/SfvbLibraryPublishRequest.md)| The narrower visibility |

### Return type

[**\ultracart\v2\models\SfvbLibraryEntry**](../Model/SfvbLibraryEntry.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: `application/json; charset=UTF-8`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `unshareSfvbLibraryEntry()`

```php
unshareSfvbLibraryEntry($storefront_oid, $library_oid, $merchant_id): \ultracart\v2\models\SfvbLibraryUnshareResult
```

Stop sharing a library entry with an account

Owner only, and always needs sfvb_publish.  Stops further installs by that account.  Its existing installs keep their copies and are listed in the result.  Idempotent, and still works while the library is turned off.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **library_oid** | **int**|  |
 **merchant_id** | **string**|  |

### Return type

[**\ultracart\v2\models\SfvbLibraryUnshareResult**](../Model/SfvbLibraryUnshareResult.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `updateSfvbAffiliateNetwork()`

```php
updateSfvbAffiliateNetwork($storefront_oid, $affiliate_network_oid, $if_match, $affiliate_network_request, $approval_id): \ultracart\v2\models\SfvbAffiliateNetwork
```

Change an affiliate network

A partial update: only the fields sent change.  Send the network's hash_sha256 as If-Match.  Needs sfvb_publish.  Changing the conversion_pixel, or the conversion_type, of a network whose pixel will be used needs an approved affiliate_network.change request for exactly this change (Approval-Id), which UltraCart reviews first.  Other fields, and emptying the pixel, need none.  dry_run says whether it needs one, without saving.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **affiliate_network_oid** | **int**|  |
 **if_match** | **string**| The network&#39;s hash_sha256 from the last read.  428 when absent, 412 when stale. |
 **affiliate_network_request** | [**\ultracart\v2\models\SfvbAffiliateNetworkRequest**](../Model/SfvbAffiliateNetworkRequest.md)| The change |
 **approval_id** | **string**| When the change sets a conversion pixel the network will use, the approval_id of an approved affiliate_network.change request for exactly this change.  See POST /sfvb/approvals. | [optional]

### Return type

[**\ultracart\v2\models\SfvbAffiliateNetwork**](../Model/SfvbAffiliateNetwork.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: `application/json; charset=UTF-8`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `updateSfvbBlogPost()`

```php
updateSfvbBlogPost($storefront_oid, $blog_post_oid, $blog_post_request): \ultracart\v2\models\SfvbBlogPostDetail
```

Change a blog post

Only the fields sent change; tags, when sent, replaces every tag.  The post's images and attributes are left alone.  Publish or unpublish with visibility.  A post that is not a draft before or after the change needs sfvb_publish.  The same content rules as create apply.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **blog_post_oid** | **int**|  |
 **blog_post_request** | [**\ultracart\v2\models\SfvbBlogPostRequest**](../Model/SfvbBlogPostRequest.md)| The fields to change |

### Return type

[**\ultracart\v2\models\SfvbBlogPostDetail**](../Model/SfvbBlogPostDetail.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: `application/json; charset=UTF-8`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `updateSfvbBlogPostTranslationBatch()`

```php
updateSfvbBlogPostTranslationBatch($storefront_oid, $content_translation_batch_request, $approval_id): \ultracart\v2\models\SfvbContentTranslationBatchResponse
```

Store hand translations across many blog posts in one call

Stores exactly the change rows of a dry run, given its plan_hash, each with its current_sha256, the same way the admin's translation dialog saves.  A row whose field gained a hand translation since the dry run is skipped, never overwritten, and one that changed otherwise is skipped as stale.  An apply stops starting new writes after about 40 seconds and answers the rows it did not reach as deferred.  Needs sfvb_publish and the approval of the person who signed in the CLI, an approved content.translation_batch request for exactly these rows in the Approval-Id header.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **content_translation_batch_request** | [**\ultracart\v2\models\SfvbContentTranslationBatchRequest**](../Model/SfvbContentTranslationBatchRequest.md)| The dry run&#39;s change rows and plan_hash |
 **approval_id** | **string**| The approval_id of an approved content.translation_batch request for exactly these rows.  Required.  See POST /sfvb/approvals. | [optional]

### Return type

[**\ultracart\v2\models\SfvbContentTranslationBatchResponse**](../Model/SfvbContentTranslationBatchResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: `application/json; charset=UTF-8`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `updateSfvbCampaign()`

```php
updateSfvbCampaign($storefront_oid, $campaign_uuid, $if_match, $campaign_write_request): \ultracart\v2\models\SfvbCampaign
```

Change a campaign

A field left out keeps its value; memberships replaces the whole set.  The status is never changed here.  Send the hash_sha256 you read as If-Match.  A scheduled, sending or sent campaign needs sfvb_publish, and a change to a scheduled one applies to the send that is coming.  notes lists any emails a sending domain change put back to needing review.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **campaign_uuid** | **string**|  |
 **if_match** | **string**| hash_sha256 from the last read.  Required; 428 when absent, 412 when stale. |
 **campaign_write_request** | [**\ultracart\v2\models\SfvbCampaignWriteRequest**](../Model/SfvbCampaignWriteRequest.md)| The fields to change |

### Return type

[**\ultracart\v2\models\SfvbCampaign**](../Model/SfvbCampaign.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `updateSfvbCommsCampaignFolder()`

```php
updateSfvbCommsCampaignFolder($storefront_oid, $folder_uuid, $if_match, $folder_write_request): \ultracart\v2\models\SfvbCommsSequenceFolderResponse
```

Rename a campaign folder

Send the folder's hash_sha256 as If-Match.  A folder the admin made itself (system_generated) can't be renamed here.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **folder_uuid** | **string**|  |
 **if_match** | **string**| The folder&#39;s hash_sha256 from the last read.  Required; 428 when absent, 412 when stale. |
 **folder_write_request** | [**\ultracart\v2\models\SfvbCommsFolderWriteRequest**](../Model/SfvbCommsFolderWriteRequest.md)| The new name |

### Return type

[**\ultracart\v2\models\SfvbCommsSequenceFolderResponse**](../Model/SfvbCommsSequenceFolderResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `updateSfvbCommsFlowFolder()`

```php
updateSfvbCommsFlowFolder($storefront_oid, $folder_uuid, $if_match, $folder_write_request): \ultracart\v2\models\SfvbCommsSequenceFolderResponse
```

Rename a flow folder

Send the folder's hash_sha256 as If-Match.  A folder the admin made itself (system_generated) can't be renamed here.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **folder_uuid** | **string**|  |
 **if_match** | **string**| The folder&#39;s hash_sha256 from the last read.  Required; 428 when absent, 412 when stale. |
 **folder_write_request** | [**\ultracart\v2\models\SfvbCommsFolderWriteRequest**](../Model/SfvbCommsFolderWriteRequest.md)| The new name |

### Return type

[**\ultracart\v2\models\SfvbCommsSequenceFolderResponse**](../Model/SfvbCommsSequenceFolderResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `updateSfvbCommsFolder()`

```php
updateSfvbCommsFolder($storefront_oid, $folder_uuid, $if_match, $folder_write_request): \ultracart\v2\models\SfvbCommsFolderResponse
```

Rename a list and segment folder

Send the folder's hash_sha256 as If-Match.  A folder the admin made itself (system_generated) can't be renamed here.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **folder_uuid** | **string**|  |
 **if_match** | **string**| The folder&#39;s hash_sha256 from the last read.  Required; 428 when absent, 412 when stale. |
 **folder_write_request** | [**\ultracart\v2\models\SfvbCommsFolderWriteRequest**](../Model/SfvbCommsFolderWriteRequest.md)| The new name |

### Return type

[**\ultracart\v2\models\SfvbCommsFolderResponse**](../Model/SfvbCommsFolderResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `updateSfvbCommsList()`

```php
updateSfvbCommsList($storefront_oid, $list_uuid, $if_match, $list_write_request): \ultracart\v2\models\SfvbCommsListResponse
```

Change an email list's name, folder or public settings

A field left out stays as it is; an empty folder_uuid or public_description clears it.  Send the list's hash_sha256 as If-Match; the change applies only while the name, folder and public settings are still what was read.  The members and member count are never changed here.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **list_uuid** | **string**|  |
 **if_match** | **string**| The list&#39;s hash_sha256 from the last read.  Required; 428 when absent, 412 when stale. |
 **list_write_request** | [**\ultracart\v2\models\SfvbCommsListWriteRequest**](../Model/SfvbCommsListWriteRequest.md)| The fields to change |

### Return type

[**\ultracart\v2\models\SfvbCommsListResponse**](../Model/SfvbCommsListResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `updateSfvbCommsSegment()`

```php
updateSfvbCommsSegment($storefront_oid, $segment_uuid, $if_match, $segment_write_request, $approval_id): \ultracart\v2\models\SfvbCommsSegmentResponse
```

Change a segment's name, rule or folder

A field left out stays as it is.  Send the segment's hash_sha256 as If-Match; the change applies only while the name, rule and folder are still what was read.  A changed rule is checked as on a create and starts a rebuild.  Changing the rule of a segment a live campaign or flow uses needs sfvb_publish and an approved segment.update approval (Approval-Id); a name or folder change, or a segment nothing live uses, needs neither.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **segment_uuid** | **string**|  |
 **if_match** | **string**| The segment&#39;s hash_sha256 from the last read.  Required; 428 when absent, 412 when stale. |
 **segment_write_request** | [**\ultracart\v2\models\SfvbCommsSegmentWriteRequest**](../Model/SfvbCommsSegmentWriteRequest.md)| The fields to change |
 **approval_id** | **string**| When the rule changes and a live campaign or flow uses the segment, the approval_id of an approved segment.update request for this change.  See POST /sfvb/approvals. | [optional]

### Return type

[**\ultracart\v2\models\SfvbCommsSegmentResponse**](../Model/SfvbCommsSegmentResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `updateSfvbCommsSendingDomain()`

```php
updateSfvbCommsSendingDomain($domain, $sending_domain): \ultracart\v2\models\SfvbCommsSendingDomain
```

Update a sending domain

Only a mailgun domain's mailgun_api_key can change.  Send it as a secret handle made for the domain to replace it, or as the mask it was read with to keep it.  A new key sets up UltraCart's webhooks again with it; if Mailgun refuses, nothing is saved and the handle is given back unused.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain** | **string**|  |
 **sending_domain** | [**\ultracart\v2\models\SfvbCommsSendingDomain**](../Model/SfvbCommsSendingDomain.md)| The changes |

### Return type

[**\ultracart\v2\models\SfvbCommsSendingDomain**](../Model/SfvbCommsSendingDomain.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: `application/json; charset=UTF-8`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `updateSfvbCommsSettings()`

```php
updateSfvbCommsSettings($storefront_oid, $if_match, $comms_settings_update_request, $approval_id): \ultracart\v2\models\SfvbCommsSettingsResponse
```

Change a storefront's communications settings

A field left out stays as it is.  A return address change needs sfvb_write and If-Match.  A change to the default marketing or transactional sender, or the default SMS number, also needs sfvb_publish and an approved comms_settings.update request for exactly this change.  A sending domain must be on this account and the SMS number on one of its Twilio accounts.  dry_run checks and shows the change without writing or using an approval.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **if_match** | **string**| The settings&#39; hash_sha256 from the last read.  Required; 428 when absent, 412 when stale. |
 **comms_settings_update_request** | [**\ultracart\v2\models\SfvbCommsSettingsUpdateRequest**](../Model/SfvbCommsSettingsUpdateRequest.md)| The settings to change |
 **approval_id** | **string**| The approval_id of an approved comms_settings.update request for exactly this change, when a sender or the SMS number changes.  See POST /sfvb/approvals. | [optional]

### Return type

[**\ultracart\v2\models\SfvbCommsSettingsResponse**](../Model/SfvbCommsSettingsResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `updateSfvbCommsTwilioAccount()`

```php
updateSfvbCommsTwilioAccount($twilio_account): \ultracart\v2\models\SfvbCommsTwilioAccountResponse
```

Update the Twilio account

Changes the account's Twilio account.  Leave a field out to keep it.  Send auth_token as the mask it was read with to keep it, or as a secret handle made for the account SID to replace it.  A new account_sid needs a new auth_token with it.  A new token is checked with Twilio and UltraCart's API key, TwiML apps and voice encryption key are made again; if Twilio refuses, nothing is saved and the handle is given back unused.  phone_numbers, when sent, replaces the list.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **twilio_account** | [**\ultracart\v2\models\SfvbCommsTwilioAccount**](../Model/SfvbCommsTwilioAccount.md)| The changes |

### Return type

[**\ultracart\v2\models\SfvbCommsTwilioAccountResponse**](../Model/SfvbCommsTwilioAccountResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: `application/json; charset=UTF-8`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `updateSfvbCoupon()`

```php
updateSfvbCoupon($coupon_oid, $coupon_write, $approval_id): \ultracart\v2\models\SfvbCouponResponse
```

Change a coupon

Replaces the whole coupon with the one sent, in the coupon REST API's shape, with that API's checks; its type can't change, and every item id must name an item exactly as stored.  hash_sha256 must be the one the coupon was read with, and a coupon changed since is refused with 409 sfvb.version_conflict.  Shoppers get the new discount at once, and auto orders that carry the code from their next rebill.  Needs Edit Users or Manage Marketing on the UltraCart user, and an approved coupon.update request for exactly this body in the Approval-Id header.  The change is recorded in the coupon's history.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **coupon_oid** | **int**| The coupon. |
 **coupon_write** | [**\ultracart\v2\models\SfvbCouponWrite**](../Model/SfvbCouponWrite.md)| The coupon and the hash_sha256 it was read with |
 **approval_id** | **string**| The approval_id of an approved coupon.update request for exactly this coupon and body.  Required.  See POST /sfvb/approvals. | [optional]

### Return type

[**\ultracart\v2\models\SfvbCouponResponse**](../Model/SfvbCouponResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: `application/json; charset=UTF-8`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `updateSfvbCouponItemBatch()`

```php
updateSfvbCouponItemBatch($coupon_item_batch_request, $approval_id): \ultracart\v2\models\SfvbCouponItemBatchResponse
```

Change items across coupons in one call

Applies exactly the change coupons of a dry run, given its plan_hash, each with its coupon_oid and current_sha256, and the same prefix and operations.  Only the items in the coupons' discount groups change.  A coupon changed since the dry run is skipped as stale and never overwritten, and a coupon that cannot be saved does not stop the others.  Each coupon written is recorded in its history.  Needs Edit Users or Manage Marketing on the UltraCart user, and an approved coupon.item_batch request for exactly this plan in the Approval-Id header.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **coupon_item_batch_request** | [**\ultracart\v2\models\SfvbCouponItemBatchRequest**](../Model/SfvbCouponItemBatchRequest.md)| The dry run&#39;s change coupons, operations and plan_hash |
 **approval_id** | **string**| The approval_id of an approved coupon.item_batch request for exactly this plan.  Required.  See POST /sfvb/approvals. | [optional]

### Return type

[**\ultracart\v2\models\SfvbCouponItemBatchResponse**](../Model/SfvbCouponItemBatchResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: `application/json; charset=UTF-8`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `updateSfvbEmail()`

```php
updateSfvbEmail($storefront_oid, $email_uuid, $if_match, $email_update_request): \ultracart\v2\models\SfvbEmail
```

Change a flow or campaign email's subject or preview text

A field left out keeps its value.  Each is 5 to 150 characters on one line.  Send the hash_sha256 you read as If-Match.  An email in a sending flow or campaign needs as a body push does.  The merchant's content review rule applies, so an email waiting for review or rejected goes back to needing review.  An email suspended for spam is refused with sfvb.email_suspended.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **email_uuid** | **string**|  |
 **if_match** | **string**| hash_sha256 from the last read.  Required; 428 when absent, 412 when stale. |
 **email_update_request** | [**\ultracart\v2\models\SfvbEmailUpdateRequest**](../Model/SfvbEmailUpdateRequest.md)| The subject or preview text to change |

### Return type

[**\ultracart\v2\models\SfvbEmail**](../Model/SfvbEmail.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `updateSfvbFlow()`

```php
updateSfvbFlow($storefront_oid, $flow_uuid, $if_match, $flow_write_request): \ultracart\v2\models\SfvbFlow
```

Change a flow

A field left out keeps its value.  The trigger changes only while the flow is off (sfvb.flow_trigger_live otherwise), and customers already in the flow continue.  The status is never changed here.  Send the hash_sha256 you read as If-Match.  A flow that is enrolling customers needs sfvb_publish.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **flow_uuid** | **string**|  |
 **if_match** | **string**| hash_sha256 from the last read.  Required; 428 when absent, 412 when stale. |
 **flow_write_request** | [**\ultracart\v2\models\SfvbFlowWriteRequest**](../Model/SfvbFlowWriteRequest.md)| The fields to change |

### Return type

[**\ultracart\v2\models\SfvbFlow**](../Model/SfvbFlow.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `updateSfvbFlowStatus()`

```php
updateSfvbFlowStatus($storefront_oid, $flow_uuid, $if_match, $flow_status_request): \ultracart\v2\models\SfvbFlow
```

Turn a flow on or off

active enrolls customers as they trigger the flow from now on, and they receive its emails.  inactive stops new enrollments.  Always needs sfvb_publish.  Send the hash_sha256 you read as If-Match.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **flow_uuid** | **string**|  |
 **if_match** | **string**| hash_sha256 from the last read.  Required; 428 when absent, 412 when stale. |
 **flow_status_request** | [**\ultracart\v2\models\SfvbFlowStatusRequest**](../Model/SfvbFlowStatusRequest.md)| The status to set |

### Return type

[**\ultracart\v2\models\SfvbFlow**](../Model/SfvbFlow.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `updateSfvbItemAttributeBatch()`

```php
updateSfvbItemAttributeBatch($storefront_oid, $item_attribute_batch_request, $approval_id): \ultracart\v2\models\SfvbItemAttributeBatchResponse
```

Change attributes across many items in one call

Applies exactly the change rows of a dry run, given its plan_hash, each with its merchant_item_oid and current_sha256.  Each item is saved once with all of its rows; a row whose value changed since the dry run is skipped as stale and never overwritten, and an item that cannot be saved does not stop the others.  Only the named attributes change.  Needs sfvb_publish and the approval of the person who signed in the CLI, an approved item.attribute_batch request for exactly these rows in the Approval-Id header.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **item_attribute_batch_request** | [**\ultracart\v2\models\SfvbItemAttributeBatchRequest**](../Model/SfvbItemAttributeBatchRequest.md)| The dry run&#39;s change rows and plan_hash |
 **approval_id** | **string**| The approval_id of an approved item.attribute_batch request for exactly these rows.  Required.  See POST /sfvb/approvals. | [optional]

### Return type

[**\ultracart\v2\models\SfvbItemAttributeBatchResponse**](../Model/SfvbItemAttributeBatchResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: `application/json; charset=UTF-8`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `updateSfvbItemDefaultPage()`

```php
updateSfvbItemDefaultPage($storefront_oid, $item_default_page_request, $approval_id): \ultracart\v2\models\SfvbItemDefaultPageResponse
```

Move items' default (canonical) pages

Applies the dry run's ready rows with their rows_sha256 under an approved item.default_page request for exactly those rows.  Each item's default moves to the named page on this storefront only; every page assignment stays, and nothing else on the item changes.  A row whose pages changed since the dry run is skipped as stale, and one failed row doesn't stop the others.  Each row is read back; it answers updated with previous_default_path, so the change can be undone, or failed.  Needs sfvb_publish when items are live.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **item_default_page_request** | [**\ultracart\v2\models\SfvbItemDefaultPageRequest**](../Model/SfvbItemDefaultPageRequest.md)| The dry run&#39;s ready rows and rows_sha256 |
 **approval_id** | **string**| The approval_id of an approved item.default_page request for exactly these rows.  Required.  See POST /sfvb/approvals. | [optional]

### Return type

[**\ultracart\v2\models\SfvbItemDefaultPageResponse**](../Model/SfvbItemDefaultPageResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: `application/json; charset=UTF-8`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `updateSfvbItemTranslationBatch()`

```php
updateSfvbItemTranslationBatch($storefront_oid, $item_translation_batch_request, $approval_id): \ultracart\v2\models\SfvbItemTranslationBatchResponse
```

Store hand translations across many items in one call

Stores exactly the change rows of a dry run, given its plan_hash, each with its merchant_item_oid and current_sha256, the same way the item editor's translation dialog saves.  A row whose field gained a hand translation since the dry run is skipped, never overwritten, and one that changed otherwise is skipped as stale.  A row that cannot be stored does not stop the others.  An apply stops starting new writes after about 40 seconds and answers the rows it did not reach as deferred, unchanged, to send again as a new batch.  A translation belongs to the item, so it shows on every storefront of the account that renders the item; the storefront in the path only decides which languages are enabled.  Needs Edit Items, sfvb_publish and the approval of the person who signed in the CLI, an approved item.translation_batch request for exactly these rows in the Approval-Id header.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **item_translation_batch_request** | [**\ultracart\v2\models\SfvbItemTranslationBatchRequest**](../Model/SfvbItemTranslationBatchRequest.md)| The dry run&#39;s change rows and plan_hash |
 **approval_id** | **string**| The approval_id of an approved item.translation_batch request for exactly these rows.  Required.  See POST /sfvb/approvals. | [optional]

### Return type

[**\ultracart\v2\models\SfvbItemTranslationBatchResponse**](../Model/SfvbItemTranslationBatchResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: `application/json; charset=UTF-8`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `updateSfvbLibraryEntry()`

```php
updateSfvbLibraryEntry($storefront_oid, $library_oid, $if_match, $library_entry): \ultracart\v2\models\SfvbLibraryEntry
```

Update a library entry's draft

A full replace of the draft's fields.  Owner only.  Send the hash_sha256 you read as If-Match.  Every save increments revision_number; nothing other merchants see changes until the draft is published.  A changed fragment is re-scanned and its images copied again, and screenshot_stale tells you to retake the screenshot.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **library_oid** | **int**|  |
 **if_match** | **string**| hash_sha256 from the last read.  Required; 428 when absent, 412 when stale. |
 **library_entry** | [**\ultracart\v2\models\SfvbLibraryEntryRequest**](../Model/SfvbLibraryEntryRequest.md)| The whole entry |

### Return type

[**\ultracart\v2\models\SfvbLibraryEntry**](../Model/SfvbLibraryEntry.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: `application/json; charset=UTF-8`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `updateSfvbPageTranslationBatch()`

```php
updateSfvbPageTranslationBatch($storefront_oid, $content_translation_batch_request, $approval_id): \ultracart\v2\models\SfvbContentTranslationBatchResponse
```

Store hand translations across many pages in one call

Stores exactly the change rows of a dry run, given its plan_hash, each with its current_sha256, the same way the admin's translation dialog saves.  A row whose field gained a hand translation since the dry run is skipped, never overwritten, and one that changed otherwise is skipped as stale.  An apply stops starting new writes after about 40 seconds and answers the rows it did not reach as deferred.  Needs sfvb_publish and the approval of the person who signed in the CLI, an approved content.translation_batch request for exactly these rows in the Approval-Id header.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **content_translation_batch_request** | [**\ultracart\v2\models\SfvbContentTranslationBatchRequest**](../Model/SfvbContentTranslationBatchRequest.md)| The dry run&#39;s change rows and plan_hash |
 **approval_id** | **string**| The approval_id of an approved content.translation_batch request for exactly these rows.  Required.  See POST /sfvb/approvals. | [optional]

### Return type

[**\ultracart\v2\models\SfvbContentTranslationBatchResponse**](../Model/SfvbContentTranslationBatchResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: `application/json; charset=UTF-8`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `updateSfvbRedirect()`

```php
updateSfvbRedirect($storefront_oid, $redirect_id, $if_match, $redirect_request): \ultracart\v2\models\SfvbRedirectResponse
```

Change a redirect rule

Changes the source, target or note, and can turn an admin rule into a 301.  Fields left out keep their value.  A changed source or target is checked like a new rule.  Send the hash_sha256 you read as If-Match.  Always needs sfvb_publish.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **redirect_id** | **int**|  |
 **if_match** | **string**| hash_sha256 from the last read.  428 when absent, 412 when stale. |
 **redirect_request** | [**\ultracart\v2\models\SfvbRedirectRequest**](../Model/SfvbRedirectRequest.md)| The request |

### Return type

[**\ultracart\v2\models\SfvbRedirectResponse**](../Model/SfvbRedirectResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: `application/json; charset=UTF-8`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `updateSfvbSearchFacets()`

```php
updateSfvbSearchFacets($storefront_oid, $search_facets_request, $if_match): \ultracart\v2\models\SfvbSearchFacetsResponse
```

Change the storefront's faceted search configuration

A partial update.  Turn facets on or off, change their headings, and replace the Cost facet's price breaks; facets left out and every other search setting are unchanged.  Facets cannot be reordered - the order is fixed.  Turning facets on or off, or changing the price breaks, starts a search index rebuild, reported in rebuild.  dry_run checks the change and reports it, and the rebuild it would start, without saving.  Needs because facets show on every search and category page at once.  Changes are limited to 30 an hour and 100 a day per storefront, and those that start a rebuild to 6 an hour and 20 a day (429, nothing saved).


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **search_facets_request** | [**\ultracart\v2\models\SfvbSearchFacetsRequest**](../Model/SfvbSearchFacetsRequest.md)| The facets and price breaks to change |
 **if_match** | **string**| hash_sha256 from the last read.  Required unless dry_run; 428 when absent, 412 when stale. | [optional]

### Return type

[**\ultracart\v2\models\SfvbSearchFacetsResponse**](../Model/SfvbSearchFacetsResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: `application/json; charset=UTF-8`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `updateSfvbSequenceStep()`

```php
updateSfvbSequenceStep($storefront_oid, $sequence_uuid, $step_uuid, $if_match, $sequence_step_update_request, $approval_id): \ultracart\v2\models\SfvbSequenceStepUpdateResponse
```

Change one step's settings or audience filter

Replaces the step's settings (config_json), its audience filter (filter_profile_equation_json), or both.  Nothing else about the step or the sequence changes.  Send the step's hash_sha256 as If-Match; the write only lands if the step is still what you read.  An email step's audience filter changes here, but not its settings.  Experiment, resend, webhook, begin, end, continue and merge steps are refused.  On a post_card step only disabled, name and info change, and not its filter.  A sequence whose campaign or flow is live needs sfvb_publish.  Turning a post_card step on, live or not, needs an approved sequence_step.enable_postcard approval (Approval-Id): once on, it mails printed cards whenever the campaign or flow runs.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **sequence_uuid** | **string**|  |
 **step_uuid** | **string**|  |
 **if_match** | **string**| The step&#39;s hash_sha256 from the last read.  Required; 428 when absent, 412 when stale. |
 **sequence_step_update_request** | [**\ultracart\v2\models\SfvbSequenceStepUpdateRequest**](../Model/SfvbSequenceStepUpdateRequest.md)| The settings, the filter, or both |
 **approval_id** | **string**| When the change turns a post_card step on, the approval_id of an approved sequence_step.enable_postcard request for this step.  See POST /sfvb/approvals. | [optional]

### Return type

[**\ultracart\v2\models\SfvbSequenceStepUpdateResponse**](../Model/SfvbSequenceStepUpdateResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `updateSfvbSiteSeo()`

```php
updateSfvbSiteSeo($storefront_oid, $if_match, $site_seo_request, $approval_id): \ultracart\v2\models\SfvbSiteSeo
```

Change a storefront's search engine settings

A partial update of Canonical Links, Schema.org and Prevent Indexing.  Send the hash_sha256 you read as If-Match.  dry_run reports each change, whether it needs approval and whether that approval needs a fresh code, without saving.  Turning Canonical Links or Schema.org on needs no approval.  Turning either off, or turning Prevent Indexing on or off, needs an approved site_seo.change request for exactly this change (Approval-Id), and turning Prevent Indexing on asks for an authenticator code even inside an approval session.  Always needs because the settings apply to every page as soon as they are saved.  The admin saves the whole storefront, so a merchant with the screen open can still overwrite a change made here.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **if_match** | **string**| The hash_sha256 from the last read.  428 when absent, 412 when stale. |
 **site_seo_request** | [**\ultracart\v2\models\SfvbSiteSeoRequest**](../Model/SfvbSiteSeoRequest.md)| The switches to change |
 **approval_id** | **string**| When the change turns Canonical Links or Schema.org off, or turns Prevent Indexing on or off, the approval_id of an approved site_seo.change request for this change.  See POST /sfvb/approvals. | [optional]

### Return type

[**\ultracart\v2\models\SfvbSiteSeo**](../Model/SfvbSiteSeo.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: `application/json; charset=UTF-8`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `updateSfvbSmartAttribution()`

```php
updateSfvbSmartAttribution($storefront_oid, $if_match, $smart_attribution_request, $approval_id): \ultracart\v2\models\SfvbSmartAttribution
```

Change a storefront's Smart Attribution configuration

A partial update of the mode, model, global split and lookback.  platforms, when sent, replaces the whole list.  The global split must total exactly 1 and the lookback is 7 to 365.  On an unconfigured storefront it creates the configuration.  Send the hash_sha256 you read as If-Match.  Needs and when the mode is active or the change makes it active, an approved smart_attribution.change request for exactly this change (Approval-Id), because active mode decides which conversions each platform is sent.  A change that stores what is already stored returns the configuration unchanged and uses no approval.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **if_match** | **string**| hash_sha256 from the Smart Attribution read.  428 when absent, 412 when stale. |
 **smart_attribution_request** | [**\ultracart\v2\models\SfvbSmartAttributionRequest**](../Model/SfvbSmartAttributionRequest.md)| The change |
 **approval_id** | **string**| When the mode is or becomes active, the approval_id of an approved smart_attribution.change request for this change.  See POST /sfvb/approvals. | [optional]

### Return type

[**\ultracart\v2\models\SfvbSmartAttribution**](../Model/SfvbSmartAttribution.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: `application/json; charset=UTF-8`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `updateSfvbTrackingAdvanced()`

```php
updateSfvbTrackingAdvanced($storefront_oid, $if_match, $tracking_advanced_request): \ultracart\v2\models\SfvbTrackingSettingsResponse
```

Change a storefront's advanced conversion settings

A partial update.  Fields left out keep their value, and a text setting is cleared by naming it in unset.  URLs are a path starting with / or an absolute http or https URL, and one over its limit is refused rather than cut short.  The currency must be one the read lists.  The order hash secret key cannot be changed here.  Every field is checked before any is written.  Send the advanced hash_sha256 you read as If-Match.  dry_run reports the changes without saving.  Always needs because the settings apply to shoppers as soon as they are saved.  The admin saves the whole tab, so a merchant with it open can still overwrite a change made here.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **if_match** | **string**| The advanced hash_sha256 from the last read.  428 when absent, 412 when stale. |
 **tracking_advanced_request** | [**\ultracart\v2\models\SfvbTrackingAdvancedRequest**](../Model/SfvbTrackingAdvancedRequest.md)| The settings to change |

### Return type

[**\ultracart\v2\models\SfvbTrackingSettingsResponse**](../Model/SfvbTrackingSettingsResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: `application/json; charset=UTF-8`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `updateSfvbTrackingHtml()`

```php
updateSfvbTrackingHtml($storefront_oid, $slot, $if_match, $tracking_html_request, $approval_id): \ultracart\v2\models\SfvbTrackingHtml
```

Write one custom tracking HTML slot

Replaces the whole slot, at most 256 KB.  Content the storefront's templates may not use is refused with its lines.  Send the slot's hash_sha256 as If-Match.  Needs sfvb_publish.  Any HTML but an empty string needs an approved tracking_html.put request for exactly this content (Approval-Id), which UltraCart reviews first.  An empty string empties the slot without one.  dry_run says whether the write needs one, without saving.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **slot** | **string**| tracking or conversion |
 **if_match** | **string**| The slot&#39;s hash_sha256 from the last read.  428 when absent, 412 when stale. |
 **tracking_html_request** | [**\ultracart\v2\models\SfvbTrackingHtmlRequest**](../Model/SfvbTrackingHtmlRequest.md)| The content |
 **approval_id** | **string**| For any content but an empty string, the approval_id of an approved tracking_html.put request for exactly this content.  See POST /sfvb/approvals. | [optional]

### Return type

[**\ultracart\v2\models\SfvbTrackingHtml**](../Model/SfvbTrackingHtml.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: `application/json; charset=UTF-8`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `updateSfvbTrackingPrivacy()`

```php
updateSfvbTrackingPrivacy($storefront_oid, $if_match, $tracking_privacy_request): \ultracart\v2\models\SfvbTrackingSettingsResponse
```

Change a storefront's privacy rules

A partial update.  Each rule named is set to all, eea, non_us or off, and rules left out keep their value.  Every rule is checked before any is written.  Send the privacy hash_sha256 you read as If-Match.  dry_run reports the changes without saving.  Always needs because the rules apply to shoppers as soon as they are saved.  The admin saves the whole tab, so a merchant with it open can still overwrite a change made here.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **if_match** | **string**| The privacy hash_sha256 from the last read.  428 when absent, 412 when stale. |
 **tracking_privacy_request** | [**\ultracart\v2\models\SfvbTrackingPrivacyRequest**](../Model/SfvbTrackingPrivacyRequest.md)| The rules to change |

### Return type

[**\ultracart\v2\models\SfvbTrackingSettingsResponse**](../Model/SfvbTrackingSettingsResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: `application/json; charset=UTF-8`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `updateSfvbTrackingProvider()`

```php
updateSfvbTrackingProvider($storefront_oid, $provider, $if_match, $tracking_provider_request, $approval_id): \ultracart\v2\models\SfvbTrackingProvider
```

Change one tracking provider

A partial update of the provider's fields, secrets (as secret handles), consent gate, events and, for google_analytics, wholesale account numbers.  Every value is checked for its field's type before anything is written.  Send the provider's hash_sha256 as If-Match.  dry_run reports the changes without saving.  Needs sfvb_publish.  Turning the provider on, loosening its consent gate, or turning on Google Tag Gateway (which also needs accept_cost true) needs an approved tracking_provider.change request for exactly this change (Approval-Id).  OAuth connections are made in the admin.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **provider** | **string**|  |
 **if_match** | **string**| The provider&#39;s hash_sha256 from the last read.  428 when absent, 412 when stale. |
 **tracking_provider_request** | [**\ultracart\v2\models\SfvbTrackingProviderRequest**](../Model/SfvbTrackingProviderRequest.md)| The change |
 **approval_id** | **string**| When the change turns the provider on, loosens its consent gate or turns on Google Tag Gateway, the approval_id of an approved tracking_provider.change request for this change.  See POST /sfvb/approvals. | [optional]

### Return type

[**\ultracart\v2\models\SfvbTrackingProvider**](../Model/SfvbTrackingProvider.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: `application/json; charset=UTF-8`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `updateSfvbTransactionalEmail()`

```php
updateSfvbTransactionalEmail($storefront_oid, $file_name, $if_match, $transactional_email_update_request, $approval_id): \ultracart\v2\models\SfvbTransactionalEmailResponse
```

Change a transactional email's subject, delivery options, sender or text message

A field left out stays as it is.  It goes to every matching order from the moment it is saved, so every change needs the email's hash_sha256 as If-Match, and an approved transactional_email.update request for exactly this change (params.path the template file).  dry_run checks and shows the change without writing or using an approval.  Delivery options are named by name.  A sender change reaches every storefront on the same screen branding theme, and is refused for one that sends through the merchant's own mail server.  sms_content may use only the email's own tokens.  sms_phone_number must be on the account's Twilio account.  Turning sms_enabled on with no number uses the storefront's SMS number, and with no message saves the stock one.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **file_name** | **string**|  |
 **if_match** | **string**| The email&#39;s hash_sha256 from the last read.  Required; 428 when absent, 412 when stale. |
 **transactional_email_update_request** | [**\ultracart\v2\models\SfvbTransactionalEmailUpdateRequest**](../Model/SfvbTransactionalEmailUpdateRequest.md)| The fields to change |
 **approval_id** | **string**| The approval_id of an approved transactional_email.update request for exactly this change.  See POST /sfvb/approvals. | [optional]

### Return type

[**\ultracart\v2\models\SfvbTransactionalEmailResponse**](../Model/SfvbTransactionalEmailResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `updateSfvbUpsellOffer()`

```php
updateSfvbUpsellOffer($storefront_oid, $upsell_offer_oid, $if_match, $upsell_offer): \ultracart\v2\models\SfvbUpsellOffer
```

Update an upsell offer

A full replace.  Send back the whole offer you read, changed, with its hash_sha256 in If-Match.  Read only fields are ignored and a writable field left out is cleared.  Changing an offer that is switched on, or changing upsell_item_id_javascript or offsite_content_url, needs sfvb_publish.  An update cannot switch an offer on; that is the enable call, which needs approval.  Settings the API does not show, such as the offer's screenshots, are kept.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **upsell_offer_oid** | **int**|  |
 **if_match** | **string**| hash_sha256 from the last read.  Required; 428 when absent, 412 when stale. |
 **upsell_offer** | [**\ultracart\v2\models\SfvbUpsellOffer**](../Model/SfvbUpsellOffer.md)| The whole offer |

### Return type

[**\ultracart\v2\models\SfvbUpsellOffer**](../Model/SfvbUpsellOffer.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: `application/json; charset=UTF-8`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `updateSfvbUpsellPath()`

```php
updateSfvbUpsellPath($storefront_oid, $upsell_path_oid, $if_match, $upsell_path): \ultracart\v2\models\SfvbUpsellPath
```

Update an upsell path

A full replace.  Send back the whole path you read, changed, with its hash_sha256 in If-Match.  Read only fields are ignored and a writable field left out is cleared.  Order and archived keep their stored values; change them with the move, archive and unarchive calls.  Changing a running path needs sfvb_publish.  An update cannot switch a path on; that is the enable call, which needs approval.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **upsell_path_oid** | **int**|  |
 **if_match** | **string**| hash_sha256 from the last read.  Required; 428 when absent, 412 when stale. |
 **upsell_path** | [**\ultracart\v2\models\SfvbUpsellPath**](../Model/SfvbUpsellPath.md)| The whole path |

### Return type

[**\ultracart\v2\models\SfvbUpsellPath**](../Model/SfvbUpsellPath.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: `application/json; charset=UTF-8`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `updateSfvbUtmShortcode()`

```php
updateSfvbUtmShortcode($storefront_oid, $shortcode_oid, $if_match, $utm_shortcode_request): \ultracart\v2\models\SfvbUtmShortcode
```

Change a UTM shortcode

A partial update.  Fields left out keep their value, and an empty string clears a value.  A changed code is checked like a new one.  The creation date is kept.  Send the hash_sha256 you read as If-Match.  Needs sfvb_publish, because links already in emails and ads that use the code are attributed differently from now on.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **shortcode_oid** | **int**|  |
 **if_match** | **string**| The shortcode&#39;s hash_sha256 from the last read.  428 when absent, 412 when stale. |
 **utm_shortcode_request** | [**\ultracart\v2\models\SfvbUtmShortcodeRequest**](../Model/SfvbUtmShortcodeRequest.md)| The change |

### Return type

[**\ultracart\v2\models\SfvbUtmShortcode**](../Model/SfvbUtmShortcode.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: `application/json; charset=UTF-8`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `uploadSfvbFile()`

```php
uploadSfvbFile($storefront_oid, $file_upload_request, $if_match): \ultracart\v2\models\SfvbFileWriteResponse
```

Store a binary asset that was already uploaded

The second half of the two step upload.  The bytes are fetched from the key, checked against the extension they claim to be, and written exactly as a text write is - so the same If-Match precondition, the same read only refusal and the same publish gate apply.  An SVG is sanitized before it is stored.  Writing outside /themes/ requires sfvb_publish, because anything served off the storefront root is live by definition.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **file_upload_request** | [**\ultracart\v2\models\SfvbFileUploadRequest**](../Model/SfvbFileUploadRequest.md)| Where to store the uploaded bytes |
 **if_match** | **string**| Content hash from the last read.  Required when the file already exists; 428 when absent, 412 when stale. | [optional]

### Return type

[**\ultracart\v2\models\SfvbFileWriteResponse**](../Model/SfvbFileWriteResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `validateSfvbCjson()`

```php
validateSfvbCjson($validate_request): \ultracart\v2\models\SfvbValidationResponse
```

Validate CJSON

Runs the structural schema, the contextual business rules for the destination owner type, and the quality lint.  A document that fails returns HTTP 200 with valid false rather than a transport error - the request was well formed, the document was not.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **validate_request** | [**\ultracart\v2\models\SfvbValidateRequest**](../Model/SfvbValidateRequest.md)| CJSON to validate |

### Return type

[**\ultracart\v2\models\SfvbValidationResponse**](../Model/SfvbValidationResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `validateSfvbCommsRuler()`

```php
validateSfvbCommsRuler($storefront_oid, $ruler_validate_request): \ultracart\v2\models\SfvbCommsRulerValidateResponse
```

Check an Event Ruler pattern for an Is in BigQuery segment rule

Compiles the pattern the way an Is in BigQuery segment rule's bigquery_ruler is checked, and says whether it is valid and, if not, why.  An invalid pattern is a 200 with valid false.  Nothing is read or saved.  A segment create or update refuses a rule whose pattern doesn't compile, or whose bigquery_table_id isn't project.dataset.table.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **ruler_validate_request** | [**\ultracart\v2\models\SfvbCommsRulerValidateRequest**](../Model/SfvbCommsRulerValidateRequest.md)| The pattern to check |

### Return type

[**\ultracart\v2\models\SfvbCommsRulerValidateResponse**](../Model/SfvbCommsRulerValidateResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `validateSfvbVelocity()`

```php
validateSfvbVelocity($storefront_oid, $theme_oid, $velocity_validate_request): \ultracart\v2\models\SfvbValidationResponse
```

Validate a Velocity template against a theme

Theme scoped rather than stateless.  Validation builds a theme template context and evaluates against it.  Also applies the template sandbox, so an agent learns the rule before a write fails.


### Example


(No example for this operation).


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_oid** | **int**|  |
 **theme_oid** | **int**|  |
 **velocity_validate_request** | [**\ultracart\v2\models\SfvbVelocityValidateRequest**](../Model/SfvbVelocityValidateRequest.md)| Velocity template to validate |

### Return type

[**\ultracart\v2\models\SfvbValidationResponse**](../Model/SfvbValidationResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
