<!-- source: https://www.opswat.com/docs/macloud-sdp/developer-guide/account-details-v3-0 -->

# Account Details v3.0

Copy page[View as Markdown](https://www.opswat.com/docs/cm/developer-guidelines/account-details-v3-0.md) Summarize this page Ask ChatGPT about this page Ask Claude about this page Connect your AI tool

For AI agents: every page of this documentation is listed in [llms.txt](https://www.opswat.com/docs/cm/llms.txt), with a link to its markdown. This page is also available as [markdown](https://www.opswat.com/docs/cm/developer-guidelines/account-details-v3-0.md).

| API version | 3.0 |
| --- | --- |
| Last Update | 11/27/2018 |
| Authentication | YES |
| HTTP Method | GET |
| Rate limited | YES |
| Requests per rate limit | 10/min |
| Response Format | JSON |
| Change History | 11/27/2018: added "license_key" into the json response |

Use this API to fetch your account details

## [API URL](/docs/cm/developer-guidelines/account-details-v3-0#api-url)

https://gears.opswat.com/o/api/v3/account
## [Response Parameters](/docs/cm/developer-guidelines/account-details-v3-0#response-parameters)

| Key | DataType | Description |
| --- | --- | --- |
| name | string | Account Name |
| email | string | Owner email address |
| last_login | string | The last date when the owner user logged into My OPSWAT Central Management console |
| date_created | string | Date when the account was created |
| devices_allowed | int | Maximal number of devices is allowed to be monitored by on the account |
| devices_used | int | Number of monitored devices on the account |
| devices_uncompliant | int | Number of non-compliant devices |
| devices_critical | int | Number of devices with critical issues |
| devices_issues | int | Number of devices with issues |
| devices_unknown | int | Number of unknown devices |
| license_key | string | Account license key |

## [Request Parameters](/docs/cm/developer-guidelines/account-details-v3-0#request-parameters)

| Key | Datatype | Parameter Type | Required | Description | Default |
| --- | --- | --- | --- | --- | --- |
| access_token | string | Header | Yes | access token which archived from OAuth authentication step |  |

## [Response HTTP Code](/docs/cm/developer-guidelines/account-details-v3-0#response-http-code)

See [APIs](https://www.opswat.com/docs/macloud-sdp/3.54.0/developer-guide/apis)

## [Example](/docs/cm/developer-guidelines/account-details-v3-0#example)

**Example Request:**

https://gears.opswat.com/o/api/v3/account?access_token=TEST7P9ZMJ2LBF8AMOMJLFNPMMLO953AVQ4C9YFF52R61234

**Example Response**

{
"name": "OPSWAT IT",
"email": "opswat_it@opswat.com",
"last_login": "2017-03-09T08:00:00Z",
"date_created": "2013-10-04T08:00:00Z",
"devices_allowed": 500,
"devices_used": 120,
"devices_uncompliant": 5,
"devices_critical": 0,
"devices_issues": 10,
"devices_unknown": 0,
"license_key": "testcccd3e7201ee83e2c4b9f6dfc96c"
}
## [History](/docs/cm/developer-guidelines/account-details-v3-0#history)

| Action | Version | URL |
| --- | --- | --- |
| Account Details | 2.0 | [Account Details v2.0](/docs/cm/developer-guidelines/account-details-v2-0) |
