<!-- source: https://www.opswat.com/docs/supply-chain/operating/cves -->

# CVEs

The **CVEs** tab of the Reports page is the vulnerability-centric view of your scan results: every CVE found across your scans, listed once, even when it affects multiple packages or repositories. The severity summary at the top shows the total number of vulnerabilities by severity:

![](https://uploads.developerhub.io/prod/jdK6/2yibgyhjbg0ejvsu017kmi98hh5cb3ughjax3ox95ej8yaqd6qwlfo4fdh41xhi4.png)

For each CVE you can see its severity, the CWE, the affected package, the repositories where it was found, and the version that fixes it. Use the search field to find a CVE, and the severity summary to filter by severity. Use the arrow at the end of the row to open the CVE reference in a new tab.

## CVE details

Expand a row to see the details of the CVE: the description, the CVSS score and vector, the CWE, the published and last modified dates, and the references:

![](https://uploads.developerhub.io/prod/jdK6/zm4worrg1oqfgvj2gyn9b54elqq48f5zd38uzofwvgsbqsgi63j4633q3roe4ug3.png)

## CVE status

Set a status on a CVE to record your verdict for a package. An administrator sets the status. The Read-Only Administrator cannot set it.

Click the flag icon at the end of a CVE row. You find the icon on the **CVEs** tab of the Reports page and on the CVE list of a package version. The **CVE status** panel opens:

![](https://uploads.developerhub.io/prod/jdK6/8emoj65psp2z0i4ylmvozersdobspueyzy3vgby9y8r87gky0izywqs4zkm4mibl.png)

Select a **Status**:

| Status | Meaning | In risk totals |
| ---- | ---- | ---- |
| Affected | The CVE applies. Add an action statement, for example: update to 4.17.21. | Yes |
| Under investigation | You have not decided yet. | Yes |
| Fixed | The CVE is fixed. | Yes |
| Not affected | The CVE does not apply. Select a justification. | No |
| Ignore | The CVE is a false positive. | No |

For **Not affected**, select a **Justification**, for example **Code not reachable**. For **Affected**, enter an **Action statement**. For the other statuses, enter a **Reason**.

In **Apply to**, select **All repositories** or **Selected repositories**. The status applies to the latest scan of each repository and to all future scans. Older scans keep their results.

Click **Save**. Ignored and not affected CVEs stay in the list with their status. They do not count in the severity totals, the risk score or the dashboard.

![](https://uploads.developerhub.io/prod/jdK6/k11047mw8i3zo6p9z8p9qdalivsk2ksy2tmwqf6y3vtoojsnr1vw6x3mkjatzkaw.png)

To remove a status, click **Remove flag** at the end of the row.

### Filter by status

Use the status filter to show **All statuses**, **Open** CVEs, or **Flagged** CVEs. The header shows how many CVEs are flagged.

### Exports

CSV and PDF exports show the status of each CVE. They do not count ignored and not affected CVEs. The CycloneDX export includes the status of each CVE as a VEX analysis.

To set the statuses of many CVEs at once, see [VEX Import](https://www.opswat.com/docs/supply-chain/operating/vex-import).

---

[All pages in this documentation](https://www.opswat.com/docs/supply-chain/llms.txt)
