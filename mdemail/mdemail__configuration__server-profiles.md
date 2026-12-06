<!-- source: https://www.opswat.com/docs/mdemail/configuration/server-profiles -->

# Server profiles

View as Markdown Ask ChatGPT about this page Ask Claude about this page Connect your AI tool
## [Overview](/docs/mdemail/configuration/server-profiles#overview)

Email Gateway Security is surrounded by different services that together can provide the email processing capabilities.

Such services are:

- **Outbound** email (SMTP or Microsoft 365) services to where Email Gateway Security can forward emails when processing is completed;
- **Active Directory** servers that can be used for licensing and policy rule enforcement;
- **MetaDefender Core** servers or **MetaDefender Cloud** service that can be used for additional security processing capabilities, for details see <https://www.opswat.com/docs/mdcore> or <https://www.opswat.com/docs/mdcloud> respectively;
- **MetaDefender** **Managed File Transfer** instances to where Email Gateway Security can upload attachments, for details see [Integrations/Integration with MetaDefender Managed File Transfer](/docs/mdemail/integrations/integration-with-metadefender-mft).

Email Gateway Security uses the concept of server profiles to integrate to these services.

Server profile

The server profile is an abstract representation of one or more physical server bundled into a single unit.

Using this abstraction the same server may be reused at several points of the application, potentially with different actual settings. The abstraction can also provide failover or load balancing capabilities in certain cases.

**Example**

In the image below we show an Outbound/SMTP type server profile. This profile contains two actual SMTP servers that are utilized in a *Failover* fashion (the first is the preferred one, but if that fails, then the second is attempted).

This server profile can be used in any of the security rules as the *SMTP relay server profile* (see [Configuration/Policy](/docs/mdemail/configuration/policy)).

## [MetaDefender Cloud](/docs/mdemail/configuration/server-profiles#metadefender-cloud)

Subscription required

To use MetaDefender Cloud, a live subscription is required.

Since version 5.4.0 Email Gateway Security supports scanning on MetaDefender Cloud instead of –or in addition to– on-premises MetaDefender Core servers.

To configure MetaDefender Cloud for scanning, follow these steps:

1. Create or modify a MetaDefender Core type server profile
2. Create a new server specification (click ADD NEW SERVER) or modify an existing one

3. Select the option MetaDefender Cloud and specify the MetaDefender Cloud API Key

4. From this point MetaDefender Cloud is treated as yet another server in the server preference, so either the processing fails over to it, or it is used as an additional server in the round-robin setup.

## [Microsoft 365 via Graph API](/docs/mdemail/configuration/server-profiles#microsoft-365-via-graph-api)

Starting with release 6.3.1 Email Gateway Security supports Microsoft 365 as an outbound email service through the Microsoft Graph API.

License required

Microsoft 365 integration is a licensed feature. Without the license option, the *Integration type* list still shows *Microsoft 365 integration*, but when you select it the form shows the message *Microsoft 365 integration is not available in this license plan*, and the profile cannot be configured. If you need this feature, contact your OPSWAT sales representative.

Not needed for the connector based integration

The connector based integration described on [Integrations/Microsoft 365](/docs/mdemail/integrations/microsoft-office-365), and the SMTP integration through `smtp.office365.com` (also with OAuth), use the *SMTP connection* integration type and keep working without this feature.

This feature is for customers who are allowed to connect to Microsoft 365 **only** through the Graph API. Because of the limitations below, the recommended ways to integrate to Microsoft 365 are the SMTP or the connector based integrations.

The Graph API integration requires an Azure application with the application permissions `Group.Read.All`, `GroupMember.Read.All`, `Mail.ReadWrite` and `User.Read.All`. For details see [Registering Azure applications](/docs/mdemail/configuration/azure-application).

How it works

Email Gateway Security still receives emails through its SMTP server. Only the delivery changes:

