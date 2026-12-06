<!-- source: https://www.opswat.com/docs/mddrive/process/results--management -->

# Results Management

View as Markdown Ask ChatGPT about this page Ask Claude about this page Connect your AI tool
### [Analyze Reports](/docs/mddrive/process/results--management#analyze-reports)

The Reports page has:

- a chart of all scans;
- interactive charts per scan;

A graphical representation of all scans run by a MetaDefender Drive

- **Device** and **Date** filters.

Filtering scan reports by Device and Date

Next steps: transfer the clean files, or [remove the files with identified threats](https://docs.opswat.com/mddrive/process/remove-identified-threats).

### [Rename Existing Reports](/docs/mddrive/process/results--management#rename-existing-reports)

A new report is named *"host name, brand name, scanned disk label"*. Click the **Pen icon** to rename it:

Rename a report with the Pen icon

### [Create a Workflow Based on a Scan Configuration](/docs/mddrive/process/results--management#create-a-workflow-based-on-a-scan-configuration)

Save the last scan's settings and paths as a workflow:

Create a Workflow from the last scan

1. Click **Create a Workflow**.
2. Name it (hostname/brand name is suggested, as for reports).
3. It is stored under **Workflow** settings.

See [Using Workflows](https://docs.opswat.com/mddrive/process/processing-workflows) .

### [Rescan and Detect Delta Change in Data](/docs/mddrive/process/results--management#rescan-and-detect-delta-change-in-data)

If a workflow has a baseline, click **Rerun** (Workflows page) or **Run this scan again** (Reports page).

Run this scan again

Every file in the workflow's path is compared with the baseline; the report lists the differences. See [Using Workflows](https://docs.opswat.com/mddrive/process/processing-workflows) .

### [Save Reports in Different Formats](/docs/mddrive/process/results--management#save-reports-in-different-formats)

When done, the Drive tells you the final report is saved in */reports* on the NTFS */MetaDefender Drive* partition, so it is kept after power-off and unplugging.

**Formats:** JSON (default), TXT, PDF, CSV.

Scan report saving options

### [PDF Report Layout](/docs/mddrive/process/results--management#pdf-report-layout)

- Page 1 starts with the OPSWAT logo, a one-line summary and the final verdict with its icon.
- **Report Summary**, **Device Information**, **Settings** (archive settings and Unsafe Device conditions), **Disks Status and Remediation**, **Engine Status** and **Scan Paths** are tables.
- The file sections, such as **Infected Files**, list each file with its **Filename**, **SHA256** and **Result**.
- A dashed line closes each section; each page ends with its page number.

Top of page 1: logo, summary and verdict

Scan Paths table

A file entry: Filename, SHA256 and Result

### [Differential Scan Indicator in Reports](/docs/mddrive/process/results--management#differential-scan-indicator-in-reports)

After a differential scan, the JSON, TXT and PDF report summaries say so.

Report summary of a differential scan

### [Save Clean File Reports](/docs/mddrive/process/results--management#save-clean-file-reports)

**Clean File Reports** saves a list of the clean files, with their hashes, on the Drive.

Info

It slows the scan and uses more drive space.

A sample file report with files' hash

## [Sync Reports for Central Management](/docs/mddrive/process/results--management#sync-reports-for-central-management)

With [OPSWAT Central Management](https://docs.opswat.com/ocm) set up, click **Sync All Reports** on the Reports page to send the reports there.

The Reports page showing the status of syncing reports with OPSWAT Central Management

When done, the status reads *"All Reports Synced Successfully"*:

The Reports page showing the status after all reports have been synced with OPSWAT Central Management

Bare Metal and In-Session reports can be sent to Central Management from:

- MetaDefender Drive booted in Bare Metal
- MetaDefender Drive In-Session
- MetaDefender Drive plugged into a running Kiosk

Upload after each scan is set by **Auto sync after scan** in the Drive's Central Management policy. See [Manage MetaDefender Drives with OPSWAT Management](/docs/mddrive/configuration/managing-drives-with-central-management).

## [Delete Reports](/docs/mddrive/process/results--management#delete-reports)

Delete reports to save space, in one of these ways.

**Delete Reports from Preferences**:

1. Go to **Preference → Reports → Delete Reports**.

   Preferences > Reports > Delete Reports
2. Click **Delete** to confirm.

**Auto Remove Reports after synced to Central Management**:

1. When enrolling with Central Management, enable **Remove after synced**.

   Remove after synced, set when enrolling
2. Synced reports are then removed automatically.

**Manually Delete Reports**:

1. On the Reports page, select the reports. **Sync important reports to Central Management first: this can't be undone.**

   Select the reports to delete
2. Click **Delete** to confirm.

   Confirm the deletion
