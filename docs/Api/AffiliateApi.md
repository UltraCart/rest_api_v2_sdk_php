# ultracart\v2\AffiliateApi

All URIs are relative to https://secure.ultracart.com/rest/v2.

Method | HTTP request | Description
------------- | ------------- | -------------
[**deleteAffiliate()**](AffiliateApi.md#deleteAffiliate) | **DELETE** /affiliate/affiliates/{affiliate_oid} | Delete an affiliate
[**getAffiliate()**](AffiliateApi.md#getAffiliate) | **GET** /affiliate/affiliates/{affiliate_oid} | Retrieve an affiliate
[**getAffiliatesByQuery()**](AffiliateApi.md#getAffiliatesByQuery) | **POST** /affiliate/affiliates/query | Retrieve affiliates
[**getClicksByQuery()**](AffiliateApi.md#getClicksByQuery) | **POST** /affiliate/clicks/query | Retrieve clicks
[**getLedgersByQuery()**](AffiliateApi.md#getLedgersByQuery) | **POST** /affiliate/ledgers/query | Retrieve ledger entries
[**insertAffiliate()**](AffiliateApi.md#insertAffiliate) | **POST** /affiliate/affiliates | Insert an affiliate
[**sendAffiliateWelcomeEmail()**](AffiliateApi.md#sendAffiliateWelcomeEmail) | **POST** /affiliate/affiliates/{affiliate_oid}/welcome_email | Send a welcome email to an affiliate
[**updateAffiliate()**](AffiliateApi.md#updateAffiliate) | **PUT** /affiliate/affiliates/{affiliate_oid} | Update an affiliate


## `deleteAffiliate()`

```php
deleteAffiliate($affiliate_oid)
```

Delete an affiliate

Delete an affiliate on the UltraCart account.  The affiliate is disabled within the active affiliate program; their ledger and click history is preserved.


### Example

```php
<?php

ini_set('display_errors', 1);

/*
 * deleteAffiliate disables an affiliate within the active affiliate program (a soft delete).  The
 * affiliate's click and ledger history is preserved; they simply stop appearing in the default
 * active-only listings.
 *
 * To stay self-contained this sample first inserts a throwaway affiliate, then deletes it using the
 * oid returned from the insert.  In your own code you would already have the oid.
 */

require_once '../vendor/autoload.php';
require_once '../samples.php';

use ultracart\v2\models\Affiliate;

$affiliate_api = Samples::getAffiliateApi();

// Insert an affiliate so we have something to delete.
$affiliate = new Affiliate();
$affiliate->setFirstName('Delete');
$affiliate->setLastName('Sample');
$affiliate->setEmail('delete.sample@example.com');
$affiliate->setStatus('Active');

$affiliate_oid = $affiliate_api->insertAffiliate($affiliate)->getAffiliate()->getAffiliateOid();
echo "Inserted temporary affiliate, oid = " . $affiliate_oid . "\n";

// Now disable (soft delete) it.
$affiliate_api->deleteAffiliate($affiliate_oid);
echo "Deleted (disabled) affiliate oid = " . $affiliate_oid . "\n";
```


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **affiliate_oid** | **int**| The affiliate oid to delete. |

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

## `getAffiliate()`

```php
getAffiliate($affiliate_oid, $_expand): \ultracart\v2\models\AffiliateResponse
```

Retrieve an affiliate

Retrieves a single affiliate using the specified affiliate oid.


### Example

```php
<?php

ini_set('display_errors', 1);

/*
 * getAffiliate retrieves a single affiliate by its oid.  Use the optional _expand parameter to
 * control which child objects are returned.
 *
 * To stay self-contained this sample first queries for an affiliate, then re-reads that affiliate
 * by its oid.  In your own code you would already have the oid.
 */

require_once '../vendor/autoload.php';
require_once '../samples.php';

use ultracart\v2\models\AffiliateQuery;

$affiliate_api = Samples::getAffiliateApi();

// Find an affiliate to read.
$query = new AffiliateQuery();
$query->setStatus('Active');
$affiliates = $affiliate_api->getAffiliatesByQuery($query, 1, 0, 'affiliate_oid')->getAffiliates();

if (count($affiliates) === 0) {
    echo "No affiliates found to retrieve.  Run insertAffiliate.php first.\n";
    return;
}

$affiliate_oid = $affiliates[0]->getAffiliateOid();

$api_response = $affiliate_api->getAffiliate($affiliate_oid);
$affiliate = $api_response->getAffiliate();

echo "Affiliate oid " . $affiliate->getAffiliateOid() . "\n";
echo "  Name:   " . $affiliate->getFirstName() . " " . $affiliate->getLastName() . "\n";
echo "  Email:  " . $affiliate->getEmail() . "\n";
echo "  Status: " . $affiliate->getStatus() . "\n";
```


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **affiliate_oid** | **int**| The affiliate oid to retrieve. |
 **_expand** | **string**| The object expansion to perform on the result.  See documentation for examples | [optional]

### Return type

[**\ultracart\v2\models\AffiliateResponse**](../Model/AffiliateResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getAffiliatesByQuery()`

```php
getAffiliatesByQuery($affiliate_query, $_limit, $_offset, $_sort): \ultracart\v2\models\AffiliatesResponse
```

Retrieve affiliates

Retrieves a group of affiliates from the account based on a query object.  If no parameters are specified, the API call will fail with a bad request error.  Always specify some parameters to limit the scope of the affiliates returned to ones you are truly interested in.  You will need to make multiple API calls in order to retrieve the entire result set since this API performs result set pagination.


### Example

```php
<?php

ini_set('display_errors', 1);

/*
 * getAffiliatesByQuery returns the affiliates that match the supplied criteria.  Every field on the
 * AffiliateQuery is optional, but you must supply at least one; an empty query returns a 400 bad
 * request.  The call also takes limit, offset, and sort parameters for paging the result set.
 *
 * This sample searches for active affiliates and prints the first page of results.
 */

require_once '../vendor/autoload.php';
require_once '../samples.php';

use ultracart\v2\models\AffiliateQuery;

$affiliate_api = Samples::getAffiliateApi();

$query = new AffiliateQuery();
$query->setStatus('Active');

$limit = 100;
$offset = 0;
$sort = 'affiliate_oid';

$api_response = $affiliate_api->getAffiliatesByQuery($query, $limit, $offset, $sort);

$affiliates = $api_response->getAffiliates();
echo "Found " . count($affiliates) . " active affiliate(s)\n";

foreach ($affiliates as $affiliate) {
    echo "  oid " . $affiliate->getAffiliateOid()
        . " - " . $affiliate->getFirstName() . " " . $affiliate->getLastName()
        . " <" . $affiliate->getEmail() . ">\n";
}
```


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **affiliate_query** | [**\ultracart\v2\models\AffiliateQuery**](../Model/AffiliateQuery.md)| Affiliate query |
 **_limit** | **int**| The maximum number of records to return on this one API call. (Maximum 200) | [optional] [default to 100]
 **_offset** | **int**| Pagination of the record set.  Offset is a zero based index. | [optional] [default to 0]
 **_sort** | **string**| The sort order of the affiliates.  See Sorting documentation for examples of using multiple values and sorting by ascending and descending. | [optional]

### Return type

[**\ultracart\v2\models\AffiliatesResponse**](../Model/AffiliatesResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getClicksByQuery()`

```php
getClicksByQuery($click_query, $_limit, $_offset, $_expand): \ultracart\v2\models\AffiliateClicksResponse
```

Retrieve clicks

Retrieves a group of clicks from the account based on a query object.  If no parameters are specified, the API call will fail with a bad request error.  Always specify some parameters to limit the scope of the clicks returned to ones you are truly interested in.  You will need to make multiple API calls in order to retrieve the entire result set since this API performs result set pagination.


### Example

```php
<?php // Please see the README.md in this directory for an explanation on why there are no samples here.
```


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **click_query** | [**\ultracart\v2\models\AffiliateClickQuery**](../Model/AffiliateClickQuery.md)| Click query |
 **_limit** | **int**| The maximum number of records to return on this one API call. (Maximum 10000) | [optional] [default to 10000]
 **_offset** | **int**| Pagination of the record set.  Offset is a zero based index. | [optional] [default to 0]
 **_expand** | **string**| The object expansion to perform on the result.  Only option is link. | [optional]

### Return type

[**\ultracart\v2\models\AffiliateClicksResponse**](../Model/AffiliateClicksResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getLedgersByQuery()`

```php
getLedgersByQuery($ledger_query, $_limit, $_offset, $_expand): \ultracart\v2\models\AffiliateLedgersResponse
```

Retrieve ledger entries

Retrieves a group of ledger entries from the account based on a query object.  If no parameters are specified, the API call will fail with a bad request error.  Always specify some parameters to limit the scope of the ledgers returned to ones you are truly interested in.  You will need to make multiple API calls in order to retrieve the entire result set since this API performs result set pagination.


### Example

```php
<?php // Please see the README.md in this directory for an explanation on why there are no samples here.
```


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ledger_query** | [**\ultracart\v2\models\AffiliateLedgerQuery**](../Model/AffiliateLedgerQuery.md)| Ledger query |
 **_limit** | **int**| The maximum number of records to return on this one API call. (Maximum 200) | [optional] [default to 100]
 **_offset** | **int**| Pagination of the record set.  Offset is a zero based index. | [optional] [default to 0]
 **_expand** | **string**| The object expansion to perform on the result.  Only option is link. | [optional]

### Return type

[**\ultracart\v2\models\AffiliateLedgersResponse**](../Model/AffiliateLedgersResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `insertAffiliate()`

```php
insertAffiliate($affiliate, $send_welcome_email, $_expand): \ultracart\v2\models\AffiliateResponse
```

Insert an affiliate

Insert an affiliate on the UltraCart account.  The affiliate is created within the merchant's active affiliate program.


### Example

```php
<?php

ini_set('display_errors', 1);

/*
 * insertAffiliate creates a single affiliate within the merchant's active affiliate program.  Only
 * a handful of fields are required to get started; the rest default sensibly (status defaults to
 * Active).
 *
 * This sample inserts a new affiliate and prints the oid assigned by the server.
 */

require_once '../vendor/autoload.php';
require_once '../samples.php';

use ultracart\v2\models\Affiliate;

$affiliate_api = Samples::getAffiliateApi();

$affiliate = new Affiliate();
$affiliate->setFirstName('Sample');
$affiliate->setLastName('Affiliate');
$affiliate->setCompanyName('Sample Affiliate LLC');
$affiliate->setEmail('sample.affiliate@example.com');
$affiliate->setCity('Atlanta');
$affiliate->setState('GA');
$affiliate->setPostalCode('30303');
$affiliate->setCountryCode('US');
$affiliate->setStatus('Active');

$api_response = $affiliate_api->insertAffiliate($affiliate);
$created = $api_response->getAffiliate();

echo "Inserted affiliate, oid = " . $created->getAffiliateOid() . "\n";
echo "  " . $created->getFirstName() . " " . $created->getLastName()
    . " <" . $created->getEmail() . ">\n";
```


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **affiliate** | [**\ultracart\v2\models\Affiliate**](../Model/Affiliate.md)| Affiliate to insert |
 **send_welcome_email** | **bool**| Whether to send a welcome email to the affiliate after it is created.  Defaults to false. | [optional] [default to false]
 **_expand** | **string**| The object expansion to perform on the result.  See documentation for examples | [optional]

### Return type

[**\ultracart\v2\models\AffiliateResponse**](../Model/AffiliateResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: `application/json; charset=UTF-8`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `sendAffiliateWelcomeEmail()`

```php
sendAffiliateWelcomeEmail($affiliate_oid)
```

Send a welcome email to an affiliate

Sends a welcome email to the specified affiliate using the welcome letter configured on the merchant's active affiliate program.


### Example

```php
<?php

ini_set('display_errors', 1);

/*
 * sendAffiliateWelcomeEmail sends a welcome email to the specified affiliate using the welcome letter
 * configured on the merchant's active affiliate program.  The only parameter is the affiliate oid.
 * Nothing is returned on success.
 *
 * Caveats:
 * - This sends a real email to the affiliate's email address every time it is called.
 * - Requires the affiliate_write permission.
 * - If you are creating a new affiliate, insertAffiliate accepts an optional $send_welcome_email flag
 *   that does the same thing as part of the insert.
 *
 * Replace the affiliate oid below with one of your own.  To find one, call getAffiliatesByQuery.
 */

require_once '../vendor/autoload.php';
require_once '../samples.php';

$affiliate_api = Samples::getAffiliateApi();

$affiliate_oid = 94822;

$affiliate_api->sendAffiliateWelcomeEmail($affiliate_oid);
echo "Welcome email sent to affiliate oid = " . $affiliate_oid . "\n";
```


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **affiliate_oid** | **int**| The affiliate oid to send the welcome email to. |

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

## `updateAffiliate()`

```php
updateAffiliate($affiliate_oid, $affiliate, $_expand): \ultracart\v2\models\AffiliateResponse
```

Update an affiliate

Update an affiliate on the UltraCart account.  This is a full replacement of the affiliate; omitted fields are reset to their defaults, with the exception of password which is only changed when supplied.


### Example

```php
<?php

ini_set('display_errors', 1);

/*
 * updateAffiliate replaces an existing affiliate.  This is a full replacement (PUT): any field you
 * omit is reset to its default, with the single exception of password, which is left unchanged when
 * not supplied.  The safe pattern is therefore get -> modify -> update.
 *
 * To stay self-contained this sample first inserts an affiliate, then updates its company name.
 */

require_once '../vendor/autoload.php';
require_once '../samples.php';

use ultracart\v2\models\Affiliate;

$affiliate_api = Samples::getAffiliateApi();

// Insert one so we have something to update.
$affiliate = new Affiliate();
$affiliate->setFirstName('Update');
$affiliate->setLastName('Sample');
$affiliate->setEmail('update.sample@example.com');
$affiliate->setStatus('Active');

$affiliate_oid = $affiliate_api->insertAffiliate($affiliate)->getAffiliate()->getAffiliateOid();
echo "Inserted affiliate oid = " . $affiliate_oid . "\n";

// Re-read it, change a field, and write the whole object back.
$existing = $affiliate_api->getAffiliate($affiliate_oid)->getAffiliate();
$existing->setCompanyName('Updated Company Name LLC');

$updated = $affiliate_api->updateAffiliate($affiliate_oid, $existing)->getAffiliate();

echo "Updated affiliate oid = " . $updated->getAffiliateOid() . "\n";
echo "  Company is now: " . $updated->getCompanyName() . "\n";
```


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **affiliate_oid** | **int**| The affiliate oid to update. |
 **affiliate** | [**\ultracart\v2\models\Affiliate**](../Model/Affiliate.md)| Affiliate to update |
 **_expand** | **string**| The object expansion to perform on the result.  See documentation for examples | [optional]

### Return type

[**\ultracart\v2\models\AffiliateResponse**](../Model/AffiliateResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: `application/json; charset=UTF-8`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