1. Every recipient is looked up in your tenant through the Graph API: a user by mail address or user principal name, or a mail-enabled group. Groups are expanded to their member users.
2. The email is created directly in the Inbox of every resolved user with the Graph [create message function](https://learn.microsoft.com/en-us/graph/api/user-post-messages?view=graph-rest-1.0&tabs=http). It is not sent through Microsoft's SMTP services.
3. If a recipient is not found in your tenant as a user or a group, the email cannot be delivered to that recipient.
SMTP server profile type changed

To simplify handling of outbound email servers, the `SMTP server` profile type has been extended to `Outbound server` type.

This new type covers both SMTP and Microsoft 365 as outbound email services.

SMTP type server profile pre release 6.3.1:

The same with the new configuration:

To integrate to Microsoft 365 as outbound service, create an *Outbound server* type server profile, set *Microsoft 365 integration* as the *Integration type*, and fill in the *Tenant ID*, the *Client ID* and the *Client secret* of the Azure application.

Limitations

As the message is created through the API instead of being sent through the SMTP services, the following limitations apply:

1. Only mailboxes of your own tenant can receive emails. The email cannot be delivered to recipients that are not found in the tenant, so this integration type cannot deliver outbound emails to the internet.
2. Some headers will be missing (the Graph API limits which headers can be created).
3. Mailbox rules do not apply (the email is not received normally, it is created in the Inbox).
4. Microsoft 365 transport rules do not apply (the email does not go through the email pipeline).
5. Such emails are not in the Microsoft 365 message trace (the email is not received, it is created).
6. Groups are expanded by Email Gateway Security: each member gets the email in their own Inbox. Members that cannot be resolved are rejected.
7. Attachments above 150 MB cannot be uploaded.
8. Emails are not signed with DKIM or ARC.
9. Throttling limits from Microsoft apply.

For recipients that are not found in the tenant, and for emails with an attachment larger than 150 MB, the delivery is retried according to the [retry settings](/docs/mdemail/configuration/settings#retry) and the security rule's [Override SMTP results](/docs/mdemail/configuration/policy#advanced) settings, and the email ends in the *Failed* status when all retries fail. The other recipients of the email still receive it. If enabled, an [Email refused by SMTP relay](/docs/mdemail/configuration/alert--notification-and-quarantine-report-emails) alert is sent for each failed attempt.

## [Sensitive data](/docs/mdemail/configuration/server-profiles#sensitive-data)

Certain server profiles require sensitive information to be configured for the server profile to work correctly.

| **Server profile type** | **Sensitive data** |
| --- | --- |
| MetaDefender Core | MetaDefender Cloud API Key |
| Outbound server | Password or Client secret |
| Active Directory | Bind password |
| MetaDefender Managed File Transfer | MetaDefender Managed File Transfer API key |

Risk of information leak

As long as TLS is not configured for the web management console, sensitive information above is sent clear-text over the network.

For details see [Configuration/Transport Layer Security](/docs/mdemail/configuration/transport-layer-security).

Risk of information leak

As long as TLS is not configured between Email Gateway Security and the server providing the service of the server profile, sensitive information above is sent clear-text over the network.

For details about configuring TLS between Email Gateway Security and server profile servers see section *Transport layer security schemes*.

## [Server specifications](/docs/mdemail/configuration/server-profiles#server-specifications)

Servers must be specified using [URI syntax](https://en.wikipedia.org/wiki/Uniform_Resource_Identifier). Multiple server specification may be added to an SMTP or MetaDefender Core type server profile. At least one server specification must exist in a server profile.

Only the following URI components are used:

[scheme]://[host]:[port]/[path]

| URI component | Supporting server profile type | Example | Service | Defaults |
| --- | --- | --- | --- | --- |
| scheme | All | **smtp**:// 10.0.0.10:25 | SMTP | smtp, smtps |
| scheme | All | **http**:// 10.0.0.10:8008 | MetaDefender Core | http, https |
| scheme | All | **ldap**:// 10.0.0.10:389 | Active Directory | ldap |
| host | All | http:// **10.0.0.10** | N/A |  |
| port | All | http:// 10.0.0.10:**25** | SMTP | 25 |
| port | All | http:// 10.0.0.10:**8008** | MetaDefender Core | 8008 |
| port | All | http:// 10.0.0.10:**8010**/vault_rest | MetaDefender Managed File Transfer | 8010 |
| port | All | http:// 10.0.0.10:**389** | Active Directory | 389 |
| path | Metadefender Managed File Transfer | http:// 10.0.0.10:25/**vault_rest** | MetaDefender Managed File Transfer | /vault_rest |

### [Server profile examples](/docs/mdemail/configuration/server-profiles#server-profile-examples)

The following list contains examples for each server profile type with reasonable defaults (all use 127.0.0.1 as host).

| **Server profile type** | **URI** |
| --- | --- |
| Outbound/SMTP | smtp://127.0.0.1:25 |
| MetaDefender Core | <http://127.0.0.1:8008> |
| MetaDefender Managed File Transfer | <http://127.0.0.1:8010/vault_rest> |
| Active Directory | ldap://127.0.0.1:389 |

### [Transport layer security schemes](/docs/mdemail/configuration/server-profiles#transport-layer-security-schemes)

To configure TLS between Email Gateway Security and the server providing the service of the server profile, the following schemes must be used:

| **Server profile type** | **TLS scheme** |
| --- | --- |
| SMTP server | smtps |
| MetaDefender Core | https |
| MetaDefender Managed File Transfer | https |

LDAP over TLS

Email Gateway Security will use TLS if the Active Directory service is listening on a TLS enabled port.

To configure TLS between Email Gateway Security and Active Directory, the Active Directory’s secure port must be used in the Active Directory type server profile's URI specification (and no need to specify *ldaps* as the scheme).

By default the secure Active Directory port is 636.

TLS must be configured on the server

For TLS to work properly, it must be configured on the server profile server.

- SMTP server: seek for guidance at the vendor of your SMTP server
- Active Directory: <https://support.microsoft.com/en-us/help/321051/how-to-enable-ldap-over-ssl-with-a-third-party-certification-authority>
- MetaDefender Core: <https://www.opswat.com/docs/mdcore/configuration/enabling-https>
- MetaDefender Managed File Transfer: <https://www.opswat.com/docs/mdmft/configuration/server-configuration#enabling-https>
## [Server preference](/docs/mdemail/configuration/server-profiles#server-preference)

Actual server in MetaDefender Core and Outbound/SMTP type server profiles can be set to a preference order in which servers are addressed for services.

### [Failover](/docs/mdemail/configuration/server-profiles#failover)

High availability order; first successfully addressed server in the list will do the service.

Always start with the first server URL in list defined in the server profile.

Fail over to the next server in the list, if the actual server fails.

Reordering servers

The order of the servers can be set by drag and drop using the ⋮⋮⋮ icon in front of the server specification (when the drag and drop is active, the mouse pointer changes to , see the image below).

### [Round robin](/docs/mdemail/configuration/server-profiles#round-robin)

Load balancing order; next successfully addressed server in the list will do the service.

Do a Round Robin selection of the Core URLs defined in the Core inventory:

1. For the first scan request use Core 1
2. If previous scan request used Core 1 then use Core 2 now,
3. ...,
4. If previous scan request used Core k then use Core k+1 now,
5. ...,
6. If previous scan request used Core n then use Core 1 now

Random robin

Instead of a real Round Robin selection, the initial server is selected in a random fashion currently:

Do a random selection of the Core URLs defined in the Core inventory.

Fail over to the next Core in the list, if the actual Core fails. Start over the selection at the end of the list and continue until the starting entry is reached.

## [MX Record lookup](/docs/mdemail/configuration/server-profiles#mx-record-lookup)

From version 5.7.1 it is possible to configure an Outbound/SMTP server profile to perform MX record lookup, instead of providing fixed SMTP endpoints for relaying emails. In the *Recipient domain MX record lookup* drop down option list, select *Route emails using MX records*. This will enable MetaDefender Email Gateway Security to use the DNS MX records configured for the recipient when relaying emails.

Unresolved recipients

In case MetaDefender Email Gateway Security is unable to locate MX records for a specific recipient domain the email can end up in Fail state (after any Retry scheme configured in the product). This will not result in an NDR being sent to the original sender and the administrator must take appropriate action when handling these failed emails.

## [SMTP Certificate based client authentication](/docs/mdemail/configuration/server-profiles#smtp-certificate-based-client-authentication)

For Outbound/SMTP server connections it is possible to configure a client certificate used to authenticate with the remote SMTP server. This requires you to first import the certificate (see [Configuration / Transport Layer Security](https://docs.opswat.com/mdemail/configuration/transport-layer-security)) and enable the option *Certificate based client authentication* in the SMTP server profile. Finally, select the imported certificate from the drop down list *Select certificate*.

## [SMTP oAuth authentication](/docs/mdemail/configuration/server-profiles#smtp-oauth-authentication)

For Outbound/SMTP server connections it is possible to configure Email Gateway Security to use OAuth when connecting to the SMTP relay. For details see [Authenticate an IMAP, POP or SMTP connection using OAuth](https://learn.microsoft.com/en-us/exchange/client-developer/legacy-protocols/how-to-authenticate-an-imap-pop-smtp-application-by-using-oauth).

The oAuth authentication requires an Azure application. For details see [Registering Azure applications](/docs/mdemail/configuration/azure-application).

## [SMTP server connection pooling](/docs/mdemail/configuration/server-profiles#smtp-server-connection-pooling)

To improve performance, Email Gateway Security can cache and reuse connections towards SMTP relays.

How it works

At the end of the processing of an email, Email Gateway Security forwards the processed email to the next hop –that is usually the mail server for inbound emails– via SMTP. This next hop is configured in the rule matching the email, under **Security Rules / rule / GENERAL / SMTP relay server profile** (see [Configuration/Policy](/docs/mdemail/configuration/policy)). The value must be an SMTP type server profile configured under **Settings > Server Profiles**.

When an email is forwarded to the relay, an SMTP handshake must happen while a TCP connection must be established. This is a time-consuming, resource-intensive task that can slow the email processing down, especially under a heavy load.

To contain the time loss caused by establishing SMTP connections, Email Gateway Security can reuse already established connections, these are kept in the connection pool.

1. If the pool is empty, and a new SMTP connection is needed, then the connection gets established.
2. If the pool is not full yet, and the communication completes over an SMTP connection, then this connection is placed into the pool for later reuse.
3. If an SMTP connection is needed, and there is an idle connection in the pool, then it is taken from the pool and reused for this connection.
4. If the pool is full, and the communication completes over an SMTP connection, then this connection is disconnected.
5. If a connection in the pool has not been reused for the configured time, then it gets disconnected.

The following options are available:

| **Option** | **Default** | **Min** | **Max** | **Description** |
| --- | --- | --- | --- | --- |
| Enable connection pooling | Off | N/A | N/A | Enable or disable SMTP connection pooling. |
| Pool size | 20 | 1 | 999 | Maximum number of SMTP connections kept in the pool for reuse purposes. |
| Pool expiry | 180 | 1 | 60 000 | If the pooled SMTP connection has not been used for the time window configured here, then it gets disconnected. |

SMTP server limitations

Please note, that most SMTP servers limit the number of parallel inbound SMTP connections. This must be taken into consideration when configuring connection pooling in Email Gateway Security.

Microsoft Exchange Server limitations

For details about limitations on number of connections in case of the Microsoft Exchange Server, see <https://docs.microsoft.com/en-us/exchange/mail-flow/message-rate-limits>.

## [Address rewrite](/docs/mdemail/configuration/server-profiles#address-rewrite)

From version 6.4.3, server profiles of the *Outbound server* type have two address rewrite settings: **Address rewrite** and **Classification**. Both integration types, *SMTP connection* and *Microsoft 365 integration*, have them.

**Address rewrite**

Select which address rewrite entry rewrites the sender and recipient addresses of the emails that this server profile delivers:

- *Inherited:* the default address rewrite entry is used, if there is one. This is the default value
- *No rewrite:* addresses are not rewritten
- An address rewrite entry

A security rule can override this setting. For details see [Address rewrite](/docs/mdemail/configuration/address-rewrite).

**Classification**

Select where this server profile delivers emails:

- *None:* in both directions. This is the default value
- *Internal:* to your internal mail servers
- *External:* to the internet

The classification is used only for emails without a security rule: quarantine forwards, forwards of blocked emails and external quarantine copies. *Internal* uses the internal mapping rules of the entry, *External* uses the external mapping rules, and with *None* these emails are not rewritten. For emails that match a security rule, the direction of the rule decides which mapping rules are used.

The setup wizard sets *Internal* on the outbound server profile that it creates. After an upgrade to version 6.4.3, existing server profiles have *None*.

Server profiles of the *Outbound multi-delivery* type have no address rewrite settings. Each copy uses the settings of the *Outbound server* type server profile that delivers it.

## [Outbound multi-delivery server profiles](/docs/mdemail/configuration/server-profiles#outbound-multi-delivery-server-profiles)

Server profiles with the *server profile type* `Outbound multi-delivery` act like *outbound demultiplexers*.

Such server profiles can contain multiple `Outbound server` type server profiles. When an `Outbound multi-delivery` type server profile is set for a *Security rule* as the [*SMTP relay*](/docs/mdemail/configuration/policy#smtp-relay), the email gets delivered to **all** Outbound server type server profiles at the end of processing.

Preferences and error handling

For each member `Outbound server` type server profile the configured server preference, error handling and retry settings apply normally.

Potential data leak

When Outbound multi-delivery is in use to hide internal or secret networks or domains, details of these networks or domains may be revealed by email alerts or NDR messages configured by administrators.

## [MetaDefender Core server webhook callbacks](/docs/mdemail/configuration/server-profiles#metadefender-core-server-webhook-callbacks)

Not applicable for MetaDefender Cloud

Webhook callbacks are not applicable for MetaDefender Cloud connections.

Traditionally Email Gateway Security polls MetaDefender Core regularly for processing results.

Enabling webhooks, MetaDefender Core can actively notify Email Gateway Security when processing results are ready.

## [Property validation](/docs/mdemail/configuration/server-profiles#property-validation)

Some of the server profile properties have cross-dependencies and as so must match.

| Server profile type | Server specifications (URI) allowed schemes |
| --- | --- |
| Outbound/SMTP | smtp |
| Outbound/SMTP | smtps |
| MetaDefender Core | http |
| MetaDefender Core | https |
| MetaDefender Managed File Transfer | http |
| MetaDefender Managed File Transfer | https |
| Active Directory | ldap |
| Active Directory | ldaps |

| **Server specifications (URI) scheme** | **Transport level encryption allowed values** |
| --- | --- |
| smtp | None |
| smtp | StartTLS optional |
| smtp | StartTLS required |
| smtps | Irrelevant If smtps scheme is specified then the SMTP connection is established over TLS irrelevant of the setting of *Transport level encryption*. |
| http ldap | N/A |
| https ldaps | N/A If https or ldaps scheme is specified then the HTTP or LDAP connection is established over TLS. |

## [Testing the configuration](/docs/mdemail/configuration/server-profiles#testing-the-configuration)

Clicking the *Save* button the connection will be tested first. The test consists of two steps:

1. Syntactical validation of the values
2. Connection test

Only working configuration saved

If the test fails, then the server profile can not be added.

### [Syntactical validation](/docs/mdemail/configuration/server-profiles#syntactical-validation)

The correctness of the provided values is validated:

1. *Server profile name* must be unique
2. The *URI address* values must conform with the URI syntax with the restriction listed at section *Server specifications*
3. Cross dependencies must match (see the *Property validation* section)

### [Connection test](/docs/mdemail/configuration/server-profiles#connection-test)

If the syntactical validation pass, then each server specification is tested for a successful connection.

### [Limitations](/docs/mdemail/configuration/server-profiles#limitations)

No TLS testing

Currently the connection is tested without using TLS (when configured at all).
