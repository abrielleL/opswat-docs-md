<!-- source: https://www.opswat.com/docs/mdsdk/release-notes/november-27-2026 -->

# November 27th, 2026

View as Markdown Ask ChatGPT about this page Ask Claude about this page Connect your AI tool
## [Release Note](/docs/mdsdk/release-notes/november-27-2026#release-note)

### [Release Date](/docs/mdsdk/release-notes/november-27-2026#release-date)

- 27/11/2026

### [SDK Version](/docs/mdsdk/release-notes/november-27-2026#sdk-version)

- **Windows**: 4.3.6982.0
- **Mac**: 4.3.6370.0

### [Enhancement](/docs/mdsdk/release-notes/november-27-2026#enhancement)

#### [Windows](/docs/mdsdk/release-notes/november-27-2026#windows)

- Review baseline refresh strategy and delta package growth management

#### [Mac](/docs/mdsdk/release-notes/november-27-2026#mac)

- N/A

### [Bug Fix](/docs/mdsdk/release-notes/november-27-2026#bug-fix)

#### [Windows](/docs/mdsdk/release-notes/november-27-2026#windows)

- Fixed OneDrive update failures on unsupported Windows versions by blocking patching for builds below 10.0.19045 to ensure users receive accurate product support status instead of generic installation errors.
- Resolved a false-positive vulnerability report for MySQL Server 8.4.13 via correcting a version range typo in the VAPM data, improving the accuracy of security compliance scans for users.

#### [Mac](/docs/mdsdk/release-notes/november-27-2026#mac)

- N/A

### [New Application Support](/docs/mdsdk/release-notes/november-27-2026#new-application-support)

#### [Windows](/docs/mdsdk/release-notes/november-27-2026#windows)

- [Add Application] Detection | TEHTRIS EPP version 1.2.9, 8.26.x engine
- [Add Application] App Removal | TEHTRIS EPP version 1.2.9, 8.26.x engine
- V4|Add detection support for GlanceGuest on Windows

#### [Mac](/docs/mdsdk/release-notes/november-27-2026#mac)

- N/A

### [New Application Version Support](/docs/mdsdk/release-notes/november-27-2026#new-application-version-support)

#### [Windows](/docs/mdsdk/release-notes/november-27-2026#windows)

- AppRemover | Add removal support for Sentinel Agent 25.x through latest (signature 2860)

#### [Mac](/docs/mdsdk/release-notes/november-27-2026#mac)

- Add support for Xprotect 5372 on macOS 27.3 Beta 2

### [New Method Implementation](/docs/mdsdk/release-notes/november-27-2026#new-method-implementation)

#### [Windows](/docs/mdsdk/release-notes/november-27-2026#windows)

- [COMODO Backup] COMODO Security Solutions - Implement TerminateProcesses for COMODO Backup
- [Glance] Glance Networks, Inc. - Implement TerminateProcesses for Glance
- [Glance] Glance Networks, Inc. - Implement Run for Glance
- [Glance] Glance Networks, Inc. - Implement GetRunningState for Glance
- [Retrospect] Retrospect, Inc. - Implement GetRunningState for Retrospect
- [Retrospect] Retrospect, Inc. - Update GetVersion implementation for Retrospect
- [Retrospect] Retrospect, Inc. - Implement Run for Retrospect
- [Retrospect] Retrospect, Inc. - Implement TerminateProcesses for Retrospect
- [TEHTRIS EPP] TEHTRIS - Implement IsAuthentic for TEHTRIS EPP
- [TEHTRIS EPP] TEHTRIS - Update GetLastScanTime implementation for TEHTRIS EPP
- [TEHTRIS EPP] TEHTRIS - Update Scan implementation for TEHTRIS EPP
- [TEHTRIS EPP] TEHTRIS - Implement GetComponents for TEHTRIS EPP
- [Google Chrome] Google Inc. - Update GetInstallationDirectories implementation for Google Chrome
- [Event Log Explorer] FSPro Labs - Implement GetVersion for Event Log Explorer
- [CAM UnZip] CAM Development - Implement GetVersion for CAM UnZip
- [Quassel] KDE - Implement GetVersion for Quassel

#### [Mac](/docs/mdsdk/release-notes/november-27-2026#mac)

- [Xprotect] Apple Inc. - Update GetVersion implementation for Xprotect
- [Software Update] Apple Inc. - Update GetMissingPatches implementation for Software Update
