<!-- source: https://www.opswat.com/docs/mdemail/operating/email-history -->

# Email History

View as Markdown Ask ChatGPT about this page Ask Claude about this page Connect your AI tool
## Overview

**Audit > Email History** shows information about processing details and email related events in the system.

No auto refresh

Due to usability reasons the Email history list is not updated automatically. Click the Refresh icon to update.

N/A Scan result

The N/A *Scan result* value means that MetaDefender Core was not involved in the processing of this entry.

Such cases are:

- Notifications for blocked emails
- Released from quarantine
- Forwarded from quarantine
- Delivered for external quarantining
Empty Rule

The empty *Rule* value means that the email was not received from outside, but was generated from within Email Gateway Security.

Such cases are:

- Notifications for blocked emails
- Email alerts
- Quarantine reports
### Search

Use the search box above the list to find emails by sender, recipients, subject or message ID. To narrow the list by other fields, click **Filter** next to the search box. See *Filtering* below.

### Filtering

Click **Filter** next to the search box to open the filter panel. The list of emails can be filtered by the:

1. Date,
2. Security Rule (that processed the email),
3. Sender,
4. Recipient,
5. Sender SMTP server IP address,
6. Subject,
7. Status,
8. Scan verdict,
9. Phishing/Spam verdict (see the *Phishing/Spam verdict* section below),
10. Whether the email has attachments or not,
11. Rule priority,
12. Classifications (see [Operating/Email classifications](/operating/email-classifications)),
13. Tags (see [Operating/Email tags](/operating/email-tags)) and
14. Instances: the Email Gateway Security instance that processed the email last (see *List verbosity* below).

Multiple values

For the **security rule**, **status**, **classifications**, **phishing/spam verdict**, **tags** and **instances** filters, multiple values can be specified.

Time window

For the **date** filter a time window can be specified.

Visible Security Rules

The filter displays the Security Rules that are currently defined in the system and that are not disabled.

## List verbosity

The Email history list supports three verbosity views:

- Compact,
- Standard and
- Detailed view.

Each level shows more details of an email but can show less entries at once.

In the *Detailed view*, each entry also shows the name of the Email Gateway Security instance that processed the email last, after a server icon. Until an instance starts to process the email, it is the instance that received the email. When an instance starts to process the email, also for a retry, the name changes to that instance. For a *Failed* email, it is the instance of the last attempt. The *Instance* field of the email details shows the same value.

### Email details

Clicking an Email history list entry displays public details about the processing of the specific email.

#### Message ID

The *Message ID* field shows the value of the Message-ID email header. This header identifies the email. It is not the email ID that Email Gateway Security uses.

When an email leaves the quarantine (release, forward or rescan), Email Gateway Security creates a copy of the email. By default, it adds a random number of up to 10 digits and a hyphen in front of the Message-ID value of the copy, for example `1234567890-abc123@mail.example.com`. Each copy gets a new random number. If the email has no Message-ID header, the copy gets a new Message-ID.

For these copies the email details can show two more fields. Each field is shown only when its value is different from *Message ID*:

| Field | *Keep original Message-ID* off | *Keep original Message-ID* on |
| --- | --- | --- |
| *Message ID* | The prefixed value. This value is delivered | The prefixed value. It is kept for logging only and it is not delivered |
| *Original Message ID* | The value that the email had when it arrived | The value that the email had when it arrived |
| *Delivered Message ID* | Not shown, because it is the same as *Message ID* | The original value, without the prefix |

