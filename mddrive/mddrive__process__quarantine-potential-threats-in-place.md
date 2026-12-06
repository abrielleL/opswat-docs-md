<!-- source: https://www.opswat.com/docs/mddrive/process/quarantine-potential-threats-in-place -->

# Quarantine Potential Threats In-Place

View as Markdown Ask ChatGPT about this page Ask Claude about this page Connect your AI tool

MetaDefender Drive can **quarantine detected files in place** during scans: they stay on the source volume and can be restored.

Each quarantined file is:

- Moved to `\OPSWAT_Quarantine\` on the same source volume as the original file.
- Stored as a **ZipCrypto-encrypted** ZIP.
- Accompanied by a plain-text Quarantine Record that identifies the original file.
- Restorable from the host Windows, Bare Metal or In-Session: [Restore Quarantined Threats](/process/restore-quarantined-threats).
- Synced to, and viewable in, Central Management when the Drive is enrolled.

  Quarantined files in Central Management
- **Collected in Forensic Collection** too.

  Quarantined files in a Forensic Collection

## Quarantine Settings

Bare Metal and In-Session use the same two checkboxes. Both are off by default, sync from Central Management and persist across reboots.

| Enable Quarantine | Automatically quarantine detected files | After a scan with threats |
| --- | --- | --- |
| Off | (greyed out) | No quarantine. |
| On | Off | The **Quarantine detected files** pop-up asks which files to quarantine, before the report is generated. **Skip** leaves them as they are. |
| On | On | All detected files are quarantined automatically, with no pop-up. |

While quarantining, the scan screen shows a counter, a separate progress bar and the file being processed.

In manual mode, if you cancel during quarantine, the current file is completed or rolled back; files already quarantined stay quarantined.

## Rescan Behavior

Valid quarantine ZIPs in `\OPSWAT_Quarantine\` are skipped by later scans and are not reported as threats.

## Step by Step

- [Quarantine Potential Threats after a Bare Metal Scan](/process/quarantine-threats-bare-metal-scan)
- [Quarantine Potential Threats after an In-Session Scan](/process/quarantine-threats-in-session-scan)
- [Restore Quarantined Threats](/process/restore-quarantined-threats)
