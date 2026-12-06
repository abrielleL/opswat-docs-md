<!-- source: https://www.opswat.com/docs/mdsdk/release-notes/november-23-2026 -->

# November 23rd, 2026

View as Markdown Ask ChatGPT about this page Ask Claude about this page Connect your AI tool
## [Release Note](/docs/mdsdk/release-notes/november-23-2026#release-note)

### [Release Date](/docs/mdsdk/release-notes/november-23-2026#release-date)

- 23/11/2026

### [SDK Version](/docs/mdsdk/release-notes/november-23-2026#sdk-version)

- **Linux**: 4.3.5944.0

### [Enhancement](/docs/mdsdk/release-notes/november-23-2026#enhancement)

#### [Linux](/docs/mdsdk/release-notes/november-23-2026#linux)

- N/A

### [Bug Fix](/docs/mdsdk/release-notes/november-23-2026#bug-fix)

#### [Linux](/docs/mdsdk/release-notes/november-23-2026#linux)

- Fixed an issue on Linux where, when the SDK ran as root with a non-root user logged in, package-manager commands used for product detection, version checks, and patch queries (rpm, dnf, yum, zypper, dpkg, apt) ran under that user's account; they now always run as the SDK's own user, with no change to detection or patch results. On SUSE Linux Enterprise, GetMissingPatches now uses cached repository data, so it returns available updates even when a repository refresh fails; pass fetch_update_repository: true or call FetchRemoteData to refresh first.
- Fixed false positive vulnerability reports for Git on Linux by routing version detection through the distribution's package manager, ensuring backported security patches are correctly identified to provide accurate vulnerability status.
- Fixed the risk of partial system upgrades and database lock contention on Arch Linux by modifying the pacman signature to use read-only queries and a private sync database, ensuring reliable patch detection without interfering with user-initiated package management.
- Fixed the issue where Linux patch versions were reported without the package epoch by updating the Dandified Yum script to include the epoch in version strings, ensuring accurate version ordering and consistency for users.
- Fixed the failure of patch installations on RHEL systems using plugin-dependent repositories by implementing an adaptive fallback that attempts installations without the `--noplugins` flag, ensuring successful updates for AWS RHUI and similar environments.
- Fixed the issue where product detection would hang indefinitely on Linux when encountering unresponsive network mounts by skipping network drives during scans, ensuring the process returns results reliably even when remote servers are unavailable.

### [New Application Support](/docs/mdsdk/release-notes/november-23-2026#new-application-support)

#### [Linux](/docs/mdsdk/release-notes/november-23-2026#linux)

- N/A

### [New Application Version Support](/docs/mdsdk/release-notes/november-23-2026#new-application-version-support)

#### [Linux](/docs/mdsdk/release-notes/november-23-2026#linux)

- V4 | Linux | Add support for RealVNC Server version 7.19.1
- V4 | Linux | Add support for Signal version 8.36.0
- V4 | Linux | Add support for Visual Studio Code version 1.144.0
- V4 | Linux | Add support for Signal version 8.35.0
- V4 | Linux | Add support for GIMP version 3.2.8
- V4 | Linux | Add support for LibreOffice version 26.8.3
- V4 | Linux | Add support for FileZilla version 3.72.0
- V4 | Linux | Add support for Advanced Packaging Tool version 3.3.7
- V4 | Linux | Add support for Google Chrome version 157.0.8103.78
- V4 | Linux | Add support for Mozilla Firefox ESR version 153.7.0
- V4 | Linux | Add support for Mozilla Firefox version 160.0
- V4 | Linux | Add support for Thunderbird version 160.0
- V4 | Linux | Add support for RealVNC Server version 7.18.1
- V4 | Linux | Add support for Google Chrome version 157.0.8103.50

### [New Method Implementation](/docs/mdsdk/release-notes/november-23-2026#new-method-implementation)

#### [Linux](/docs/mdsdk/release-notes/november-23-2026#linux)

- [Free Pascal Compiler] Free Pascal Community - Update GetVersion implementation for Free Pascal Compiler
- [RPM Package Manager] GNU - Update GetVersion implementation for RPM Package Manager
- [Yum] GNU - Update GetMissingPatches implementation for Yum
- [Dandified Yum] Red Hat, Inc. - Update GetInstalledPatches implementation for Dandified Yum
- [Yum] GNU - Update GetInstalledPatches implementation for Yum
- [Zypper] SUSE LINUX GmbH - Update GetMissingPatches implementation for Zypper
- [Zypper] SUSE LINUX GmbH - Update GetInstalledPatches implementation for Zypper
- [Zypper] SUSE LINUX GmbH - Update FetchRemoteData implementation for Zypper
- [YaST] SUSE LINUX GmbH - Update GetVersion implementation for YaST
- [Sentinel Agent] SentinelOne - Update GetInstallationDirectories implementation for Sentinel Agent
- [PuTTY] PuTTY - Update GetVersion implementation for PuTTY
- [Kodi] XBMC-Foundation - Update GetVersion implementation for Kodi
- [pgAdmin] The pgAdmin Development Team - Update GetVersion implementation for pgAdmin 4
- [Gajim] Gajim Development Team - Update GetVersion implementation for Gajim
- [Trellix EDRF] Musarubra US LLC. - Update GetVersion implementation for Trellix EDRF
- [Dandified Yum] Red Hat, Inc. - Update GetVersion implementation for Dandified Yum
- [Mozilla Firefox] Mozilla Corporation - Update Run implementation for Mozilla Firefox
- [Mozilla Firefox] Mozilla Corporation - Update GetInstallationDirectories implementation for Mozilla Firefox
- [pacman] Pacman Development Team - Update GetMissingPatches implementation for pacman
- [pacman] Pacman Development Team - Update GetAgentState implementation for pacman
- [GIMP] Spencer Kimball, Peter Mattis and the GIMP Development Team - Implement GetComponents for GIMP
- [GIMP] Spencer Kimball, Peter Mattis and the GIMP Development Team - Update GetInstallationDirectories implementation for GIMP
- [Signal] Signal Messenger, LLC - Update Run implementation for Signal
- [Visual Studio Code] Microsoft Corporation - Update Run implementation for Visual Studio Code
- [Thunderbird] Mozilla Corporation - Update Run implementation for Thunderbird
- [Mozilla Firefox] Mozilla Corporation - Update TerminateProcesses implementation for Mozilla Firefox
- [Mozilla Firefox ESR] Mozilla Corporation - Implement GetPlugins for Mozilla Firefox ESR
- [Mozilla Firefox ESR] Mozilla Corporation - Implement GetInstallationDirectories for Mozilla Firefox ESR
- [Dandified Yum] Red Hat, Inc. - Update GetMissingPatches implementation for Dandified Yum
- [Yum] GNU - Update InstallMissingPatches implementation for Yum
- [Dandified Yum] Red Hat, Inc. - Update InstallMissingPatches implementation for Dandified Yum
