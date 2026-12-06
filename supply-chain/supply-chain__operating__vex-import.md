<!-- source: https://www.opswat.com/docs/supply-chain/operating/vex-import -->

# VEX Import

A VEX (Vulnerability Exploitability eXchange) document states whether a product is affected by a CVE. Import a CycloneDX VEX file to set the status of many CVEs at once. An administrator imports the file.

## Supported files

- One CycloneDX JSON file, spec version 1.4, 1.5 or 1.6.
- At most 10 MiB and 20,000 statements.
- Each statement identifies the package by purl, with a version.

MDSSC maps each VEX state to a CVE status:

| VEX state | CVE status |
| ---- | ---- |
| `exploitable` | Affected |
| `in_triage` | Under investigation |
| `resolved`, `resolved_with_pedigree` | Fixed |
| `not_affected` | Not affected |
| `false_positive` | Ignore |

The justification, the detail and the responses of each statement are imported too.

## Import a VEX file

1. Open **Import VEX**: on the **CVEs** tab of the Reports page, to choose the scope yourself; or on a report, to apply the file to the repository and branch of that report.
2. Drop the file or click to browse.

![](https://uploads.developerhub.io/prod/jdK6/3arj4s9h56my6if6p41xnq9v3rjzrz4cofyogwnn464yhjqhyf7u0ux5zsgz2wnz.png)

3. In **Repository and branch**, select one branch of a repository, or select the repository marked **This repository** to cover all its branches. Branch patterns are not supported.
4. Click **Preview**. MDSSC lists each statement with its outcome:

![](https://uploads.developerhub.io/prod/jdK6/m7glyfh9ww3u63jtucuwva0vilvuoub9p94gdbii2ys88ubkfjvcy9wtx0dnz67n.png)

| Outcome | Meaning |
| ---- | ---- |
| New | The CVE has no status. The VEX status applies. |
| Same | The CVE already has this status, justification and detail. Nothing changes. |
| Conflict | The CVE has a different status. Choose **Apply VEX** or **Keep current**. |
| Pending | No scanned package or CVE matches the statement in the selected scope. The statement is skipped. |
| Invalid | The statement cannot be read, for example the purl has no version. The statement is skipped. |

Conflicts apply the VEX status by default. Use **Keep all** or **Apply all** to decide all conflicts at once.

5. Click **Apply**. The import runs in the background. A banner on the Reports page shows its progress.

If the CVE statuses change after the preview, the apply stops. Preview the file again.

## Imported VEX files

After an import, the Reports page shows a **VEX applied** banner with the number of recent imports. A report with VEX statuses shows the same banner with the number of flagged CVEs. Click **View imported VEX files** to see each recent import, its scope and its result.

![](https://uploads.developerhub.io/prod/jdK6/3fg0d0gzdz8bvwkfk9k8ay8ddehicjulsaxvhuo0f35yo9rukh19k2rvulrposz8.png)

![](https://uploads.developerhub.io/prod/jdK6/577qohbwkin7n55ecktinucfgabxgdiaki4naep7dtbebsiis5od80k59f25nc2r.png)

In the CVE list, a status from a VEX file shows **Imported from VEX**.

## Undo an import

In **Imported VEX files**, click the undo icon of an applied import. MDSSC restores the CVE statuses that were in place before the import. A CVE that changed after the import keeps its current status.

You can undo an import for 30 minutes after it is applied.

## Export

The CycloneDX export includes the imported statuses.

---

[All pages in this documentation](https://www.opswat.com/docs/supply-chain/llms.txt)