For details see [Keep original Message-ID](/configuration/settings#keep-original-message-id).

When address rewrite changes the Message-ID (the *Message-ID header* item of the rewrite scope), *Delivered Message ID* shows the rewritten value. The search also finds the email by this value. For details see [Address rewrite](/configuration/address-rewrite#rewrite-scope).

#### Malware scan details

Under the *Malware scan verdict* block links point to the scan details on the MetaDefender Core or MetaDefender Cloud instance where the actual scanning took place.

The component that caused a block on the MetaDefender Core or Cloud is marked with a `Blocked` indicator.

Each origianal, potentially malicious email component can be downloaded individually using the download button at the end of each line.

Risk

Downaloaded email components may be malicious or deceptive. Always download and handle email components with due care.

Results for files that had a hash lookup match and were taken from the cache are marked with a  (hash) symbol, while results for files that were actually scanned are marked with a  (chain) symbol.

In case of scan results the *Show results* link points to the result of the scan batch (the aggregated result of all the scanned files).

For both the hash lookup and the scan results, clicking the  (dropdown) symbol next to the *Show results* link each file has a individual link to its specific results.

File name mismatch

The file name in Email Gateway Security and the file name in the scan details on MetaDefender Core or MetaDefender Cloud can be different:

- Email Gateway Security shows each file with the email subject in front of the file name, for example *meeting minutes/CYBERscape.pdf*. MetaDefender Core receives only the file name, for example *CYBERscape.pdf*. MetaDefender Cloud receives the email subject and the file name
- With hash lookup, the result comes from an earlier scan of a file with the same content. That file may have had another name. On MetaDefender Cloud, it may also have come in an email with another subject

To scan the file again in these cases, use the *Force scan on mismatch* option of hash lookup. For details see the *Hash lookup* subsection in [Configuration/Policy/Scan](/configuration/policy#scan).

Broken scan details links

The scan details links utilize the Core address as specified under **Settings > Server profiles**. If Core is specified with an address that is not reachable on the machine where the actual browsing of the web management console happens, then the browser will report error.

**Example**

Core and Email Gateway Security are installed on the same machine and Core is referenced with the URI <http://127.0.0.1:8008> on Email Gateway Security. If Email Gateway Security's web management console is browsed from any other machine, then (most probably) the scan details links will be broken.

For details see [Configuration/Server profiles](/configuration/server-profiles).

#### Classifications

To reflect the risk level of a certain email, Email Gateway Security applies classifications. For details see [Operating/Email classifications](/operating/email-classifications).

#### Phishing/Spam verdict

Email Gateway Security's anti-spam and anti-phishing filters can categorize phishing and spam emails based on the content of the email.

For the list of supported categories (verdicts) see [Phishing and spam](/operating/phishing-and-spam).

#### Priority

The priority of the email is displayed in the list and in the *Email details* view. The following icons represent each priority:

1. High: **↑**
2. Low: **↓**

For details see [Configuration/Policy](/configuration/policy).

#### Processing history

The processing history section of the email details contains information about the processing of the email.

### Cleanup

#### Scheduled

Configure scheduled Email History cleanup under **Settings > Data Retention / Email history cleanup schedule**.

#### On-demand

To clean-up Email History on demand click the icon and select the time window of the cleanup.

## Operations

### Bulk email operations

Use the checkbox in front of each row to select entries (or use the checkbox in the header row to select all visible items).

Only visible selected

Only visible elements are selected. Elements that are not visible (due to pagination, search or filtering) are not selected even by the select all checkbox.

Only Failed Pending or Reprocessing can be selected

Only emails that are in the *Failed*, *Pending* or *Reprocessing* status can be selected cause these are the only emails where Email Gateway Security still has the email content to commit the operation (e.g. *Retry email*, *Delete email*, *Download email*) or the email is in a status when the operation is applicable (*Bypass email*).

For other entries the original email is not kept, hence the operations would not work.

To understand what can make an email to be *Failed* see the section *Processing status values*.

Operations that applicable to all selected

Only those operations are available that are applicable to all emails that are selected.

For example if both *Failed* and *Reprocessing* mails are in the selection, then the *Retry email* function will be available.

#### Bypass processing emails

Emails can be bypassed using the *Bypass email processing* button or action in Email history. Bypassed emails are pushed immediately to the SMTP delivery queue, skipping scanning.

Only for emails Pending or Reprocessing

Bypassing is supported only for emails that are in the *Pending* or *Reprocessing* status. These are the emails where the processing has not been started yet.

Intended for emergency situations

Bypassing is intended for emergency situations only and differs from license-based bypass.

Bypassed emails have the dedicated classification: *Ignored* (see [Email classifications](/operating/email-classifications)). Bypassing is marked in the processing history.

Bypasses also create entries in **Audit > Audit Log**. The values in `requested_email_ids` can help to navigate to the emails that were bypassed during the request.

### Failed and Forbidden emails

For emails with status Failed or Forbidden, the following operations are supported:

- Retry email: retry processing the email,
- Delete email: delete the email from Email History,
- Download email: download for further investigation or persistence.

Delete with due care

Emails in Failed and Forbidden statuses are stuck in Email Gateway Security as it could not complete processing them.

Deleting such emails from the Email History will cause those emails to not exist without the possibility to deliver them later.

### Add to Trusted senders

Entries to the *Trusted senders* list can be created directly from the properties of a certain email.

For details see [Trusted senders](/configuration/trustedsenders).

### Export to CSV

Clicking the **Export to CSV** button will export the history list (according to the actual filter conditions) to a CSV file.

Data range

The currently active filter conditions apply to the exported list.

All filtered data gets exported, even if the list expands to multiple pages.

## Differentiating forked emails

In some cases there are seemingly duplicate entries in Email history. Such cases are when an email is:

- Released from quarantine,
- Forwarded from quarantine,
- Delivered for external quarantining.

These cases are marked in Email history with the following icons in the history list:

| **Icon** | **Fork case** |
| --- | --- |
|  | Released from quarantine |
|  | Forwarded from quarantine |
|  | Delivered for external quarantining |

## Processing status values

### Workflow statuses

Emails with statuses listed below are progressing through the MetaDefender Email Gateway Security workflow.

#### Pending

Email is queued waiting to be processed.

#### Processing

Email is currently being processed.

#### Sending

Email has been processed and is being delivered to the SMTP relay server.

#### Completed

This status is deprecated since 4.4.0. It was replaced by Sent and Blocked

Email has been successfully processed and sent forward or blocked.

#### Sent

Email has been successfully processed and forwarded.

#### Blocked

Email has been blocked.

### Temporary failure statuses

Emails with statuses listed below are in automatic retry sequence.

#### Reprocessing

MetaDefender Email Gateway Security has failed to process the email and it is currently pending a retry.

**Possible causes**

- MetaDefender Core server down/not responding
- Archive engine is not active on MetaDefender Core

- Enable archive handling is not enabled for the rules on MetaDefender Core (that are defined in the Core server policies that are in use by the rules on MetaDefender Email Gateway Security)

#### Resending

MetaDefender Email Gateway Security has failed to forward the email to the SMTP relay server and is currently pending retry.

#### **Possible causes**

- SMTP relay server down/not responding
- SMTP relay server rejects the email

### Permanent failure statuses

Emails with statuses listed below require user interaction, since retry sequence is exhausted.

#### Failed

Email has exceeded the retry count and cannot be processed/delivered.

**Possible causes**

- Exhausted temporary processing failures (see [Configuration/Settings](/configuration/settings)) lead to this permanent failure status.

#### **Possible actions**

- Manually retry/delete email from the MetaDefender Email Gateway Security web interface.

#### Forbidden

No policy rule is found matching the email and requires manual delivery

#### **Possible actions**

- Manually retry/delete email from the MetaDefender Email Gateway Security web interface.

### Other statuses

#### Quarantined

Email is located in quarantine.

#### **Possible actions**

- Manually deliver/delete/forward email from the MetaDefender Email Gateway Security web interface.

#### Deleted

Emails with this status has been manually deleted by a user.
