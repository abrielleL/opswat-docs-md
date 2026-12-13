<!-- source: https://www.opswat.com/docs/mdcloud/metadefender-cloud-api-v4/getretrieving-webhook-status -->

# MetaDefender Cloud API v4 4.0[Terms of Service](https://onlinehelp.opswat.com/policies/)[Apache 2.0](http://www.apache.org/licenses/LICENSE-2.0.html) OAS 3
## About This Guide

Welcome to the MetaDefender Cloud guide. This guide is intended to provide the information you need to:

## Start analyzing files with 30+ anti-malware engines

## How to use MetaDefender Cloud Public APIs

Learn about new features, updated features, and bug fixes
Learn about frequently asked questions and additional concepts through our library of knowledge base articles

## Key Features of MetaDefender Cloud

> ***File Analysis*** - Analyzing binaries with 30+ anti-malware engines

> ***Deep CDR*** (aka Content Disarm and Reconstruction) with support for 100+ file types

> ***Sandbox*** dynamic analysis to detect more unknown and targeted attacks

> ***Binary*** vulnerability data assessment

> ***IP-Domain reputation***

> ***Threat Intelligence Feeds***

Serverhttps://api.metadefender.com/v4Server Variables
## Apikey

The apikey and related limits can be found in the [account page](https://metadefender.opswat.com/account). It is generated automatically when the account is created.

The apikey is used for all API requests to MetaDefender Cloud service.

Endpoints[GET/apikey/](/docs/mdcloud/metadefender-cloud-api-v4#apikey-get) [GET/apikey/limits](/docs/mdcloud/metadefender-cloud-api-v4#apikey-limits) [GET/apikey/scan-history](/docs/mdcloud/metadefender-cloud-api-v4#getapikey-scan-history) [GET/apikey/limits/status](/docs/mdcloud/metadefender-cloud-api-v4#getapikey-remaining-limits)
### Apikey info

Retrieve information about your apikey such as (but not limited to): max file size, API limits, created date, expiration date, and account nickname.

Auth NoneHeaders

| apikey | string | The apikey identifies and authenticates the user. |  |
| --- | --- | --- | --- |
| safe_redirect_options | integer | By default, it is disabled (0). If enabled (1), the safe_redirect_options lists are added to the response. |  |

GET /apikey/cURLRequestRequestsnet/httpGuzzleHttpClientOkHttpResponses application/json; charset=utf-8 Expand all200

The request has succeeded

| Headers | | | | |
| --- | --- | --- | --- | --- |
| X-Authenticated | string | Indicates the source of authentication. |  |
| X-Response-Time | string | Indicates the response time expressed in milliseconds. |  |
| Body | | | | |
| Account Information | object |  |  |
| max_file_download | int32 | The maximum file size for downloading |  |
| max_upload_file_size | int32 | The maximum upload size for files (expressed in MB) |  |
| max_archive_file_depth | int32 | The maximum file depth for archives |  |
| max_archive_file_size | int32 | The maximum upload size for archives (expressed in MB) |  |
| max_archive_file_number | int32 | The maximum number of files contained in an archive |  |
| max_custom_workflows | int32 | The maximum number of custom workflows allowed for the apikey |  |
| limit_prevention | int32 | The daily limit of Prevention API calls. The daily limit is reset 24 hours after the first call on a given day. |  |
| limit_reputation | int32 | The daily limit of Reputation API calls. The daily limit is reset 24 hours after the first call on a given day. |  |
| limit_threat_intel_search | int32 | The daily limit of Threat Intel Search API calls. The daily limit is reset 24 hours after the first call on a given day. |  |
| limit_sandbox | int32 | The daily limit of Sandbox API calls. The daily limit is reset 24 hours after the first call on a given day. |  |
| limit_feed | int32 | The daily limit of Feed API calls. The daily limit is reset 24 hours after the first call on a given day. |  |
| mdc_license_type | string | The apikey's MetaDefender Cloud license type |  |
| qos_scan | string | The selected scan queue, based on the apikey type |  |
| userid | string | The userid corresponding to the apikey |  |
| sandbox_qos_scan | string | The selected sandbox scan queue, based on the apikey type |  |
| time_interval | string | The duration of time your apikey limit lasts for (daily for most)  Enum: `monthly`,`daily`  Default: daily |  |
| expiration_date | string | The expiration date of the apikey. For paid apikey's this date is in the future. |  |
| workflow_rule | int32 | The flag specifies if an apikey is allowed to scan large files or archives (1GB+), 0 = not allowed, 1 = allowed |  |
| enforce_private_scan | boolean | The attribute that specifies if the apikey enforces private scans |  |
| is_enterprise | boolean | The attribute that specifies if the apikey is enterprise |  |
| throttling_limit | int32 | The maximum number of requests for the duration of time your apikey lasts (one day for most) |  |
| mtls_only | boolean | The attribute that specifies if the apikey is MTLs only |  |
| portal_api_key | string | The apikey that has been queried |  |
| nickname | string | The nickname of the user correlated to the queried apikey |  |
| vulnerability_submissions | array[string] | The number of vulnerability submissions done by the user correlated to the queried apikey |  |
| created_at | string | The date when the apikey was created |  |
| updated_at | string | The last date when the apikey information was updated |  |
| scan_with | string | The service used by the apikey for scanning |  |
| ref_token | string | The reference token for the apikey |  |
| paid_user | int32 | Specifies the user's paid status. - 1: Paid user - 0: Not paid user |  |
| safe_redirect_options | object | The safe redirect lists for the apikey |  |
| organization20 fields | object | The organization information |  |
| organization_id | string | The unique identifier of the organization |  |
| limit_prevention | int32 | The organization's daily limit for Prevention API calls |  |
| limit_reputation | int32 | The organization's daily limit for Reputation API calls |  |
| limit_threat_intel_search | int32 | The organization's daily limit for Threat Intel Search API calls |  |
| limit_sandbox | int32 | The organization's daily limit for Sandbox API calls |  |
| limit_feed | int32 | The organization's daily limit for Feed API calls |  |
| throttling_limit | int32 | The organization's request throttling limit |  |
| ip_whitelist | object |  |  |
| v4 | array[string] | IPv4 whitelist |  |
| v6 | array[string] | IPv6 whitelist |  |
| expiration_date | date-time | The organization's license expiration date |  |
| enforce_private_scan | boolean | The attribute that specifies if the organization enforces private scans |  |
| licenseLimitsTimeInterval | string | The duration of time your organization limit lasts for (daily for most)  Enum: `monthly`,`daily`  Default: daily |  |
| mdc_license_type | string | The organization's MetaDefender Cloud license type |  |
| max_upload_file_size | int32 | Maximum file upload size for the organization (MB) |  |
| max_archive_file_size | int32 | Maximum archive file size for the organization (MB) |  |
| max_archive_file_number | int32 | Maximum number of files in archives for the organization |  |
| max_archive_file_depth | int32 | Maximum archive depth for the organization |  |
| max_custom_workflows | int32 | Maximum number of custom workflows for the organization |  |
| qos_scan | string | The selected scan queue, based on the organization's license type |  |
| sandbox_qos_scan | string | The selected sandbox scan queue, based on the organization's license type |  |
| safe_redirect_options | object | The safe redirect lists for the organization |  |

Expand 404

The requested page was not found

 Response
### Apikey limits

Retrieve information about the consumed limits for an apikey. Every time a request is made to an endpoint that consumes a specific limit, it will be reflected in this endpoint. It is the equivalent of the X-RateLimit-Used from the response headers. Depending on your license, your rate limit will reset daily or monthly.

Auth NoneHeaders

| apikey | string | The apikey identifies and authenticates the user. |  |
| --- | --- | --- | --- |

GET /apikey/limitscURLRequestRequestsnet/httpGuzzleHttpClientOkHttpResponses application/json; charset=utf-8 200

The request has succeeded

| Headers | | | | |
| --- | --- | --- | --- | --- |
| X-Authenticated | string | Indicates the source of authentication. |  |
| X-Response-Time | string | Indicates the response time expressed in milliseconds. |  |
| Body | | | | |
| Apikey usage | object |  |  |
| reputation_api | int32 | The consumed Reputation API limits for the apikey |  |
| threat_intel_search_api | int32 | The consumed Threat Intel Search API limits for the apikey |  |
| prevention_api | int32 | The consumed Prevention API limits for the apikey |  |
| feed_api | int32 | The consumed Feed API limits for the apikey |  |
| download_file | int32 | The consumed limits for file downloads for the apikey |  |
| sandbox_api | int32 | The consumed Dynamic Analysis API limits for the apikey |  |

404

The requested page was not found

 Response
### Apikey scan history

Retrieve a paginated list of files uploaded by the user in reverse chronological order (newest to oldest). The pagination is controlled by the user (how many items per page and which page) by specifying the limit and offset query parameters in the request. The response only contains a summary of the files, with minimum information.

Auth NoneHeaders

| apikey | string | The apikey identifies and authenticates the user. |  |
| --- | --- | --- | --- |

Query String

| limit | integer | Pagination - how many entries you want to return. |  |
| --- | --- | --- | --- |
| offset | integer | Pagination - how many entries to skip (sorted chronologically). |  |
| cursor | string | Utilize a string-based cursor for efficient pagination in database queries. This approach enhances performance and should be used in place of the traditional offset parameter. |  |
| search | string | An optional search term to filter results by hash or file display name. Supports the * wildcard for flexible matching. |  |
| start_date | string | Start date for the scan history is in ISO 8601 format (e.g., YYYY-MM-DDTHH:MM:SSZ). |  |
| end_date | string | End date for the scan history is in ISO 8601 format (e.g., YYYY-MM-DDTHH:MM:SSZ). |  |
| sort_by | string | Sort field. |  |
| sort_dir | string | Sort direction.  Enum: `asc`,`desc` |  |
| status | string | Status of the scan history.  Enum: `Allowed`,`Blocked` |  |

GET /apikey/scan-historycURLRequestRequestsnet/httpGuzzleHttpClientOkHttpResponses application/json; charset=utf-8 Expand all200

The request has succeeded

| Scan history | object |  |  |
| --- | --- | --- | --- |
| data10 fields | array[object] | Scan History |  |
| data_id | string | The unique id received by the API for a submitted file |  |
| process_info | object | Information about the analysis process |  |
| progress_percentage | int32 | The progress percentage of the analysis process |  |
| file_info5 fields | object | Information about the file |  |
| md5 | string | The MD5 hash corresponding to the file scanned |  |
| sha1 | string | The SHA1 hash corresponding to the file scanned |  |
| sha256 | string | The SHA256 hash corresponding to the file scanned |  |
| display_name | string | The display name of the file |  |
| file_type_extension | string | The file extension |  |
| scan_results4 fields | object | Scan result |  |
| total_detected_avs | int32 | The number of AVs that detected a threat |  |
| total_avs | int32 | The number of AVs used by the API |  |
| scan_all_result_i | int32 | The flag that specifies if the submitted file is infected |  |
| start_time | string | The date when the scan started |  |
| scan_with | string | The service used by the apikey for scanning |  |
| dlp_info | object | Contains the verdict from Proactive DLP |  |
| verdict | integer | The overall result for the scanned file. Possible values:   - 0 - Clean - 1 - Found matched data - 2 - Suspicious - 3 - Failed - 4 - Not scanned   Enum: `0`,`1`,`2`,`3`,`4` |  |
| sanitized4 fields | object | Represents the sanitization information of an item. |  |
| reason | string | The reason or explanation for the sanitization. |  |
| result | string | The result or outcome of the sanitization process. |  |
| progress_percentage | integer | The progress percentage of the sanitized file. |  |
| failure_reasons1 field | object | The object wrapping the list of files in the archive for which sanitization failed. |  |
| data_id4 fields | object | Sanitization failure reason for file |  |
| display_name | string | The name of the offending file. |  |
| file_path | string | Path to reach the file |  |
| reason | string | Description of the sanitization error |  |
| details | string | Additional details on the sanitization error |  |
| sandbox4 fields | object | Sandbox scan final verdict |  |
| verdict | string | The overall result for the scanned file.  Enum: `UNKNOWN`,`BENIGN`,`NO_THREAT`,`SUSPICIOUS`,`LIKELY_MALICIOUS`,`MALICIOUS` |  |
| threatLevel | number | The infection score indicating the severity of the detected threats. |  |
| confidence | integer | The confidence score when determining the severity of the detected threats. |  |
| blocked | boolean | The indicator whether the file is blocked. |  |
| vulnerability | object | The highest vulnerability based on the CVEs associated with the file |  |
| severity_index | integer | A numerical representation of the severity of the vulnerability |  |
| severity | integer | A textual representation of the severity index of the vulnerability  Enum: `LOW`,`MODERATE`,`IMPORTANT`,`CRITICAL` |  |
| nextCursor | string | A string-based cursor used to retrieve the next page of results, replacing the traditional offset parameter. This parameter is available only on the last element within the results array. |  |

404

The requested page was not found

 Response
### Apikey remaining limits

Retrieve information about the remaining limits for an apikey.

Auth NoneHeaders

| apikey | string | The apikey identifies and authenticates the user. |  |
| --- | --- | --- | --- |

GET /apikey/limits/statuscURLRequestRequestsnet/httpGuzzleHttpClientOkHttpResponses application/json; charset=utf-8 200

The request has succeeded

| Apikey usage | object |  |  |
| --- | --- | --- | --- |
| reputation_api | int32 | The remaining Reputation API limits for the apikey |  |
| threat_intel_search_api | int32 | The remaining Threat Intel Search API limits for the apikey |  |
| prevention_api | int32 | The remaining Prevention API limits for the apikey |  |
| feed_api | int32 | The remaining Feed API limits for the apikey |  |
| download_file | int32 | The remaining limits for file downloads for the apikey |  |
| sandbox_api | int32 | The remaining Dynamic Analysis API limits for the apikey |  |
| throttling_limit | int32 | The remaining Throttling limits for the apikey |  |

404

The requested page was not found

 Response
## File Scanning

Scanning a file starts with uploading the file to MetaDefender Cloud to initiate the scan process. Although we are trying to keep scanning very fast, scanning with more than 30 engines might take from a few seconds to many minutes depending on file type, file size, and current traffic. Also, archives usually take longer when scanning all the files inside. Due to these variables, we are not able to guarantee scanning times.

Free API users are sent to different queues with a lower priority, and MetaDefender Cloud customers' scan requests are prioritized.

Scanning a file consists of the following steps:

1. Initiate scan request by uploading a file
2. Retrieve scan report using unique data_id returned from Scan File API

Notes:

- When both the multiscan and sandbox functionalities are concurrently operational, and specific rate limits have been established for the sandbox, while none exist for multiscan, rather than generating an error, the sandbox process will be executed. Consequently, the associated data_id will return a status code of 253, denoting 'Not Scanned. Rate Limit Exceeded,' within the scan results.
Endpoints[POST/file](/docs/mdcloud/metadefender-cloud-api-v4#file-upload) [GET/file/webhooks/{dataId}](/docs/mdcloud/metadefender-cloud-api-v4#getretrieving-webhook-status) [GET/file/{dataId}](/docs/mdcloud/metadefender-cloud-api-v4#file-lookupbydataid) [POST/repo](/docs/mdcloud/metadefender-cloud-api-v4#repo-scan) [POST/dataIdBulkLookup](/docs/mdcloud/metadefender-cloud-api-v4#dataids-bulklookup)
### Analyze file

Scan is done asynchronously and each scan request is tracked by data id of which result can be retrieved by API Fetch Scan Result.

Auth NoneHeaders

| apikey | string | The apikey identifies and authenticates the user. |  |
| --- | --- | --- | --- |
| filename | string | File name is mainly for the descriptive purpose. File name does not affect the analysis. However, it is recommended to provide this info in order for you to associate the result with the actual file from the UI. |  |
| archivepwd | string | If the submitted file is a password-protected archive, the value provided will be used to unlock the file. This information is removed once analysis is done. Multiple passwords are supported using the format `archivepwdX`, where X must be a number >= 1.  For example:   - `archivepwd1: Welcome123` - `archivepwd2: Welcome123!` - `archivepwd3: Welcome123!@#`   **Note:**   - A maximum of 30 passwords is supported per scan. - Multiple passwords are not supported for Sandbox scans. Please use the `archivepwd` header instead. |  |
| filepassword | string | If the submitted file is a password-protected document file, the value provided will be used to unlock the file. This information is removed once analysis is done. |  |
| expirationtime | integer | The expiration time for sanitized files stored in the cloud. By default, the expiration time is 24 hours, but it can be set to a custom value between 1 and 24 hours. *Allowed values - integer between 1 and 24* |  |
| samplesharing | integer | By default, it is enabled (1). If enabled, opt in to share the file with the malware research community or internal malware research team to investigate further, especially when the file is considered either false positive or potential outbreak malware. Only paid customers can exclude this file from our sample sharing algorithm. If disabled (0), the file will be deleted immediately once the analysis is done.  *Allowed values*   - *0 (disable)* - *1 (enable)* |  |
| privateprocessing | integer | By default, it is disabled (0). If enabled (1), the file will be immediately removed after analysis is done, and analysis results are only available to the owner, who submits the file for analysis. If disabled, the analysis results will be viewable to the public, and the samplesharing parameter will determine the malware sharing.  *Allowed values*   - *0 (disable)* - *1 (enable)* |  |
| downloadfrom | string | Link to download file, allow the user to scan file by link before actually downloading it.  *Allowed values - Direct downloads and URLs with redirects* |  |
| rule | string | Multiscanning will be performed by default if no value is set for the rule header. You can combine multiple workflows but listing them and separating them with a ",". However, multiscanning will not be performed by default if you elect to do a sandbox scan (see sandbox header below). If you want to perform multiscanning in addition to a sandbox scan, you will need to enable the multiscan rule.  *Allowed values*   - *multiscan (performs multiscanning)* - *sanitize (performs both multiscanning and file sanitization)* - *cdr (file sanitization without multiscan)* - *unarchive (performs both unarchiving and multiscanning)* - *dlp (performs data loss prevention)* |  |
| sandbox | string | Also request a sandbox scan for the uploaded file.  *Allowed values*   - *windows7* - *windows10* |  |
| sandbox_timeout | string | Specifies for how long the file should be analyzed on the sandbox. Short=150s, long=300s.  *Allowed values*   - *short* - *long* |  |
| sandbox_browser | string | What browser to use when uploading html/JavaScript files or analyzing URLs.  *Allowed values*   - *os_default* - *chrome* - *firefox* |  |
| callbackurl | string | Specify a valid, publicly accessible URL where we can send the scan results when finished (asynchronous scanning, similar to webhooks) See [Webhooks](https://docs.opswat.com/mdcloud/operation/retrieving-scan-results-via-webhooks) for details.  *Allowed values - valid URLs* |  |
| metadata | string | Additional context / verbose information for each file submission (appended into JSON response scan result). This header should be a JSON object that can contain properties of any type. |  |

Expand Request Body multipart/form-data

Scan a file

| File to scan request | object | File upload body |  |
| --- | --- | --- | --- |
| file | file | The file that is about to be scanned |  |

POST /filecURLRequestRequestsnet/httpGuzzleHttpClientOkHttpResponses application/json; charset=utf-8 200

The request has succeeded

| Headers | | | | |
| --- | --- | --- | --- | --- |
| X-Authenticated | string | Indicates the source of authentication. |  |
| X-RateLimit-Limit | string | Indicates the maximum number of requests that a client can make within a given time period. |  |
| X-RateLimit-Used | string | Indicates the number of requests that a client has made within the current time period, as tracked by the server's rate limiting system. |  |
| X-RateLimit-Remaining | string | Indicates the number of requests that a client can still make within the current time period, as determined by the server's rate limiting system. |  |
| X-RateLimit-Reset-In | string | Indicates the amount of time remaining until the rate limit resets, as determined by the server's rate limiting system. |  |
| X-RateLimit-For | string | Indicates the resource or endpoint for which the rate limit applies. |  |
| X-RateLimit-Interval | string | Indicates the time interval during which the rate limit is enforced by the server. |  |
| X-Response-Time | string | Indicates the response time expressed in milliseconds. |  |
| Body | | | | |
| File upload results | object |  |  |
| data_id | string | The dataId assigned to the file that underwent data sanitization |  |
| status | string | The status of the analysis |  |
| in_queue | int32 | State of the file that is currently waiting to be processed |  |
| queue_priority | string | The priority queue of the apikey |  |
| sha1 | string | The SHA1 hash of the file. |  |
| sha256 | string | The SHA256 hash of the file. |  |
| sandbox_error | object |  |  |
| code | int32 | Error code for a failed sandbox request when multiscan is successful |  |
| messages | array[string] | Corresponding message for a failed sandbox request when multiscan is successful |  |

Expand 400

Bad request: the server cannot process the request due to something that is perceived to be a client error

 Response
### Retrieving webhook status

After uploading a file with the 'callbackurl' header, the status of the webhook callback can be checked using this endpoint. The status can be checked up to 12 hours after the file was uploaded, any request sent after this time period will return not found. If calling the endpoint without specifying a data_id, the status for all the webhook callbacks in the last 12 hours will be sent back.

Auth NoneHeaders

| apikey | string | The apikey identifies and authenticates the user. |  |
| --- | --- | --- | --- |

Path Params

| dataId | string | The dataId assigned to the file that underwent data sanitization |  |
| --- | --- | --- | --- |

GET /file/webhooks/{dataId}cURLRequestRequestsnet/httpGuzzleHttpClientOkHttpResponses 200

The request has succeeded

| No response body |
| --- |

 Response
### Fetch analysis result

Retrieve scan results. Scan is done asynchronously and each scan request is tracked by a dataID. Initiating file scans and retrieving the results need to be done using two separate API calls. This request needs to be made multiple times until the scan is complete. Scan completion can be traced using `scan_results.progress_percentage` value from the response.

Auth NoneHeaders

| apikey | string | The apikey identifies and authenticates the user. |  |
| --- | --- | --- | --- |

Path Params

| dataId | string | The dataId assigned to the file that underwent data sanitization |  |
| --- | --- | --- | --- |

GET /file/{dataId}cURLRequestRequestsnet/httpGuzzleHttpClientOkHttpResponses application/json; charset=utf-8 Expand all200

The request has succeeded

| Headers | | | | |
| --- | --- | --- | --- | --- |
| X-Authenticated | string | Indicates the source of authentication. |  |
| X-Response-Time | string | Indicates the response time expressed in milliseconds. |  |
| Content-Encoding | string | Indicates the encoding strategies used on the response. |  |
| Body | | | | |
| File scan results | object |  |  |
| last_sandbox_id3 fields | array[object] | Information about the last sandbox scan performed on the hash corresponding to the data Id |  |
| sandbox_id | string | The id of the sandbox scan |  |
| system | string | The system used to perform the sandbox scan |  |
| date | string | The date of the sandbox scan |  |
| file_id | string | File id corresponding to the submitted file |  |
| data_id | string | The dataId assigned to the file that was scanned |  |
| sandbox_id | string | The sandbox id corresponding to the dataId |  |
| sandbox_results5 fields | object | Sandbox verdict and report information. |  |
| scan_result_i | integer | The sandbox verdict as an integer code.  Enum: `0`,`11`,`26`,`27`,`28`,`251`,`255` |  |
| scan_result_a | string | The human-readable description corresponding to `scan_result_i`.  Enum: `No Threat Detected`,`Aborted`,`Suspicious Verdict by Sandbox`,`Likely Malicious Verdict by Sandbox`,`Malicious Verdict by Sandbox`,`The scan was not completed because the size of the file exceeds the limit.`,`In Progress` |  |
| final_verdict4 fields | object | Final sandbox verdict. |  |
| verdict | string | Final verdict reported by the sandbox.  Enum: `UNKNOWN`,`BENIGN`,`NO_THREAT`,`SUSPICIOUS`,`LIKELY_MALICIOUS`,`MALICIOUS` |  |
| blocked | boolean | Indicates whether the sandbox verdict blocks the file. |  |
| confidence | number | Confidence score for the sandbox verdict. |  |
| threatLevel | number | Threat level score reported by the sandbox. |  |
| full_report3 fields | object | API report URLs for available sandbox report formats. |  |
| json | string | API URL for the JSON sandbox report. |  |
| pdf | string | API URL for the PDF sandbox report. |  |
| html | string | API URL for the HTML sandbox report. |  |
| store_at | string | API URL for the primary sandbox report. |  |
| sanitized6 fields | object | Sanitization result |  |
| result | string | The result of the sanitization process, can be either Allowed or Blocked.  Enum: `Allowed`,`Blocked` |  |
| progress_percentage | integer | The progress percentage of the sanitized file. |  |
| data_id | string | The dataId assigned to the sanitized file that was scanned again with AV engines. |  |
| reason | string | The reason for a Blocked result. This field will be empty for an Allowed sanitization result. |  |
| file_path | string | URL to download the sanitized file. |  |
| failure_reasons1 field | object | The object wrapping the list of files in the archive for which sanitization failed. |  |
| data_id4 fields | object | Sanitization failure reason for file |  |
| display_name | string | The name of the offending file. |  |
| file_path | string | Path to reach the file |  |
| reason | string | Description of the sanitization error |  |
| details | string | Additional details on the sanitization error |  |
| process_info8 fields | object | Information about the file scanning process |  |
| progress_percentage | integer | Percentage of processing completed (from 1-100). |  |
| profile | string | The used rule name. |  |
| result | string | The final result of processing the file (Allowed / Blocked). |  |
| blocked_reason | string | The principal reason why the file is blocked (if so). |  |
| file_type_skipped_scan | boolean | Indicates if the input file's detected type was configured to skip scanning. |  |
| post_processing6 fields | object | Contains information about result of sanitization process and any action done after finalizing the process using Post Actions. |  |
| actions_failed | string | Empty string if no action failed or list of failed actions, separated by "|". |  |
| actions_ran | string | List of successful actions, separated by "|". Empty string if otherwise. |  |
| converted_destination | string | Contains the name of the sanitized file. |  |
| converted_to | string | Contains target type name of sanitization. |  |
| copy_move_destination | string | Contains target type name of sanitization. |  |
| sanitization_details4 fields | object | Deep CDR module returns forensic info to describe what happened during the process in the case file was successfully sanitized. |  |
| description | string | Action was successful or not. |  |
| details7 fields | object | List of all sanitized objects of a sanitized embedded file |  |
| action | string | The type of action that was performed (sanitized/removed). |  |
| count | integer | The number of objects that were sanitized/removed. |  |
| failure_category | string | Deep CDR errors are classified into different categories. |  |
| description | string | Action was successful or not. |  |
| file_name | string | If an embedded file was sanitized. |  |
| object_details | string | Additional information about the sanitized object |  |
| object_name | string | The object type that was sanitized/removed. |  |
| sanitized_file_info | object | Information of sanitized file. Only applicable to individual file sanitization, or original archive document sanitization level. |  |
| file_size | integer | Size of sanitized file in bytes. |  |
| sha256 | string | SHA256 hash of sanitized file. |  |
| skipped_reason | string | Reason why Deep CDR sanitization was skipped. Empty string when sanitization was not skipped. |  |
| verdicts | array[string] | Aggregated list of potential issues. |  |
| blocked_reasons | array[string] | Provides the reason why the file is blocked in an array (if so). |  |
| extracted_files2 fields | object | The object wrapping the list of files in the archive (only for unarchive workflow). |  |
| total_files_count | integer | The total number of extracted child files across all nesting levels of the archive. Present on the main/root archive result only; for a flat archive it equals the first-level count. |  |
| files_in_archive8 fields | array[object] | The list of files in the archive. |  |
| display_name | string | The name of the extracted file. |  |
| data_id | string | The dataId associated with the extracted file. |  |
| scan_result_i | integer | The scan result of the extracted file. |  |
| progress_percentage | integer | The progress percentage of the extracted file. |  |
| file_size | integer | The file size of the extracted file. |  |
| file_type | string | The file type of the extracted file. |  |
| file_type_category | string | The file type category of the extracted file. |  |
| detected_by | integer | The number of engines that detected the extracted file as malicious. |  |
| scan_results10 fields | object | Scan result |  |
| scan_details1 field | object | Scanning details per engine |  |
| scan engine4 fields | object |  |  |
| scan_time | int32 | Scanning time for engine |  |
| def_time | string | The latest engine definition time |  |
| scan_result_i | int32 | Indicates whether the engine found the file as malicious |  |
| threat_found | string | Threat found by engine |  |
| total_detected_avs | int32 | The number of AVs that detected a threat |  |
| total_avs | int32 | The number of AVs used by the API |  |
| scan_all_result_i | int32 | The flag that specifies if the submitted file is infected (aggregated result if applicable) |  |
| scan_all_result_a | string | The description of the scan result status (aggregated result if applicable) |  |
| current_av_result_i | int32 | The description of the scan result status (aggregated result if applicable) |  |
| current_av_result_a | string | The description of the scan result status (archive file result if applicable) |  |
| start_time | string | The date when the scan started |  |
| total_time | int32 | The total duration of the scan |  |
| progress_percentage | int32 | The progress percentage of the scanning process |  |
| file_info10 fields | object | Information about the file |  |
| file_size | integer | The size of the file in bytes |  |
| md5 | string | The MD5 hash corresponding to the file scanned |  |
| sha1 | string | The SHA1 hash corresponding to the file scanned |  |
| sha256 | string | The SHA256 hash corresponding to the file scanned |  |
| display_name | string | The display name of the file |  |
| file_type | string | The MIME type of the file |  |
| file_type_category | string | The file type category |  |
| file_type_description | string | The file type description |  |
| file_type_extension | string | The file extension |  |
| metadata | object | Additional context / verbose information for each file submission |  |
| share_file | int32 | Flag that indicates if the file can be shared |  |
| private_processing | int32 | Flag that indicates if private processing is enabled for this file |  |
| rest_version | string | Version of the MetaDefender Cloud API |  |
| dlp_info9 fields | object | Full report from Proactive DLP |  |
| certainty | object | Describes how certain the hit is, possible values:   - Very Low - Low - Medium - High - Very High   Enum: `Very Low`,`Low`,`Medium`,`High`,`Very High` |  |
| errors | object | A list of error objects (empty if no errors happened), each error object contains following keys:   - scan: scan related error description - redact: redaction related error description - watermark: watermark related error description - metadata_removal: metadata removal related error description |  |
| filename | string | Output processed file name (pre-configured on engine settings under Core's worflow rule) |  |
| hits1 field | object | Detailed results that contains as key the type of matched rule:   - ccn (credit card number), - ssn (social security number), - regex_ (regular expression with an index in order to differentiate the RegEx rules if there are more.) |  |
| ccn2 fields | object |  |  |
| display_name | string | Credit Card Number, Social Security Number, or in case of RegEx, the name of the rule that has been given by the user |  |
| hits8 fields | array[object] | A list of detections that matched this rule/pattern. |  |
| after | string | The context after the matched data. |  |
| before | string | The context before the matched data. |  |
| certainty | string | The text version of "certainty_score", possible values:   - Very Low - Low - Medium - High - Very High   Enum: `Very Low`,`Low`,`Medium`,`High`,`Very High` |  |
| certainty_score | integer | Is defined by the relevance of the given hit in its context. It is calculated based on multiple factors such as the number of digits, possible values: [0-100] |  |
| hit | string | The matched data. |  |
| location | string | The location of the hit that is found in a file. |  |
| severity | integer | (NOTE: this field is deprecated): can be 0 (detected) or 1 (suspicious).  Enum: `0`,`1` |  |
| tryRedact | boolean | If file was redacted or not. |  |
| metadata_removal | object | Result of metadata removal. |  |
| result | string | Result of the metadata removal process, possible values:   - removed - not removed - failed to remove   Enum: `removed`,`not removed`,`failed to remove` |  |
| redact | object | Result of redaction process. |  |
| result | string | Result of the redaction process, possible values:   - redacted - not redacted - failed to redact   Enum: `redacted`,`not redacted`,`failed to redact` |  |
| severity | integer | (NOTE: this field is deprecated): represents the severity of the data loss, possible values:   - 0 - Certainly is data loss - 1 - Might be data loss   Enum: `0`,`1` |  |
| verdict | integer | The overall result for the scanned file. Possible values:   - 0 - Clean - 1 - Found matched data - 2 - Suspicious - 3 - Failed - 4 - Not scanned   Enum: `0`,`1`,`2`,`3`,`4` |  |
| watermark | object | Result of watermarking process. |  |
| result | string | Result of the watermarking process, possible values:   - added - not added - failed to add   Enum: `added`,`not added`,`failed to add` |  |
| coo_info7 fields | object | Country of Origin (COO) information. |  |
| result | string | Result of the COO process.  Enum: `Success`,`Error` |  |
| reason | string | Reason for the result in case of Error. |  |
| final_verdict | object | Verdict information of the COO process. |  |
| verdict | string | Final verdict of the COO process.  Enum: `allowed`,`blocked` |  |
| verdict_explanation | array[string] | Explanation of the verdict. |  |
| full_report | string | Full report of the COO process. |  |
| overview_report4 fields | object | Overview report of the COO process. |  |
| company_name | string | Name of the company. |  |
| country_code | string | Country code of the company. |  |
| country_name | string | Country name of the company. |  |
| signer | string | Name of the signer. |  |
| result_template_hash | string | Result template hash of the COO process. |  |
| version | integer | Version of the COO result template. |  |
| sbom_info7 fields | object | SBOM (Software Composition Analysis) engine result. Present when the scan ran the SBOM engine — activated by a custom workflow whose configuration has `sbom.platform_enabled: true`. Contains either the verdict shape (`final_verdict` + reports) or, when the engine could not produce a verdict, the error shape (`err_code` + `err_details`). |  |
| final_verdict8 fields | object | Aggregated SBOM verdict for the analyzed file. |  |
| verdict | string | Final verdict of the SBOM analysis.  Enum: `No Vulnerabilities Found`,`Vulnerabilities Found`,`License Risk Found` |  |
| blocked | boolean | Whether the verdict blocks the file. A blocking verdict drives the overall scan result (e.g. "Vulnerable Verdict by SBOM", "License Risk Verdict by SBOM"); a non-blocking finding leaves the overall result unchanged. |  |
| verdict_explanation | array[string] | Explanation of the verdict. |  |
| severity | string | Highest vulnerability severity found (CRITICAL, HIGH, MEDIUM or LOW). Omitted when no ranked vulnerabilities were found. |  |
| total_package_count | integer | Total number of packages detected. |  |
| vulnerable_package_count | integer | Number of detected packages with vulnerabilities. |  |
| vulnerability_counts5 fields | object | Vulnerability counts by severity. |  |
| critical | integer |  |  |
| high | integer |  |  |
| medium | integer |  |  |
| low | integer |  |  |
| unknown | integer |  |  |
| licensing_package_counts4 fields | object | Package counts by license evaluation, matched against the workflow's `license_feature.blocked_licenses` configuration. |  |
| allowed | integer |  |  |
| blocked | integer |  |  |
| unknown | integer |  |  |
| unsupported | integer |  |  |
| full_report | string | Pre-signed URL to the full SBOM report (JSON download). |  |
| overview_report15 fields | object | Overview of the SBOM analysis. The properties below describe a source-code analysis (`scan_mode: source_code`); a container analysis reports its packages per image layer instead. |  |
| author | object | Producer of the report. |  |
| name | string |  |  |
| tool | string | SBOM engine name and version. |  |
| scan_mode | string | Analysis mode used by the engine (e.g. source_code, container). |  |
| timestamp | date-time | Time the report was produced. |  |
| package_count | integer | Number of top-level packages detected. |  |
| dependencies_package_count | integer | Number of dependency packages detected. |  |
| vulnerable_package_count | integer | Number of top-level packages with vulnerabilities. |  |
| vulnerable_dependencies_package_count | integer | Number of dependency packages with vulnerabilities. |  |
| severity | string | Highest vulnerability severity among top-level packages (CRITICAL, HIGH, MEDIUM or LOW). Omitted when none were found. |  |
| dependencies_severity | string | Highest vulnerability severity among dependency packages (CRITICAL, HIGH, MEDIUM or LOW). Omitted when none were found. |  |
| vulnerability_count | integer | Total vulnerabilities among top-level packages. |  |
| dependencies_vulnerability_count | integer | Total vulnerabilities among dependency packages. |  |
| vulnerability_counts5 fields | object | Vulnerability counts by severity among top-level packages. |  |
| critical | integer |  |  |
| high | integer |  |  |
| medium | integer |  |  |
| low | integer |  |  |
| unknown | integer |  |  |
| dependencies_vulnerability_counts5 fields | object | Vulnerability counts by severity among dependency packages. |  |
| critical | integer |  |  |
| high | integer |  |  |
| medium | integer |  |  |
| low | integer |  |  |
| unknown | integer |  |  |
| packages | string | A string containing a serialized JSON array of the detected packages — parse the string to obtain the array. Each element is an object describing one top-level package (`ecosystem`, `group`, `package_name`, `package_version`, `package_type`, `licenses`, `authors`) together with its transitive `dependencies` and their vulnerability counts. The serialization is provisional and may be replaced by a native array; `full_report` is the stable source for per-package detail. |  |
| is_partial_report | boolean | Whether the report is partial. |  |
| err_code | integer | SBOM engine error code, present instead of `final_verdict` when the engine could not produce a verdict. Known values are 1 (engine failure), 5 (timeout) and 6 (unsupported file type); any other code is reported as a failure. |  |
| err_details | string | Details for `err_code`. |  |
| result_template_hash | string | Identifier of the result template used to render the SBOM result. A fixed identifier, not derived from the scan contents. |  |
| version | integer | Result-envelope version of the SBOM result (currently 3). Not the SBOM engine or database version. |  |
| additional_info | array[string] | Additional info |  |
| stored | boolean | Flag that indicates whether the file is stored in S3 |  |
| votes | object | Community feedback that rates the integrity of the file |  |
| up | int32 | Positive feedback |  |
| down | int32 | Negative feedback |  |

Expand 404

The requested page was not found

 Response
### Scanning a repository

Source code repository scanning works with any public repository from Github, Bitbucket or Gitlab. When issuing the post request send a JSON body with:

- source: github, gitlab or bitbucket. If omitted, it defaults to github
- username: repository owner
- repository: repository name or slug;
- ref branch or commit (optional, defaults to master)

  Our server will download the source code archive and scan it. Please be aware that free apikeys have small limits when it comes to files inside archives, for details please see our licensing page.

  Just like file scan, repo scans are performed asynchronously, and each scan request is tracked by a data id. After retrieving the data id, a long polling process needs to be started, to check if the scan has finished.
Auth NoneHeaders

| apikey | string | The apikey identifies and authenticates the user. |  |
| --- | --- | --- | --- |
| rule | string | Multiscanning will be performed by default if no value is set for the rule header. You can combine multiple workflows but listing them and separating them with a ",". However, multiscanning will not be performed by default if you elect to do a sandbox scan (see sandbox header below). If you want to perform multiscanning in addition to a sandbox scan, you will need to enable the multiscan rule.  *Allowed values*   - *multiscan (performs multiscanning)* - *sanitize (performs both multiscanning and file sanitization)* - *cdr (file sanitization without multiscan)* - *unarchive (performs both unarchiving and multiscanning)* - *dlp (performs data loss prevention)* |  |

Request Body application/json

Scan a public repository

| Repository scan request | object |  |  |
| --- | --- | --- | --- |
| source | string | The repository provider |  |
| username | string | The user name |  |
| repository | string | The name of the repository |  |
| ref | string | The branch or commit hash |  |

POST /repocURLRequestRequestsnet/httpGuzzleHttpClientOkHttpResponses application/json; charset=utf-8 200

OK

| Headers | | | | |
| --- | --- | --- | --- | --- |
| Content-Length | string | Specifies the size of the message body in bytes. |  |
| X-Authenticated | string | Indicates the source of authentication. |  |
| X-Response-Time | string | Indicates the response time expressed in milliseconds. |  |
| Body | | | | |
| Repository scan results | object |  |  |
| data_id | string | The dataId assigned to the repository that underwent data sanitization |  |
| status | string | The status of the analysis |  |
| in_queue | int32 | State of the repository that is currently waiting to be processed |  |
| queue_priority | string | The priority queue of the apikey |  |

400

Bad request: the server cannot process the request due to something that is perceived to be a client error

 Response
### Retrieving sanitization details for multiple data ids

Look up the sanitization details for multiple ids

Auth NoneHeaders

| apikey | string | The apikey identifies and authenticates the user. |  |
| --- | --- | --- | --- |
| includecdrdetails | integer | A value of 0 will only get the status and sanitized file path while a value of 1 in this field will also retrieve cdr details (the default value is 0).  *Allowed values*   - *0 (get only status and sanitized file)* - *1 (get cdr details also)* |  |

Request Body application/json

Retrieve cdr details for multiple data ids

| Multiple data ids lookup request | object |  |  |
| --- | --- | --- | --- |
| dataIds | array[string] | *Up to 1000 items per request* |  |

POST /dataIdBulkLookupcURLRequestRequestsnet/httpGuzzleHttpClientOkHttpResponses application/json; charset=utf-8 Expand all200

The request has succeeded

| Headers | | | | |
| --- | --- | --- | --- | --- |
| X-Authenticated | string | Indicates the source of authentication. |  |
| X-RateLimit-Limit | string | Indicates the maximum number of requests that a client can make within a given time period. |  |
| X-RateLimit-Used | string | Indicates the number of requests that a client has made within the current time period, as tracked by the server's rate limiting system. |  |
| X-RateLimit-Remaining | string | Indicates the number of requests that a client can still make within the current time period, as determined by the server's rate limiting system. |  |
| X-RateLimit-Reset-In | string | Indicates the amount of time remaining until the rate limit resets, as determined by the server's rate limiting system. |  |
| X-RateLimit-For | string | Indicates the resource or endpoint for which the rate limit applies. |  |
| X-RateLimit-Interval | string | Indicates the time interval during which the rate limit is enforced by the server. |  |
| X-Response-Time | string | Indicates the response time expressed in milliseconds. |  |
| X-Redis-Cache | string | Indicates whether the response was served from a Redis cache. |  |
| Content-Encoding | string | Indicates the encoding strategies used on the response. |  |
| Body | | | | |
| Bulk data ids lookup results | object |  |  |
| status | string | The status of the sanitization process |  |
| reason | string | The reason for sanitization failure |  |
| cdr_details1 field | object | Details of the CDR sanitization |  |
| macros | array[object] | List of macros with sanitization details |  |
| count | integer | Count of macros |  |
| action | string | Action taken on macros |  |
| sanitizedFilePath | string | The file path of the sanitized file |  |

Expand 400

Bad request: the server cannot process the request due to something that is perceived to be a client error

 Response
## Hash Lookups

MetaDefender provides two basic ways of looking up scan results using data hashes, MD5, SHA1, and SHA256:

1. Single hash lookup
2. Multiple hash lookup

   While single hash lookup provides full scan results related to the hash,
   if found, multiple hash lookup will return a list of condensed results with
   links (data_ids) to the full scan results.
Endpoints[GET/hash/{hash}](/docs/mdcloud/metadefender-cloud-api-v4#hash-lookup) [POST/hash](/docs/mdcloud/metadefender-cloud-api-v4#hash-bulklookup) [GET/hash/{hash}/scanhistory](/docs/mdcloud/metadefender-cloud-api-v4#hash-scanhistory) [GET/hash/{hash}/badge](/docs/mdcloud/metadefender-cloud-api-v4#hash-badge) Show 
## Reputation Service

MetaDefender Cloud allows users to check IP addresses, domains, and URLs for malicious behavior using multiple IP & URL reputation sources. This functionality makes it possible to identify threats like botnets that would not be found through scanning files when accessing content. By providing a standardized interface for leading IP & URL reputation sources, MetaDefender Cloud makes it possible to obtain aggregated data on whether an IP address, domain or URL should be trusted, enabling you to monitor your network for possible threats.

MetaDefender Cloud provides two basic ways of verifying reputation for each type:

1. Single scan (Scanning IP / Domain / URL)
2. Bulk scans (Scanning list of IPs / Domains / URLs)
Endpoints[GET/ip/{observable_ip}](/docs/mdcloud/metadefender-cloud-api-v4#ip-lookup) [POST/ip/](/docs/mdcloud/metadefender-cloud-api-v4#ip-bulklookup) [GET/url/{observable_url}](/docs/mdcloud/metadefender-cloud-api-v4#url-lookup) [POST/url/](/docs/mdcloud/metadefender-cloud-api-v4#url-bulklookup) [GET/domain/{observable_domain}](/docs/mdcloud/metadefender-cloud-api-v4#domain-lookup) [POST/domain/](/docs/mdcloud/metadefender-cloud-api-v4#domain-bulklookup) Show 
## Application Information

MetaDefender Cloud allows users to leverage our threat intelligence platform by providing an extensive REST API. The **unique data set** shared through our platform is collected from **millions of live machines**. This data set offers you tremendous insights on the behavior of potential malware, in order of weeks, from endpoints used in live environments by real users. This real-time information is more valuable than information from a sandbox solution, where everything is running in a controlled and simulated environment for approximately 3 minutes.

Through our API, you will be able to retrieve all the applications that the searched hash belongs to, all the network connections made by those applications, and the other loaded components that are used by those applications. You will be able to identify, restrict, or grant access based on the correlations provided.

Endpoints[GET/hash/{exif_hash}/exif](/docs/mdcloud/metadefender-cloud-api-v4#hash-exif) [GET/hash/{peinfo_hash}/peinfo](/docs/mdcloud/metadefender-cloud-api-v4#hash-peinfo) [GET/hash/{apk_hash}/apk-manifest](/docs/mdcloud/metadefender-cloud-api-v4#hash-apkmanifest) Show 
## Data Sanitization Cdr

MetaDefender Cloud allows users to leverage our [Deep CDR (Content Disarm and Reconstruction) technology](https://www.opswat.com/products/metadefender/workflow-engine?__hstc=126361682.95764283e70d2ab6b1ea977785ef0074.1503490400344.1504248455458.1504269918167.15&__hssc=126361682.1.1504269918167&__hsfp=3138280023) by providing an extensive REST API.

Through our API, you will be able to use data sanitization (CDR) to strip out embedded objects in document files. Some targeted attacks may not be detected by traditional anti-malware engines, which is why data sanitization should be performed on document files. The CDR process provides an extra level of insurance against zero-day attacks without affecting the usability of the files. MetaDefender Cloud leverages the MetaDefender Core Deep CDR engine.

Endpoints[GET/file/converted/{dataId}](/docs/mdcloud/metadefender-cloud-api-v4#file-sanitized) [DELETE/file/converted/{dataId}](/docs/mdcloud/metadefender-cloud-api-v4#deletedelete-the-sanitized-version-of-the-file) Show 
## Malware Sample Sharing

The endpoints part of malware sharing program are designed to expose the latest malware identified by OPSWAT, both infected files, and possible false positives.

---

*These endpoints are only available to OPSWAT partners participating in the malware exchange program. If you are an antivirus vendor, or have a malware feed and want to participate in the program, please contact us at [malware-sharing@opswat.com](mailto:malware-sharing@opswat.com).*

---

The lists expose information like the hashes of the files, the engines which detected the file and the download link, so it is easy to parse the feed and identify interesting hashes before starting the download.

MetaDefender Cloud does not store the files in archives separate. So it might be the case that a downloaded file has a different hash than specified in the URL. In this case, the hash can be found inside the archive.

The feed is generated once per day. At the moment, only the current day can be accessed.

Endpoints[GET/feed/hashes](/docs/mdcloud/metadefender-cloud-api-v4#feed-hashes) [GET/feed/false-positives](/docs/mdcloud/metadefender-cloud-api-v4#feed-falsepositives) [GET/feed/false-positives/{engine}](/docs/mdcloud/metadefender-cloud-api-v4#feed-falsepositivesbyengine) [GET/file/{hash}/download](/docs/mdcloud/metadefender-cloud-api-v4#file-downloadlink) Show 
## Threat Intelligence Feed

OPSWAT's threat intelligence feed enables developers to leverage data collected from thousands of MetaDefender Cloud community users and customers. Developers, IT administrators and organizations can easily integrate our up-to-date malware threat intelligence data into their existing tools or solutions to effectively protect their organization against threats.

Use cases for the feed include:

- Organizations that want to be on the lookout for the hottest malware
- IT specialists that implement file denylist based on hashes
- Researchers analyzing trending malware on the market
- Security products that leverage threat intelligence capabilities to
  harden security measures
Endpoints[GET/feed/clean/latest](/docs/mdcloud/metadefender-cloud-api-v4#feed-latestcleanhashes) [GET/feed/infected/latest](/docs/mdcloud/metadefender-cloud-api-v4#feed-latestinfectedhashes) Show 
## Status Endpoints

Various endpoints for querying MetaDefender Cloud.

Endpoints[GET/status/version](/docs/mdcloud/metadefender-cloud-api-v4#status-version) [GET/status/maintenance](/docs/mdcloud/metadefender-cloud-api-v4#status-maintenance-get) [GET/status/enginedef](/docs/mdcloud/metadefender-cloud-api-v4#status-enginedef) Show 
## Dynamic Analysis

API calls for dynamic analysis. General information can be found here: [Dynamic analysis](https://docs.opswat.com/mdcloud/operation/dynamic-analysis)

Endpoints[POST/sandbox](/docs/mdcloud/metadefender-cloud-api-v4#sandbox-url-scan) [GET/sandbox/{sandbox_id}](/docs/mdcloud/metadefender-cloud-api-v4#sandbox-lookup) [GET/hash/{sandbox_hash}/sandbox](/docs/mdcloud/metadefender-cloud-api-v4#hash-sandbox) Show
