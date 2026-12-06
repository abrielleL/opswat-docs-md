<!-- source: https://www.opswat.com/docs/mdemail/configuration/telemetry -->

# Telemetry

View as Markdown Ask ChatGPT about this page Ask Claude about this page Connect your AI tool

MetaDefender Email Gateway Security can export operational metrics to OTLP (OpenTelemetry Protocol) compatible collectors. Telemetry gives operators live visibility into licensing status, email processing performance, pipeline health, scanning activity and host resources from their own monitoring dashboards, and can optionally share the same metrics with OPSWAT to support product improvement and faster support.

Disabled by default

Telemetry is disabled by default, on new installations and after upgrades alike.

No sensitive data

Exported metrics contain product health data only: no email content, addresses, or other personal or sensitive data is ever transmitted.

## [Configuring telemetry](/docs/mdemail/configuration/telemetry#configuring-telemetry)

Telemetry is configured on **Settings / Telemetry**. Access to this page requires the dedicated **Telemetry** right (for details see [Roles](/docs/mdemail/configuration/users#roles)).

Disabled by default

The Telemetry right is disabled by default for each role except *Administrators*.

| Option | Description |
| --- | --- |
| **Enable telemetry** | Master switch. Enables or disables telemetry data collection. When disabled, no metrics are collected or sent. |
| **Send telemetry to OPSWAT** | Sends the collected telemetry to OPSWAT for analysis. Turning this on automatically adds the OPSWAT Collector (`https://egs-telemetry.metadefender.com:4318/v1/metrics`) to the list of collectors as a read-only entry. |
| **Collector list** | The collectors that receive the metrics. Metrics are exported to every configured collector simultaneously. Each entry shows the Metric Endpoint URL, whether an API key is set, and the protocol used. |

To register your own collector, select **Add collector** and provide:

- **Metric Endpoint URL** — the OTLP metrics endpoint of your collector
- **Use API Key authentication** — enable when the collector requires an API key, then enter the key in the **API Key** field

The transport protocol (OTLP over HTTP or gRPC) is derived from the endpoint URL and displayed in the **Protocol** column of the collector list.

Collector connections always use TLS (Transport Layer Security) 1.2 or newer with certificate verification. Metrics are exported once per hour by default. To change the interval, use `telemetry_export_interval_ms` in [Registry configuration](/docs/mdemail/configuration/registry-configuration). Configuration changes take effect without a service restart.

Network requirements

When **Send telemetry to OPSWAT** is enabled, the product must be able to reach the OPSWAT Collector on port 4318 (HTTPS) or 4317 (gRPC). For details see [Ports](/docs/mdemail/installation/prerequisites#ports).

Telemetry follows the product proxy configuration; environment proxy variables are never used. For details see [Proxy configuration](/docs/mdemail/configuration/settings#proxy-configuration).

Auditing

The following telemetry actions are recorded in the [Audit Log](/docs/mdemail/operating/audit-log):

- enabling or disabling telemetry,
- changing the **Send telemetry to OPSWAT** setting, and
- adding, editing, or removing collectors.
## [Exported metrics](/docs/mdemail/configuration/telemetry#exported-metrics)

All metrics are gauges. Metrics that count events, for example `files_scanned`, report the count for the last export interval.

Metrics with the `egs_` prefix are specific to Email Gateway Security. Metrics without the prefix have the same names as in other MetaDefender products.

**Licensing**

| Metric | Unit | What it reports |
| --- | --- | --- |
| `egs_license_days_remaining` | days | Days until the current license expires |
| `egs_licensed_users` | users | Licensed users currently in use |
| `egs_licensed_users_entitlement` | users | Maximum number of licensed users allowed by the license. `-1` means unlimited |

**Email processing**

| Metric | Unit | What it reports |
| --- | --- | --- |
| `egs_job_queue_depth` | emails | Total number of emails waiting in the processing queue |
| `egs_oldest_pending_job_age_seconds` | seconds | Age of the oldest unprocessed email job |
| `egs_emails_in_state` | emails | Number of email jobs per processing state. Attribute `state`: `pending`, `processing`, `sending`, `reprocessing`, `resending` |
| `egs_p50_email_delivery_duration` | ms | Median time between receiving and delivering an email. Only delivered emails are counted. Attributes `direction` (`inbound`, `outbound`) and `bypassed` (`true`, `false`) |
| `egs_p95_email_delivery_duration` | ms | 95th percentile of the same time |

**Scanning**

| Metric | Unit | What it reports |
| --- | --- | --- |
| `p50_duration` | ms | Median time from sending an email to MetaDefender Core until the result comes back. Attribute `function`: `scan` |
| `p95_duration` | ms | 95th percentile of the same time |
| `files_scanned` | files | Files scanned by MetaDefender Core |
| `files_sanitized` | files | Files sanitized by Deep CDR |
| `threats_prevented` | emails | Emails blocked because a threat was found |
| `files_dlp_flagged` | files | Files that the Proactive DLP policy blocked or redacted |
| `files_in_sandbox` | files | Files that got a sandbox verdict |
| `files_scan_error` | scan attempts | Failed scan attempts. Attribute `error_reason`: `failure`, `busy`, `timeout`, `unavailable`, `refused_invalid_license`, `no_agent_response`, `agent_task_failure` |
| `scans_by_verdict` | files | Files per scan verdict. Attribute `verdict`: `no_threat_detected`, `infected`, `suspicious`, `not_scanned`, `failed`, `cancelled`, `other`. Attribute `result_code`: the numeric result of MetaDefender Core |

**Host resources**

| Metric | Unit | What it reports |
| --- | --- | --- |
| `cpu_utilization` | ratio (0.0–1.0) | CPU in use on the host |
| `memory_utilization` | ratio (0.0–1.0) | Physical memory in use on the host |
| `data_storage_usage_bytes` | bytes | Space in use on the volume that holds the data directory |
| `data_storage_capacity_bytes` | bytes | Total size of the volume that holds the data directory |
| `database_storage_usage_bytes` | bytes | Space that Email Gateway Security uses in its own database schema |
| `database_storage_capacity_bytes` | bytes | Total size of the volume that holds the database |

**Features**

| Metric | Unit | What it reports |
| --- | --- | --- |
| `feature_enabled` | 1 or 0 | Whether a feature is in use (1) or not (0). Attribute `feature`: `egs_feature_antispam`, `egs_feature_exchange_integration`, `egs_feature_recipient_quarantine`, `egs_feature_m365` |

**Address rewrite**

| Metric | Unit | What it reports |
| --- | --- | --- |
| `egs_address_rewrite_entries` | entries | Number of address rewrite entries |
| `egs_address_rewrite_rules` | rules | Enabled security rules per `direction` and address rewrite selection (`rewrite`: `inherit`, `none`, `entry`). Rules that use the deprecated SMTP rewrite are not counted |
| `egs_address_rewrite_profiles` | server profiles | Outbound server profiles per `classification` and address rewrite selection (`rewrite`) |
| `egs_smtp_rewrite_rules` | rules | Enabled security rules that use the deprecated SMTP rewrite |
| `egs_addresses_rewritten` | addresses | Rewritten addresses per `direction` and `part` (`envelope`, `header`) |
