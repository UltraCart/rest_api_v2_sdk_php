# ultracart\v2\OauthApi

All URIs are relative to https://secure.ultracart.com/rest/v2.

Method | HTTP request | Description
------------- | ------------- | -------------
[**oauthAccessToken()**](OauthApi.md#oauthAccessToken) | **POST** /oauth/token | Exchange authorization code for access token.
[**oauthDeviceAuthorize()**](OauthApi.md#oauthDeviceAuthorize) | **POST** /oauth/device/authorize | Initiate a device authorization flow.
[**oauthMe()**](OauthApi.md#oauthMe) | **GET** /oauth/me | Identify the merchant account this access token belongs to.
[**oauthRevoke()**](OauthApi.md#oauthRevoke) | **POST** /oauth/revoke | Revoke this OAuth application.


## `oauthAccessToken()`

```php
oauthAccessToken($client_id, $grant_type, $code, $redirect_uri, $refresh_token, $device_code): \ultracart\v2\models\OauthTokenResponse
```

Exchange authorization code for access token.

The final leg in the OAuth process which exchanges the specified access token for the access code needed to make API calls.


### Example

```php
<?php

use ultracart\v2\api\OauthApi;

ini_set('display_errors', 1);

require_once '../vendor/autoload.php';
require_once '../constants.php';

/*


The first step in implementing an OAuth authorization to your UltraCart Developer Application is
creating a Client ID and Secret.  See the following doc for instructions on doing so:
https://ultracart.atlassian.net/wiki/spaces/ucdoc/pages/3488907265/Developer+Applications+-+Creating+a+Client+ID+and+Secret+for+an+OAuth+Application

The second step is to construct an authorize url for your customers to follow and authorize your application.
See the oauthAuthorize.php for an example on constructing that url.

This method, OAuth.oauthAccessToken() will be called from within your redirect script, i.e. that web page the
customer is redirected to by UltraCart after successfully authorizing your application.

This example illustrates how to retrieve the code parameter and exchange it for an access_token and refresh_token.

Once you have your Client ID and Secret created, our OAuth security follows the industry standards.
1. Construct an authorize url for your customers.
2. Your customers will follow the link and authorize your application.
3. Store their oauth credentials as best fits your application.

Parameters this script should expect:
code -> used to exchange for an access token
state -> whatever you passed in your authorize url
error -> if you have a problem with your application configure.  Possible values are:
    invalid_request -> your authorize url has expired
    access_denied -> user said 'no' and did not grant access.

Parameters you will use to retrieve a token:
code -> the value provided as a query parameter from UltraCart, required if grant_type is 'authorization_code'
client_id -> your client id (see doc link at top of this file)
grant_type -> 'authorization_code' or 'refresh_token'
redirect_url -> The URI that you redirect the browser to start the authorization process
refresh_token -> if grant_type = 'refresh_token', you have to provide the refresh token.  makes sense, yes?

See OauthTokenResponse for fields that are returned from this call.
All SDKs have the same field names with slight differences in capitalization and underscores.
https://github.com/UltraCart/rest_api_v2_sdk_csharp/blob/master/src/com.ultracart.admin.v2/Model/OauthTokenResponse.cs

 */

$clientId = "5e31ce86e17f02015a35257c47151544";  // this is given to you when you create your application (see the doc link above)
$grant_type = "authorization_code";
$redirect_url = "https://www.mywebsite.com/oauth/redirect_here.php";
$state = "denmark";  // this is whatever you used when you created your authorize url (see oauthAuthorize.php)

$code = filter_input(INPUT_GET, 'code', FILTER_SANITIZE_STRING);
$refresh_token = null;

$oauth_api = OauthApi::usingApiKey(Constants::API_KEY, Constants::MAX_RETRY_SECONDS, Constants::VERIFY_SSL, Constants::DEBUG);
$api_response = $oauth_api->oauthAccessToken($clientId, $grant_type, $code, $redirect_url, $refresh_token);

// $api_response is an OauthTokenResponse object.
var_dump($api_response);
$refresh_token = $api_response->getRefreshToken();
$expires_in = $api_response->getExpiresIn();
```


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **client_id** | **string**| The OAuth application client_id. |
 **grant_type** | **string**| Type of grant |
 **code** | **string**| Authorization code received back from the browser redirect | [optional]
 **redirect_uri** | **string**| The URI that you redirect the browser to start the authorization process | [optional]
 **refresh_token** | **string**| The refresh token received during the original grant_type&#x3D;authorization_code that can be used to return a new access token | [optional]
 **device_code** | **string**| The device code received from /oauth/device/authorize | [optional]

### Return type

[**\ultracart\v2\models\OauthTokenResponse**](../Model/OauthTokenResponse.md)

### Authorization

[ultraCartBrowserApiKey](../../README.md#ultraCartBrowserApiKey), [ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: `application/x-www-form-urlencoded`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `oauthDeviceAuthorize()`

```php
oauthDeviceAuthorize($client_id, $scope): \ultracart\v2\models\OauthDeviceAuthorizationResponse
```

Initiate a device authorization flow.

Initiates the device authorization flow by returning a device code and user code. The device displays the user code to the merchant, who visits the verification URI to approve the request. RFC 8628.


### Example

```php
<?php

ini_set('display_errors', 1);

/*

oauthDeviceAuthorize starts an RFC 8628 device authorization flow for your UltraCart Developer
Application.  Use it for devices or tools that cannot host a browser redirect (command line tools,
desktop apps, hardware).

1. oauthDeviceAuthorize -> returns a device_code and a user_code.
2. Display the user_code to the merchant, who visits verification_uri (or verification_uri_complete)
   and approves the request.
3. Poll oauthAccessToken with grant_type 'urn:ietf:params:oauth:grant-type:device_code' and the
   device_code, waiting 'interval' seconds between attempts, until an access token is issued.

Parameters:
client_id -> your OAuth application client_id (see the doc link below).
scope -> the application-level scope, for example 'crm' or 'ultraship'.

Caveats:
- This call creates a pending device authorization on the server.  The device_code and user_code
  expire after expires_in seconds.

The first step in implementing an OAuth authorization to your UltraCart Developer Application is
creating a Client ID and Secret.  See the following doc for instructions on doing so:
https://ultracart.atlassian.net/wiki/spaces/ucdoc/pages/3488907265/Developer+Applications+-+Creating+a+Client+ID+and+Secret+for+an+OAuth+Application

 */

use ultracart\v2\api\OauthApi;

require_once '../vendor/autoload.php';
require_once '../samples.php';

$client_id = '5e31ce86e17f02015a35257c47151544'; // this is given to you when you create your application (see the doc link above)
$scope = 'crm';

$oauth_api = OauthApi::usingApiKey(Constants::API_KEY, Constants::MAX_RETRY_SECONDS, Constants::VERIFY_SSL, Constants::DEBUG);

$api_response = $oauth_api->oauthDeviceAuthorize($client_id, $scope);

// $api_response is an OauthDeviceAuthorizationResponse object.
$device_code = $api_response->getDeviceCode(); // keep this private, you poll oauthAccessToken with it
$user_code = $api_response->getUserCode(); // show this to the merchant
$verification_uri = $api_response->getVerificationUri();
$verification_uri_complete = $api_response->getVerificationUriComplete(); // the uri with the user code pre-filled
$expires_in = $api_response->getExpiresIn(); // seconds until the codes expire
$interval = $api_response->getInterval(); // minimum seconds to wait between polling requests

echo "Visit $verification_uri and enter the code $user_code\n";
echo "Or visit $verification_uri_complete\n";
```


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **client_id** | **string**| The OAuth application client_id. |
 **scope** | **string**| The application-level scope (e.g., crm, ultraship). |

### Return type

[**\ultracart\v2\models\OauthDeviceAuthorizationResponse**](../Model/OauthDeviceAuthorizationResponse.md)

### Authorization

[ultraCartBrowserApiKey](../../README.md#ultraCartBrowserApiKey), [ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: `application/x-www-form-urlencoded`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `oauthMe()`

```php
oauthMe()
```

Identify the merchant account this access token belongs to.

Returns the UltraCart merchant account that authorized your application, along with the permissions that were granted.  Call it immediately after exchanging your authorization code so you can display the connected account to your user and map it within your own system.  Any OAuth access token may call this endpoint regardless of the permissions it holds.  The granted permissions are the ones the merchant approved, which may be narrower than the permissions your application currently requests, because permissions are recorded when the merchant authorizes and do not change afterwards.  If you add a permission to your application, already connected merchants keep the permissions they originally approved until they authorize again, so read this list rather than assuming your application's configured permissions.


### Example

```php
<?php

ini_set('display_errors', 1);

/*

oauthMe identifies the UltraCart merchant account that authorized your Developer Application, along
with the permissions that were granted.  Call it right after exchanging your authorization code (see
oauthAccessToken.php) so you can show the connected account to your user and map it in your system.

This call takes no parameters and is read-only.

Caveats:
- This endpoint requires an OAuth access token.  Any OAuth access token may call it regardless of the
  permissions it holds.  A simple API key is not accepted, so configure your api client with the
  access token returned by oauthAccessToken before calling it.
- The granted permissions are the ones the merchant approved when they authorized your application.
  They may be narrower than what your application requests today, so read this list rather than
  assuming your configured permissions.
- The SDK declares no response model for this call, so the method returns nothing.  The JSON body is
  only visible in the raw HTTP response.

The first step in implementing an OAuth authorization to your UltraCart Developer Application is
creating a Client ID and Secret.  See the following doc for instructions on doing so:
https://ultracart.atlassian.net/wiki/spaces/ucdoc/pages/3488907265/Developer+Applications+-+Creating+a+Client+ID+and+Secret+for+an+OAuth+Application

 */

use ultracart\v2\api\OauthApi;

require_once '../vendor/autoload.php';
require_once '../samples.php';

$oauth_api = OauthApi::usingApiKey(Constants::API_KEY, Constants::MAX_RETRY_SECONDS, Constants::VERIFY_SSL, Constants::DEBUG);

$oauth_api->oauthMe();

echo 'oauthMe call succeeded.';
```


### Parameters

This endpoint does not need any parameter.

### Return type

void (empty response body)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `oauthRevoke()`

```php
oauthRevoke($client_id, $token): \ultracart\v2\models\OauthRevokeSuccessResponse
```

Revoke this OAuth application.

Revokes the OAuth application associated with the specified client_id and token.


### Example

```php
<?php

use ultracart\v2\api\OauthApi;

ini_set('display_errors', 1);

require_once '../vendor/autoload.php';
require_once '../constants.php';

/*

This is a last feature of the UltraCart OAuth Security Implementation.
oauthRevoke is used to kill an access token.
Call this method when a customer desires to terminate using your Developer Application.


The first step in implementing an OAuth authorization to your UltraCart Developer Application is
creating a Client ID and Secret.  See the following doc for instructions on doing so:
https://ultracart.atlassian.net/wiki/spaces/ucdoc/pages/3488907265/Developer+Applications+-+Creating+a+Client+ID+and+Secret+for+an+OAuth+Application

 */

$clientId = "5e31ce86e17f02015a35257c47151544";  // this is given to you when you create your application (see the doc link above)
$accessToken = "123456789012345678901234567890"; // this is stored by your application somewhere somehow.

$oauth_api = OauthApi::usingApiKey(Constants::API_KEY, Constants::MAX_RETRY_SECONDS, Constants::VERIFY_SSL, Constants::DEBUG);
$api_response = $oauth_api->oauthRevoke($clientId, $accessToken);

// $api_response is an OauthRevokeSuccessResponse object.
var_dump($api_response);
$successful = $api_response->getSuccessful();
$message = $api_response->getMessage();
```


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **client_id** | **string**| The OAuth application client_id. |
 **token** | **string**| The OAuth access token or refresh token that is to be revoked. |

### Return type

[**\ultracart\v2\models\OauthRevokeSuccessResponse**](../Model/OauthRevokeSuccessResponse.md)

### Authorization

[ultraCartBrowserApiKey](../../README.md#ultraCartBrowserApiKey), [ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: `application/x-www-form-urlencoded`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
