<!-- source: https://www.opswat.com/docs/mddrive/release-notes/release-notes -->

# MetaDefender Drive v4.4.12

View as Markdown Ask ChatGPT about this page Ask Claude about this page Connect your AI tool

|  |  |
| --- | --- |
| **Released on** **Dec 04, 2026** | This release includes new features, improvements, bug fixes. |

**New Features for MetaDefender Drive**

- **Archive password list:** MetaDefender Drive keeps up to 50 archive passwords, managed in Settings under Archive Handling, and uses them when a scan meets a password-protected archive or document.
- **Forensic collection packaging:** Collected forensic data is organised into one case folder per machine and run, scanned for threats, and packaged into a single signed archive with the threat report inside.
- **Low-memory hardware:** Systems with less than 2 GB of memory can scan with one or two engines, with the goal of running in as little as 512 MB.
- **Device-class tuning:** Threads and memory are sized to the class of machine running the scan, personal computer or workstation, so scans stay stable first and use spare resources second.
- **Engine memory protection:** When an engine runs out of memory, the scan pauses while that engine is restarted, rather than continuing against an unstable engine.
- **Disk-space Scan Error:** When a scan stops for lack of disk space, the error lists each partition's free space and the largest files, so the cause can be found without a support case.
- **Boot update popup:** A drive holding an engine package archive whose description file had gone missing showed an "update packages incomplete" popup on every boot, even after updates; the orphaned archive is now removed during offline update.

**New Features for In-Session**

- **In-Session auto start:** An In-Session scan starts on its own, without operator interaction, matching the automatic start that Boot Scan already has, so unattended stations begin scanning as soon as they are ready.
- **Engine package updates:** In-Session Scan can update its embedded engine binaries from packages delivered to the drive, so newer definitions load instead of failing on an outdated bundled engine.
- **In-Session engine startup:** An In-Session Scan engine that is incompatible with the latest definition database no longer fails to initialize, so a drive starts scanning without an engine error.
- **Enrollment failure messages:** When enrollment cannot save its settings to a drive, the operator sees a message explaining the cause, rather than finding the drive silently shown as un-enrolled during In-Session scans.

**New Features for Kiosk Integration**

- **Kiosk drive activation:** Administrators activate a drive at a Kiosk, which relays the request to the Activation Server and OPSWAT Central Management, so the drive does not need its own network connection.
- **Portable mode reliability:** Running from the drive, a nearly full drive while saving reports or a session ending during an engine update no longer corrupts reports or engines, and failed steps are reported rather than shown as success.
- **Kiosk serial number visibility:** The drive serial number appears on every Smart Touch screen — including sync error screens — so operators can identify which drive is involved without navigating away.
- **Kiosk error details:** Every Kiosk error shows its reason, where it came from and the technical details, and answers from My OPSWAT Central Management are read correctly, so a proxy 404 no longer looks like "not enrolled".
- **Engine update recovery:** When an engine file was copied incomplete, Kiosk updates failed and retrying never helped; the integration now deletes the faulty file and recopies it automatically, so no manual cleanup is needed.

**New Features for Central Management Integration**

- **Group passcode warning:** The Smart Touch Passcode modal on a group page states that a passcode can only be set per individual managed device, and points to where to set it.
- **Device name retained:** A device renamed in Central Management keeps its name and group after a reset or a group move, rather than reverting to its serial number.
- **Firmware version control:** A MetaDefender Drive connected to a kiosk upgraded past the firmware version hosted on OPSWAT Central Management; this is now handled in OPSWAT Central Management.
- **In-Session Central Management sync:** After enrollment, a running In-Session sends its heartbeat and status, and exchanges reports and settings with Central Management, without needing MetaDefender Drive Toolkit to be running.

**Improvements**

- **Engine package Version:** In-Session Scan engine rows on the Engines page show the engine package Version next to the Database, matching the Bare-Metal rows.
- **Scan type in reports:** In-Session scan reports show the same scan type in PDF and CSV as in the JSON report, so Custom, Full and Memory Scans are labelled consistently across all formats.
- **PDF report layout:** The PDF report shows the summary, device information, settings, disk status, engine status and scan paths as tables.
- **Quarantine labels:** The In-Place Quarantine card's link reads **View Quarantined Files** and opens **Restore Quarantined Files**.
- **Corner notifications:** Notifications appear as pop-ups in the screen corner, like the USB 2.0 notice.
- **Files over the size limit:** Files larger than the maximum file size are skipped at once, instead of taking seconds each on older computers.
- **In-Session logs folder:** In-Session saves its exported logs in **\MetaDefenderDriveInSession** on the drive, and MetaDefender Drive and the Toolkit keep that folder.
- **Kiosk certificate check:** In Central Management, **Import Kiosk Certificate** rejects a file that contains a private key, as **Import WiFi Certificate** does.
- **Remote Control wording:** The button reads **Lock Device**, and the status says the **Lock** action was sent rather than that the device is locked.

**Bug Fixes for Bare Metal**

- **Unmounted data partition:** When Windows leaves the drive's data partition offline without a drive letter, MetaDefender Drive Toolkit now mounts it at launch, so logs can be gathered without re-imaging. Create Drives now shows a drive Windows did not mount as "Not mounted" in orange, with the reason in its tooltip.
- **BitLocker volumes:** Re-scanning against a saved workflow baseline on a BitLocker-encrypted volume no longer fails with file path errors. Forensic collection on a mounted BitLocker disk now reads the unlocked volume and gathers the artifacts instead of returning an empty result.
- **Engine initialisation stall:** When a drive with a damaged update folder was synced and booted, engines stayed stuck on initialisation; the drive is now reported as damaged, with the repair step to take.
- **Power button:** Pressing the computer's power button opens the Exit dialog instead of shutting MetaDefender Drive down.

**Bug Fixes for In-Session**

- **Sleep during In-Session scan:** When a tablet went to sleep mid-scan, USB power was cut and the scan ended without being recorded; the interruption is now reported as an abnormally terminated scan.

**Bug Fixes for Kiosk Integration**

- **Drive enrollment:** A drive enrolled in OPSWAT Central Management no longer appears as unenrolled in Kiosk after a single stray response, and a drive that has never booted now enrolls even without a Skip by Hash database.
- **Kiosk session start:** A drive damaged by an interrupted eject is reported as corrupted and in need of reflashing rather than as unenrolled, and the toolkit writes to the drive only when something changed, so sessions start reliably.
- **Kiosk task processing:** Kiosk Integration tasks that previously failed to process now complete, so files submitted through a Kiosk reach MetaDefender Drive Toolkit without manual retries.
- **Kiosk engine updates:** Engine updates on Kiosk Integration complete instead of failing when the engine folder rename step errors, so Kiosk stations keep scanning with current engines.
- **Kiosk sync protection:** Kiosk Integration no longer overwrites a corrupted drive settings file with the Central Management copy, so connection details survive and the drive does not need reflashing.
- **Email retry:** After a recipient rejects a report, a retry emails only the recipients not reached yet, with no duplicates.
- **Every error in Details:** When a session fails in more than one way, such as email and Central Management upload, **Details** lists each error.

**Bug Fixes for Central Management Integration**

- **Session names:** Session names use the scanned computer's host name, also on dual-boot computers and BitLocker volumes unlocked after boot.
- **Smart Touch settings:** Central Management no longer shows Smart Touch Console settings for USB and LCD drives.
