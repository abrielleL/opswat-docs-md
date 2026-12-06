<!-- source: https://www.opswat.com/docs/mddrive/release-notes/release-notes-toolkit -->

# MetaDefender Drive Toolkit v3.8.12

View as Markdown Ask ChatGPT about this page Ask Claude about this page Connect your AI tool

|  |  |
| --- | --- |
| **Released on** **Dec 04, 2026** | This release includes new features, improvements, bug fixes. |

**New Features**

- **Network settings after flashing:** Manually configured static IPv4 settings for wired connections survive drive re-flash operations, so administrators do not need to manually reconfigure network settings.

**Improvements**

- **Expiring license indicator:** When a drive's license is expiring soon, the MetaDefender Drive Toolkit Dashboard's headline count, sub-line, card border and navigation warning dot all flag it as a license issue.
- **Engine Status Display:** The Engines tab replaces the uniform 'Ready' label with statuses that say whether an engine is current, out of date, recently updated, or the catalog is unreachable.
- **Lock screen layout:** Bracket notation in enrolled drive section headers is replaced with parentheses, and the Approver column is wide enough that its header no longer wraps onto a second line.
- **Engine download progress:** Rather than waiting with no indication of how long remains, operators can see a progress bar and current speed while engine packages download in MetaDefender Drive Toolkit.
- **Server URL scheme:** **My OPSWAT Integration** shows each drive's Central Management server with its scheme (http:// or https://).

**Bug Fixes**

- **Multi-drive flash:** When two MetaDefender Drive units are flashed at the same time, one drive no longer goes offline mid-process and requires a replug to recover.
- **False "corrupted" message:** An enrolled drive whose enrollment records disagree no longer shows "MetaDefender Drive is corrupted".
- **Menu locked while flashing:** The menu bar is locked during a flash, so a Toolkit update cannot start mid-flash and delete the drive's reports.
- **Engine updates:** Opening the Engines tab on a Toolkit with no engines downloaded starts the update automatically, so engines arrive even when drives are connected and detected.
- **Image extraction:** MetaDefender Drive Toolkit checks free disk space before extracting a downloaded MetaDefender Drive image and reports any shortage instead of failing silently. Engine updates are also detected when the Engines tab opens, so plugged-in drives no longer sit unupdated.
