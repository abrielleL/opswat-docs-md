<!-- source: https://www.opswat.com/docs/cm/patch-management/patch-support-requests -->

# Patch Support Requests

Copy page[View as Markdown](https://www.opswat.com/docs/cm/patch-management/patch-support-requests.md) Summarize this page Ask ChatGPT about this page Ask Claude about this page Connect your AI tool

For AI agents: every page of this documentation is listed in [llms.txt](https://www.opswat.com/docs/cm/llms.txt), with a link to its markdown. This page is also available as [markdown](https://www.opswat.com/docs/cm/patch-management/patch-support-requests.md).

Patch Support Requests provides a centralized workflow for administrators to review, approve, and track end-user requests for application patch support before submission to OPSWAT.

- Users submit requests from MetaDefender Endpoint and can attach an installer or include a download link.
- Security teams reviews each request in My OPSWAT Central Management. Approved requests are sent to OPSWAT.
- When OPSWAT responds, the reply appears in the request record, security team receives a notification, and the requester receives an email.

Patch Support Requests is available for **Cloud** deployments only.

- [Enable Support Requests](/docs/cm/patch-management/patch-support-requests#enable-support-requests)
- [View Support Request List](/docs/cm/patch-management/patch-support-requests#view-support-request-list)
- [Approve or Reject a Request](/docs/cm/patch-management/patch-support-requests#approve-or-reject-a-request)
- [Notifications & Email](/docs/cm/patch-management/patch-support-requests#notifications--email)

## [Enable Support Requests](/docs/cm/patch-management/patch-support-requests#enable-support-requests)

Turn on support requests at the account level to let users submit them from MetaDefender Endpoint.

1. Go to **Patch Management > Settings**
2. In the **MetaDefender Endpoint UI** card, turn on **Allow users to submit application support requests**
3. Optionally, turn on the additional options below

   1. **Allow users to submit application support requests**: MetaDefender Endpoint offers Request support for applications
   2. **Allow users to upload an installer or provide a download link**: Users can attach the application's installer or a download link. Uploaded files are scanned and stored securely by OPSWAT
   3. **Approve requests automatically**: New requests skip the review and are sent to OPSWAT right away. Requests already waiting for review stay Pendi
4. Select **Save**

### [Group Settings](/docs/cm/patch-management/patch-support-requests#group-settings)

You can give a device group different rules from the rest of your account.

1. Go to **Inventory > Groups** and open the group
2. Open **Settings**
3. Turn on **Agent**. This lets the group use its own settings instead of the account's
4. Set the same three options described above

Devices in the group follow the group's settings, including **Approve requests automatically**. All other devices follow the account settings.

## [View Support Request List](/docs/cm/patch-management/patch-support-requests#view-support-request-list)

This is where you see every request and decide what to do with it.

Go to **Patch Management > Support Requests**

**Request Summary** counts requests by IT's review: **Pending**, **Approved in the Last 30 Days**, and **Rejected**. Click a number to filter the list by that review result; **Reset Filter** clears it.

Each row is one request, showing: **Status**, **Application**, **Version**, **OS**, **Device**, **Agent version**, **Submitted by**, **Submitted**, and **Decided by**. **Decided by** is the administrator who approved or rejected the request, or **Auto approve**. Select a row to open the request.

### [**Supported Actions**](/docs/cm/patch-management/patch-support-requests#supported-actions)

| **Action** | **What it does** |
| --- | --- |
| **Search** | Find a request by application name, user email, device ID, or hostname. |
| **Filter** | Narrow the list by **Review** (your decision: Pending, Approved, Rejected), **Delivery** (where the request is at OPSWAT: Submitted, Received, In Progress, Completed, Failed), or **OS**. If you choose both a Review and a Delivery filter, the list shows only requests that match both. |
| **Display Options** | Choose which columns appear and in what order. Select **Reset** to go back to the default columns. |
| **Approve / Reject** | Select one or more Pending requests, or use the menu on a row. See [Approve or Reject a Request](https://84c99fcc-82e8-4f21-b6ae-9e61f9286b8c.frame.claudeusercontent.com/_f/1796099043-a615/#r-decide). |
| **Retry** | If a request couldn't reach OPSWAT, a **Retry** button may appear next to its **Failed** status. Select it to send the request again. |

## [**View Support Request Detail**](/docs/cm/patch-management/patch-support-requests#view-support-request-detail)

Select a request to open its detail page.

| Section | Details |
| --- | --- |
| **Request Progress** | Three steps, **Submitted**, **Review** and **Delivery**. Delivery shows **Not Started** until admin approves the request, then the same status as the list. |
| **Submitted** | What the user sent   - **Application**: Application, Version, OS, Signature ID, Request Type, Vendor Link, and, for an uploaded installer, File Name, Size and its expiry date. - **Submitter**: Email, Device, Agent Version, Contact Allowed, and Comment. |
| **Review** | Approved or Rejected, by whom and when. A rejection also shows the reason and whether the requester was notified. A pending request whose installer has expired shows a warning here. |
| **Delivery** | Shows the status, details, reference numbers (Submission ID and Reference ID), when the request was sent and last updated, and OPSWAT's message. If you rejected the request, this section is empty because the request never went to OPSWAT.   - OPSWAT added support**:** **Supported Since** shows the date. - OPSWAT turned it down or has a question: the status shows **Failed**. OPSWAT's reason or question appears under **Rejection Reason**, with an **OPSWAT Contact**.    - The request couldn't reach OPSWAT: **Detail** explains why. Select **Retry** to send it again. - The request was sent by email: the status shows **Completed**, and **Detail** says *Sent to OPSWAT by email.* |
| **Download report** | Always shown on the detail page, and enabled once OPSWAT has finished with the request (completed or rejected it). |

## [Approve or Reject a Request](/docs/cm/patch-management/patch-support-requests#approve-or-reject-a-request)

Only **Pending** requests can be approved or rejected, by an administrator who can edit Patch Management. Use the buttons on the request's detail page, or select requests in the list.

**To approve a request**

1. Click **Approve**
2. Confirm. If **Confirm PIN** is enabled for your account, enter your PIN instead

The request is sent to OPSWAT. See How a Request Reaches OPSWAT.

**To reject a request**

1. Click **Reject**. If **Confirm PIN** is enabled for your account, enter your PIN first
2. Enter a **Reason**. It is saved with the request and shown to other administrators
3. Optionally select **Notify the requester** to email the reason to the user. The option is available only when the user allowed contact
4. Click **Reject**

Note An uploaded installer is kept for a limited time. When it has expired, the request shows a warning and can still be approved. The installer is still sent to OPSWAT with the request; if OPSWAT no longer has the file, delivery fails with Installer no longer available and the user needs to submit the request again.

## [How a Request Reaches OPSWAT](/docs/cm/patch-management/patch-support-requests#how-a-request-reaches-opswat)

| **Request** | **Sent as** | **Last status** |
| --- | --- | --- |
| With an uploaded installer | OPSWAT submission | Updated by OPSWAT (see Request Statuses) |
| With a download link only | OPSWAT submission, with the link | Updated by OPSWAT |
| Without an installer or a download link | Email to OPSWAT | Completed |
| From an older MetaDefender Endpoint version, with an installer | Email to OPSWAT, with a link to the installer | Completed |

- A request sent as an OPSWAT submission shows the Submission ID and OPSWAT's status:
- A request emailed to OPSWAT ends at **Completed**, with *Sent to OPSWAT by email.*

## [Request Statuses](/docs/cm/patch-management/patch-support-requests#request-statuses)

The **Status** column of the list shows IT's review until the request is approved, then the **Delivery** status of the request. Hover over a status in the list to see the reason, when there is one.

| **Status** | **Meaning** |
| --- | --- |
| Pending | Waiting for IT's review. |
| Rejected | Admin rejected the request during review. It is not sent to OPSWAT. |
| Submitted | Approved and on its way to OPSWAT, or OPSWAT has the request and hasn't answered yet. |
| Received | OPSWAT received the request. |
| In Progress | OPSWAT is reviewing or working on the request. |
| Completed | OPSWAT added support for the application, and **Download report** is available. For a request emailed to OPSWAT, Completed means the email was sent. |
| Failed | The request could not be sent (the reason is on the request; use **Retry** when offered); or OPSWAT rejected it, asked for more information, or closed it after 30 days without a response. |

## [Notifications & Email](/docs/cm/patch-management/patch-support-requests#notifications--email)

### [Notifications](/docs/cm/patch-management/patch-support-requests#notifications)

All administrators on the account get a notification when:

- A user sends a request.
- OPSWAT changes a request's status.
- A request can't be sent to OPSWAT.

Each notification names the request. Select it to open the request.

### [Email to the user](/docs/cm/patch-management/patch-support-requests#email-to-the-user)

The user gets emails only if they agreed to be contacted when they sent the request.

| When | Email |
| --- | --- |
| Admin rejects the request with **Notify the requester** | The request was rejected, with IT's reason. |
| The request is emailed to OPSWAT | The request was approved. |
| OPSWAT needs more information | OPSWAT's question, the date to respond by, and OPSWAT's contact. |
| OPSWAT completes the request | Patch support for the application is ready. |
| OPSWAT rejects the request | OPSWAT could not add support, with OPSWAT's reason. |

## [**Admin Events**](/docs/cm/patch-management/patch-support-requests#admin-events)

Navigate to **Logs > Admin Events**. Each approval or rejection is recorded as one event, for example *approved 2 patch support request(s)*. Click **View details** to list the applications and their versions. Changes to the request support settings are recorded too.
