<!-- source: https://www.opswat.com/docs/macloud-sdp/developer-guide/account-config-v3-0 -->

# Account Config v3.0

Copy page[View as Markdown](https://www.opswat.com/docs/cm/developer-guidelines/account-config-v3-0.md) Summarize this page Ask ChatGPT about this page Ask Claude about this page Connect your AI tool

For AI agents: every page of this documentation is listed in [llms.txt](https://www.opswat.com/docs/cm/llms.txt), with a link to its markdown. This page is also available as [markdown](https://www.opswat.com/docs/cm/developer-guidelines/account-config-v3-0.md).

| API version | 3.0 |
| --- | --- |
| Last Update | 12/5/2016 |
| Authentication | YES |
| Response Format | JSON |
| HTTP Method | POST |
| Rate limited | YES |
| Requests per rate limit | 10/min |

Use this API to retrieve account settings.

## [API URL](/docs/cm/developer-guidelines/account-config-v3-0#api-url)

https://gears.opswat.com/o/api/v3/configuration
## [Request Parameters](/docs/cm/developer-guidelines/account-config-v3-0#request-parameters)

| Key | Datatype | Parameter Type | Required | Description | Default |
| --- | --- | --- | --- | --- | --- |
| access_token | string | URL | Yes | access token which archived from OAuth authentication step |  |
| sections | Array of strings | Body | Yes | Specify which settings to fetch information. Available options:   - cross-domain-api: Cross-domain API setting |  |

## [Response HTTP Code](/docs/cm/developer-guidelines/account-config-v3-0#response-http-code)

See [APIs](https://www.opswat.com/docs/macloud-sdp/3.54.0/developer-guide/apis)

## [Response Parameters](/docs/cm/developer-guidelines/account-config-v3-0#response-parameters)

| Key | Datatype | Description |
| --- | --- | --- |
| <setting_name> | object | a setting name in the request.  Depend on settings, object will have different keys in response |
| cross-domain-api | object | Cross-domain API setting |
| cross-domain-api.enabled | number | Values:   - 1: API is enable on endpoints at the configured port - 0: API is disable on endpoints |
| cross-domain-api.port | number | port number which the cross-domain API is listening on endpoints |

## [Example](/docs/cm/developer-guidelines/account-config-v3-0#example)

**Request Example**

https://gears.opswat.com/o/api/v3/configuration?access_token=TEST7P9ZMJ2LBF8AMOMJLFNPMMLO953AVQ4C9YFF52R61234
 
 
Request Body:
{
"sections": ["cross-domain-api"]
}

**Response Example**

{
"cross-domain-api": {
"enabled": 1,
"port": 11369
}
}
