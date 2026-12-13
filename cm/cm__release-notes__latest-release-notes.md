<!-- source: https://www.opswat.com/docs/cm/release-notes/latest-release-notes -->

# SaaS Release Note

Copy page[View as Markdown](https://www.opswat.com/docs/cm/release-notes/latest-release-notes.md) Summarize this page Ask ChatGPT about this page Ask Claude about this page Connect your AI tool

For AI agents: every page of this documentation is listed in [llms.txt](https://www.opswat.com/docs/cm/llms.txt), with a link to its markdown. This page is also available as [markdown](https://www.opswat.com/docs/cm/release-notes/latest-release-notes.md).

| **Version** | **v10.8.26121** |
| --- | --- |
| **Release date** | Dec 1, 2026 |
| **Release Summary** | This release adds the capability to review and approve patch support requests and custom email subjects for notification groups, giving administrators more control over end-user patch requests and alert routing, and ring-based deployments for updating Kiosk instances. |

## [Endpoint Security Solution](/docs/cm/release-notes/latest-release-notes#endpoint-security-solution)

Enhancements **Review and Approve Patch Support Requests from Managed MetaDefender Endpoint**

Administrators can now review, approve, or reject application patch support requests submitted by end-users before they are sent to OPSWAT via Support Requests page.

Refer to [Patch Support Requests](/docs/cm/patch-management/patch-support-requests) guidelines for details.

Bug Fixes **Fixed Scroll Position Issue When Selecting Devices on the Endpoint Tab**

Fixed an issue where selecting a device in the **Inventory > Devices > Endpoint** tab scrolled the device list back to the top. The list now maintains its scroll position during device selection.

## [Additional Features](/docs/cm/release-notes/latest-release-notes#additional-features)

Enhancements **Custom Email Subjects for Notification Groups**

Administrators can now set a custom subject line for each email notification group, making it easier to identify which account sent an alert and route notifications in ticketing systems.

Bug Fixes **Fixed Search Responsiveness in Applications Inventory**

Fixed an issue where the search in Inventory > Applications ran after every character typed.
