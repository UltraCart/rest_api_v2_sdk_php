# ultracart\v2\BulkApi

All URIs are relative to https://secure.ultracart.com/rest/v2.

Method | HTTP request | Description
------------- | ------------- | -------------
[**bulkCancelJob()**](BulkApi.md#bulkCancelJob) | **DELETE** /bulk/{object}/{job_id} | Request cancellation of a bulk job
[**bulkGenerateUploadUrl()**](BulkApi.md#bulkGenerateUploadUrl) | **POST** /bulk/{object}/upload-url | Generate a presigned upload URL for a bulk payload
[**bulkGetJob()**](BulkApi.md#bulkGetJob) | **GET** /bulk/{object}/{job_id} | Retrieve a bulk job&#39;s status and counts
[**bulkGetJobRecords()**](BulkApi.md#bulkGetJobRecords) | **GET** /bulk/{object}/{job_id}/records | Paginate a bulk job&#39;s per-record results
[**bulkListJobs()**](BulkApi.md#bulkListJobs) | **GET** /bulk/{object} | List bulk jobs for the calling merchant
[**bulkSubmitJob()**](BulkApi.md#bulkSubmitJob) | **POST** /bulk/{object} | Submit a bulk job


## `bulkCancelJob()`

```php
bulkCancelJob($object, $job_id)
```

Request cancellation of a bulk job

Queued jobs cancel immediately (200). In-progress jobs finalize as cancelled between records (202); already-processed records stand.


### Example

```php
<?php

ini_set('display_errors', 1);

/*
    bulkCancelJob requests cancellation of a bulk job.
    WARNING: this changes data.  The job stops processing and cannot be resumed.

    Parameters:
        object  - required.  The bulk object type the job was submitted under: 'order' or 'customer'.
        job_id  - required.  The job id returned by bulkSubmitJob or bulkListJobs.

    Behavior:
        - A queued job is cancelled immediately (HTTP 200).
        - An in_progress job is finalized as cancelled between records (HTTP 202).  Records that were
          already processed are NOT rolled back; they stand.
        - Only queued or in_progress jobs can be cancelled.  A job that already reached a terminal
          status (succeeded, partial_success, failed, cancelled) cannot be cancelled.

    There is no response body.  Call bulkGetJob afterwards to confirm the job reached 'cancelled'.
 */

use ultracart\v2\ApiException;

require_once '../vendor/autoload.php';
require_once '../samples.php';

$bulk_api = Samples::getBulkApi();

$object_type = 'customer';
// Replace with the id of a queued or in_progress job.  Find one with bulkListJobs.php using status 'queued'.
$job_id = 'uc-bulk-134c10e4f8a8406d819ea39de246298c';

echo '<html lang="en"><body><pre>';

try {
    $bulk_api->bulkCancelJob($object_type, $job_id);
    echo 'Cancellation requested for job ' . $job_id . "\n";
} catch (ApiException $e) {
    echo 'An error occurred: ' . $e->getMessage() . "\n";
    echo $e->getResponseBody() . "\n";
}

echo '</pre></body></html>';
```


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **object** | **string**| Object type |
 **job_id** | **string**| The bulk job id |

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

## `bulkGenerateUploadUrl()`

```php
bulkGenerateUploadUrl($object): \ultracart\v2\models\BulkUploadUrlResponse
```

Generate a presigned upload URL for a bulk payload

Returns a presigned S3 PUT URL the merchant uploads NDJSON to, plus the s3_key to pass to submit.


### Example

```php
<?php

ini_set('display_errors', 1);

/*
    bulkGenerateUploadUrl is step one of every bulk job.  It returns a presigned S3 PUT URL that you
    upload your NDJSON payload to, plus the s3_key you pass to bulkSubmitJob afterwards.

    Parameters:
        object  - required.  The bulk object type the payload will contain: 'order' or 'customer'.

    Response fields:
        upload_url   - presigned S3 URL.  Upload with a plain HTTP PUT (Content-Type: application/x-ndjson).
                       The URL carries its own auth, so the PUT does NOT go through the SDK.
        s3_key       - opaque reference to pass back as BulkJobRequest s3_key on bulkSubmitJob.
        expires_at   - the upload URL stops working after this time.
        max_records  - the most NDJSON lines a single job may contain.

    The payload is NDJSON: one minified JSON object per line, LF separated, UTF-8, no array wrapper.
    Each line also carries a top-level _merchant_record_id used for de-duplication.

    Calling this endpoint does not change any data, but it does issue a new upload slot each time.
    See bulkImportOrders.php and bulkUpsertCustomers.php for the complete upload, submit and poll flow.
 */

use ultracart\v2\ApiException;

require_once '../vendor/autoload.php';
require_once '../samples.php';

$bulk_api = Samples::getBulkApi();

$object_type = 'customer';

echo '<html lang="en"><body><pre>';

try {
    $api_response = $bulk_api->bulkGenerateUploadUrl($object_type);

    echo 'upload_url=' . $api_response->getUploadUrl() . "\n";
    echo 's3_key=' . $api_response->getS3Key() . "\n";
    echo 'expires_at=' . $api_response->getExpiresAt() . "\n";
    echo 'max_records=' . $api_response->getMaxRecords() . "\n";
} catch (ApiException $e) {
    echo 'An error occurred: ' . $e->getMessage() . "\n";
    echo $e->getResponseBody() . "\n";
}

echo '</pre></body></html>';
```


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **object** | **string**| Object type |

### Return type

[**\ultracart\v2\models\BulkUploadUrlResponse**](../Model/BulkUploadUrlResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `bulkGetJob()`

```php
bulkGetJob($object, $job_id): \ultracart\v2\models\BulkJobResponse
```

Retrieve a bulk job's status and counts


### Example

```php
<?php

ini_set('display_errors', 1);

/*
    bulkGetJob retrieves a single bulk job's status and record counts.  This is a read-only call
    and is what you poll after bulkSubmitJob until the job reaches a terminal status.

    Parameters:
        object  - required.  The bulk object type the job was submitted under: 'order' or 'customer'.
        job_id  - required.  The job id returned by bulkSubmitJob or bulkListJobs.

    Job status values: queued, in_progress, succeeded, partial_success, failed, cancelled.
    The last four are terminal.  queue_position is only populated for queued jobs.
    results_summary_url is a short-lived presigned link to the per-record results file once the
    job has finished.  Use bulkGetJobRecords to page through results through the API instead.

    Bulk endpoints have their own rate-limit bucket, so polling does not consume your normal REST
    budget, but please still poll politely (every few seconds).
 */

use ultracart\v2\ApiException;

require_once '../vendor/autoload.php';
require_once '../samples.php';

$bulk_api = Samples::getBulkApi();

$object_type = 'customer';
$job_id = 'uc-bulk-134c10e4f8a8406d819ea39de246298c'; // replace with your own job id (see bulkListJobs.php)

echo '<html lang="en"><body><pre>';

try {
    $job = $bulk_api->bulkGetJob($object_type, $job_id)->getBulkJob();

    echo 'Job ' . $job->getJobId() . ' (' . $job->getObject() . ' ' . $job->getOperation() . ")\n";
    echo '  status=' . $job->getStatus() . "\n";
    echo '  submitted_at=' . $job->getSubmittedAt() . ' started_at=' . $job->getStartedAt()
        . ' completed_at=' . $job->getCompletedAt() . "\n";
    echo '  total=' . $job->getTotalRecords() . ' processed=' . $job->getProcessedRecords()
        . ' success=' . $job->getSuccessCount() . ' failed=' . $job->getFailCount()
        . ' duplicate=' . $job->getDuplicateCount() . "\n";

    if ($job->getStatus() === 'queued') {
        echo '  queue_position=' . $job->getQueuePosition() . "\n";
    }
    if ($job->getErrorCode() !== null) {
        echo '  error_code=' . $job->getErrorCode() . "\n";
    }
} catch (ApiException $e) {
    echo 'An error occurred: ' . $e->getMessage() . "\n";
    echo $e->getResponseBody() . "\n";
}

echo '</pre></body></html>';
```


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **object** | **string**| Object type |
 **job_id** | **string**| The bulk job id |

### Return type

[**\ultracart\v2\models\BulkJobResponse**](../Model/BulkJobResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `bulkGetJobRecords()`

```php
bulkGetJobRecords($object, $job_id, $status, $cursor, $limit): \ultracart\v2\models\BulkRecordsResponse
```

Paginate a bulk job's per-record results


### Example

```php
<?php

ini_set('display_errors', 1);

/*
    bulkGetJobRecords pages through the per-record results of a bulk job.  This is a read-only call.

    Parameters:
        object  - required.  The bulk object type the job was submitted under: 'order' or 'customer'.
        job_id  - required.  The job id returned by bulkSubmitJob or bulkListJobs.
        status  - optional.  Filter by per-record result status: success, failed or duplicate.
        cursor  - optional.  Opaque pagination cursor.  Pass the next_cursor from the previous page.
        limit   - optional.  Page size (default 100, max 1000).

    Each BulkRecord reports the NDJSON line_number, your merchant_record_id, the record status,
    the UltraCart id it landed as (uc_id), and for upsert jobs the action taken (inserted or updated).
    Failed records carry an error_code and error_message.

    The most common use is listing only the failed records so they can be fixed and resubmitted.
    A job with no matching records returns an empty records list.  That is a success, not an error.
 */

use ultracart\v2\ApiException;

require_once '../vendor/autoload.php';
require_once '../samples.php';

$bulk_api = Samples::getBulkApi();

$object_type = 'customer';
$job_id = 'uc-bulk-134c10e4f8a8406d819ea39de246298c'; // replace with your own job id (see bulkListJobs.php)
$status = null; // optional: 'failed' to only show failed records
$limit = 100;

echo '<html lang="en"><body><pre>';

try {
    $cursor = null;
    do {
        $api_response = $bulk_api->bulkGetJobRecords($object_type, $job_id, $status, $cursor, $limit);
        $records = $api_response->getRecords() ?? [];

        foreach ($records as $record) {
            echo 'line ' . $record->getLineNumber() . ' [' . $record->getMerchantRecordId() . ']'
                . ' status=' . $record->getStatus() . ' action=' . $record->getAction()
                . ' uc_id=' . $record->getUcId() . "\n";
            if ($record->getErrorCode() !== null) {
                echo '    ' . $record->getErrorCode() . ': ' . $record->getErrorMessage() . "\n";
            }
        }

        $cursor = $api_response->getNextCursor();
    } while (!empty($cursor));

    echo 'Done listing records for job ' . $job_id . "\n";
} catch (ApiException $e) {
    echo 'An error occurred: ' . $e->getMessage() . "\n";
    echo $e->getResponseBody() . "\n";
}

echo '</pre></body></html>';
```


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **object** | **string**| Object type |
 **job_id** | **string**| The bulk job id |
 **status** | **string**| Filter by per-record result status (success, failed, duplicate) | [optional]
 **cursor** | **string**| Opaque pagination cursor | [optional]
 **limit** | **int**| Page size (default 100, max 1000) | [optional]

### Return type

[**\ultracart\v2\models\BulkRecordsResponse**](../Model/BulkRecordsResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `bulkListJobs()`

```php
bulkListJobs($object, $status, $cursor, $limit): \ultracart\v2\models\BulkJobsResponse
```

List bulk jobs for the calling merchant


### Example

```php
<?php

ini_set('display_errors', 1);

/*
    bulkListJobs lists the bulk jobs submitted by the calling merchant for one object type.
    This is a read-only call.

    Parameters:
        object  - required.  The bulk object type: 'order' or 'customer'.
        status  - optional.  Filter by job status: queued, in_progress, succeeded, partial_success,
                  failed or cancelled.
        cursor  - optional.  Opaque pagination cursor.  Pass the next_cursor from the previous page.
        limit   - optional.  Page size (default 100, max 1000).

    Each BulkJob carries its job_id, status, operation (insert or upsert) and the record counts
    (total_records, processed_records, success_count, fail_count, duplicate_count).  A merchant may
    only have one active job at a time; additional submissions queue and report a queue_position.

    A merchant with no bulk jobs gets back an empty bulk_jobs list.  That is a success, not an error.
 */

use ultracart\v2\ApiException;

require_once '../vendor/autoload.php';
require_once '../samples.php';

$bulk_api = Samples::getBulkApi();

$object_type = 'customer';
$status = null; // optional status filter, for example 'succeeded'
$limit = 100;

echo '<html lang="en"><body><pre>';

try {
    $cursor = null;
    do {
        $api_response = $bulk_api->bulkListJobs($object_type, $status, $cursor, $limit);
        $jobs = $api_response->getBulkJobs() ?? [];

        foreach ($jobs as $job) {
            echo $job->getJobId() . ' status=' . $job->getStatus() . ' operation=' . $job->getOperation()
                . ' submitted_at=' . $job->getSubmittedAt() . "\n";
            echo '    total=' . $job->getTotalRecords() . ' processed=' . $job->getProcessedRecords()
                . ' success=' . $job->getSuccessCount() . ' failed=' . $job->getFailCount()
                . ' duplicate=' . $job->getDuplicateCount() . "\n";
        }

        $cursor = $api_response->getNextCursor();
    } while (!empty($cursor));
} catch (ApiException $e) {
    echo 'An error occurred: ' . $e->getMessage() . "\n";
    echo $e->getResponseBody() . "\n";
}

echo '</pre></body></html>';
```


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **object** | **string**| Object type |
 **status** | **string**| Filter by job status | [optional]
 **cursor** | **string**| Opaque pagination cursor | [optional]
 **limit** | **int**| Page size (default 100, max 1000) | [optional]

### Return type

[**\ultracart\v2\models\BulkJobsResponse**](../Model/BulkJobsResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `bulkSubmitJob()`

```php
bulkSubmitJob($object, $bulk_job): \ultracart\v2\models\BulkJobResponse
```

Submit a bulk job

Submits a job referencing a previously uploaded NDJSON object. One active job per merchant; additional submissions queue. The bulk surface is write-only (insert / upsert); it has no bulk read or export operation.


### Example

```php
<?php

ini_set('display_errors', 1);

/*
    bulkSubmitJob submits a bulk job that processes an NDJSON file you already uploaded.
    WARNING: this changes data.  Every line in the uploaded file is inserted (or upserted) as a real record.

    Parameters:
        object   - required.  The bulk object type: 'order' or 'customer'.
        bulk_job - required.  A BulkJobRequest with:
            s3_key          - required.  The s3_key returned by bulkGenerateUploadUrl, after you have PUT
                              your NDJSON to the matching upload_url.
            operation       - 'insert' (create only, the default) or 'upsert' (create or replace).
                              upsert is currently supported for 'customer' only; upsert on 'order' is a 400.
            webhook_url     - optional.  UltraCart POSTs to this URL once when the job completes.
            webhook_secret  - optional.  Echoed in the completion POST's Authorization header.

    Only one job per merchant is active at a time.  Additional submissions queue and report a
    queue_position.  Poll bulkGetJob until the status is succeeded, partial_success, failed or
    cancelled, then use bulkGetJobRecords to review per-record results.

    The bulk surface is write-only.  There is no bulk read or export operation.
    See bulkImportOrders.php and bulkUpsertCustomers.php for the complete upload, submit and poll flow.
 */

use ultracart\v2\ApiException;
use ultracart\v2\models\BulkJobRequest;

require_once '../vendor/autoload.php';
require_once '../samples.php';

$bulk_api = Samples::getBulkApi();

$object_type = 'customer';

// The s3_key comes from bulkGenerateUploadUrl.  Upload your NDJSON to its upload_url first.
$s3_key = 'REPLACE_WITH_S3_KEY_FROM_BULK_GENERATE_UPLOAD_URL';

$bulk_job_request = new BulkJobRequest();
$bulk_job_request->setS3Key($s3_key);
$bulk_job_request->setOperation('insert');
// $bulk_job_request->setWebhookUrl('https://example.com/hooks/bulk'); // optional completion POST
// $bulk_job_request->setWebhookSecret('my-shared-secret');            // optional

echo '<html lang="en"><body><pre>';

try {
    $job = $bulk_api->bulkSubmitJob($object_type, $bulk_job_request)->getBulkJob();

    echo 'Submitted job ' . $job->getJobId() . ' status=' . $job->getStatus()
        . ' operation=' . $job->getOperation() . "\n";
    if ($job->getStatus() === 'queued') {
        echo '  queue_position=' . $job->getQueuePosition() . "\n";
    }
} catch (ApiException $e) {
    echo 'An error occurred: ' . $e->getMessage() . "\n";
    echo $e->getResponseBody() . "\n";
}

echo '</pre></body></html>';
```


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **object** | **string**| Object type |
 **bulk_job** | [**\ultracart\v2\models\BulkJobRequest**](../Model/BulkJobRequest.md)| Bulk job submission |

### Return type

[**\ultracart\v2\models\BulkJobResponse**](../Model/BulkJobResponse.md)

### Authorization

[ultraCartOauth](../../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: `application/json; charset=UTF-8`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
