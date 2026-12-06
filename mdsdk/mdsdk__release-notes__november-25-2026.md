<!-- source: https://www.opswat.com/docs/mdsdk/release-notes/november-25-2026 -->

# November 25th, 2026

View as Markdown Ask ChatGPT about this page Ask Claude about this page Connect your AI tool
## Release Note

### Release Date

- 25/11/2026

### SDK Version

- **Windows**: 4.3.6960.0
- **Linux**: 4.3.5953.0
- **Mac**: 4.3.6348.0

### Enhancement

#### Windows

- Provide specific error codes and messages for third-party installer failures instead of generic -1034
- Remove OS architecture blocklist check and return native installer error codes
- Enhance InstallMissingPatches on Windows (WUA) to return patches.return_code and map common WUA HRESULT codes from patches.code to patches.return_code

#### Linux

- N/A

#### Mac

- macOS | Provide specific error codes and messages for third-party installer failures instead of generic -1034

### Bug Fix

#### Windows

- Fixed false positive vulnerability reports for Edge and Chrome by ensuring CVEs are associated only with their vendor-specified platforms, improving the accuracy of vulnerability scan results for desktop users.
- Fixed the issue where Google Chrome updates while running were incorrectly reported as successful without a restart by updating the install script to detect new relaunch signals, ensuring users are correctly prompted to restart their browser to complete the patch.
- Resolved a memory leak in debug-log setting checks by ensuring background threads no longer retain records of expected failed calls, improving long-term system stability and resource efficiency.
- Fixed the issue where Google Chrome updates while running were incorrectly reported as successful without a restart by updating the install script to detect new relaunch signals, ensuring users are correctly prompted to restart their browser to complete the patch.
- Fixed the issue where Google Chrome updates while running were incorrectly reported as successful without a restart by updating the install script to detect new relaunch signals, ensuring users are correctly prompted to restart their browser to complete the patch.
- Fixed intermittent firewall state detection failures by switching to a multi-threaded COM apartment mode that does not require hidden window resources, ensuring reliable compliance reporting even when system service session resources are exhausted.
- Fixed Cisco Webex falsely reporting as outdated when per-user and per-machine variants coexist by prioritizing the application's actual install path and DLL version over launcher stubs in the detection logic, ensuring accurate version reporting and preventing unnecessary update loops.
- Resolved incorrect version detection for GlobalProtect on Windows via an updated compliance script that prioritizes the full build version from the registry and application files, improving vulnerability assessment accuracy by preventing false positive CVE reports.

#### Linux

- N/A

#### Mac

- Fixed false positive vulnerability reports for Edge and Chrome by ensuring CVEs are associated only with their vendor-specified platforms, improving the accuracy of vulnerability scan results for desktop users.

### New Application Support

#### Windows

- Add detection support for Microsoft .NET - Windows Server Hosting 10.0 on Windows (x64/x86)
- Windows | Inkscape .msi installers are not detected properly
- V4| Add support for ESET Smart Security Premium 20.0.7.0
- Add Support for Trojan Killer | GridinSoft
- Add support method GetAgentState for Dell Command | Update (UWP)

#### Linux

- N/A

#### Mac

- N/A

### New Application Version Support

#### Windows

- V4 | Windows | Add support for Microsoft Visual Studio Code version 1.147.0
- Add detection support for Microsoft .NET - Windows Server Hosting 10.0 on Windows (x64/x86)
- V4 | Windows | Add support for Apex One Security Agent version 14.0.21067
- V4 | Windows | Add support for CrowdStrike Falcon version 8.11.21510.0
- V4 | Windows | Add support for Malwarebytes Anti-Malware version 5.8.x
- Windows | Inkscape .msi installers are not detected properly
- V4 | Windows | Add support for Brave version 1.99.56
- V4 | Windows | Add support for Opera version 140.0.6074.18
- V4| Add support for ESET Smart Security Premium 20.0.7.0
- V4 | Windows | Add support for Brave version 1.99.55
- V4 | Windows | Add support for Opera version 140.0.6074.17
- Add support method GetAgentState for Dell Command | Update (UWP)
- V4 | Windows | Add support for Opera version 139.0.6053.22

#### Linux

- V4 | Linux | Add support for Wireshark version 4.6.10

#### Mac

- V4 | Mac | Add support for Bitdefender Endpoint Security for Mac version 8.26.x
- V4 | Mac | Add support for macOS version 26.7.3
- V4 | Mac | Add support for macOS version 27.3 BETA 2 (preview)
- V4 | Mac | Add support for macOS version 15.8.3
- V4 | Mac | Add support for Webex version 46.11.0.36194
- V4 | Mac | Add support for macOS version 27.2.1
- V4 | Mac | Add support for FortiClient version 8.0.0

### New Method Implementation

#### Windows

- [7-Zip] Igor Pavlov - Update Run implementation for 7-Zip msi (x86)
- [7-Zip] Igor Pavlov - Update Run implementation for 7-Zip exe (x86)
- [OpenPencil] ZSeven-W - Implement GetRunningState for OpenPencil
- [OpenPencil] ZSeven-W - Implement Run for OpenPencil
- [OpenPencil] ZSeven-W - Implement TerminateProcesses for OpenPencil
- [Adobe Acrobat Reader DC Continuous] Adobe Systems Inc. - Update Run implementation for Adobe Acrobat Reader DC Continuous MUI
- [Nelson] Nelson numerical software (Allan CORNET) - Implement GetRunningState for Nelson
- [ark] KDE e.V. - Update GetUninstallString implementation for ark
- [ark] KDE e.V. - Implement GetVersion for ark
- [Microsoft .NET Desktop Runtime 9.0] Microsoft Corporation - Implement GetVersion for Microsoft .NET Desktop Runtime 9.0 (Arm64)
- [Microsoft .NET - Windows Server Hosting 10.0] Microsoft Corporation - Implement GetVersion for Microsoft .NET - Windows Server Hosting 10.0
- [Microsoft .NET - Windows Server Hosting 10.0] Microsoft Corporation - Implement GetVersion for Microsoft .NET - Windows Server Hosting 10.0
- [Kaspersky Endpoint Security] Kaspersky Lab - Update GetScanState implementation for Kaspersky Endpoint Security
- [Kaspersky Endpoint Security] Kaspersky Lab - Update GetDefinitionState implementation for Kaspersky Endpoint Security
- [Kaspersky Endpoint Security] Kaspersky Lab - Update GetLastScanTime implementation for Kaspersky Endpoint Security
- [Kaspersky Endpoint Security] Kaspersky Lab - Update GetAntiphishingState implementation for Kaspersky Endpoint Security
- [OpenKneeboard] Fred Emmott - Update GetVersion implementation for OpenKneeboard
- [octobuild] Artem V. Navrotskiy; Marat Radchenko - Implement GetRunningState for octobuild
- [PremiumAV Total Security] PremiumAV Private Limited - Implement GetVersion for PremiumAV Total Security
- [PremiumAV Total Security] PremiumAV Private Limited - Implement GetRunningState for PremiumAV Total Security
- [PremiumAV Total Security] PremiumAV Private Limited - Implement TerminateProcesses for PremiumAV Total Security
- [PremiumAV Total Security] PremiumAV Private Limited - Implement GetRealTimeProtectionState for PremiumAV Total Security
- [PremiumAV Total Security] PremiumAV Private Limited - Implement GetDefinitionState for PremiumAV Total Security
- [avast! Free Antivirus] AVAST Software a.s. - Update GetDefinitionState implementation for avast! Free Antivirus
- [Nagi] Anthonyy232 - Implement GetVersion for Nagi
- [WebSearchShortcut] Riri - Implement GetRunningState for WebSearchShortcut
- [WebSearchShortcut] Riri - Implement GetVersion for WebSearchShortcut
- [Microsoft .NET Runtime 10.0] Microsoft Corporation - Implement GetVersion for Microsoft .NET Runtime 10.0 (arm64)
- [Microsoft .NET Desktop Runtime 10.0] Microsoft Corporation - Implement GetVersion for Microsoft .NET Desktop Runtime 10.0 (arm64)
- [Microsoft .NET Desktop Runtime 10.0] Microsoft Corporation - Implement GetVersion for Microsoft .NET Desktop Runtime 10.0 (x64)
- [Microsoft .NET Desktop Runtime 10.0] Microsoft Corporation - Implement GetVersion for Microsoft .NET Desktop Runtime 10.0 (x86)
- [Microsoft ASP.NET Core Runtime 10.0] Microsoft Corporation - Implement GetVersion for Microsoft ASP.NET Core Runtime 10.0 (arm64)
- [Microsoft ASP.NET Core Runtime 10.0] Microsoft Corporation - Implement GetVersion for Microsoft ASP.NET Core Runtime 10.0 (x64)
- [Microsoft ASP.NET Core Runtime 10.0] Microsoft Corporation - Implement GetVersion for Microsoft ASP.NET Core Runtime 10.0 (x86)
- [AIUsage.NET] LuigiElleBalotta - Implement GetRunningState for AIUsage.NET
- [Dola] SPRING (SG) PTE. LTD. - Implement GetRunningState for Dola
- [Mozilla Firefox] Mozilla Corporation - Update SetAntiphishingState implementation for Mozilla Firefox (x86)
- [Brave] Brave Software Inc. - Update TerminateProcesses implementation for Brave
- [ESET Internet Security] ESET - Update GetAntiphishingState implementation for ESET Internet Security
- [Mozilla Firefox ESR] Mozilla Corporation - Update SetAntiphishingState implementation for Mozilla Firefox ESR (User) (x86)
- [Inkscape] inkscape.org - Implement Run for Inkscape (msi)
- [Inkscape] inkscape.org - Implement GetInstallationDirectories for Inkscape (msi)
- [Inkscape] inkscape.org - Update GetVersion implementation for Inkscape (msi)
- [Mozilla Firefox ESR] Mozilla Corporation - Update SetAntiphishingState implementation for Mozilla Firefox ESR (User) (x64)
- [Google Chrome] Google Inc. - Implement IsAuthentic for Google Chrome (User)
- [Google Chrome] Google Inc. - Implement GetAntiphishingState for Google Chrome (User)
- [Google Chrome] Google Inc. - Implement SetAntiphishingState for Google Chrome (User)
- [Google Chrome] Google Inc. - Implement IsDefaultBrowser for Google Chrome (User)
- [Google Chrome] Google Inc. - Implement GetPlugins for Google Chrome (User)
- [Google Chrome] Google Inc. - Implement GetUninstallString for Google Chrome (User)
- [Google Chrome] Google Inc. - Implement GetUninstallHive for Google Chrome (User)
- [Google Chrome] Google Inc. - Update GetAntiphishingState implementation for Google Chrome
- [Google Chrome] Google Inc. - Update GetInstallationDirectories implementation for Google Chrome
- [Google Chrome] Google Inc. - Implement GetUninstallHive for Google Chrome
- [Google Chrome] Google Inc. - Implement GetUninstallString for Google Chrome
- [Langflow] LangflowDesktop - Implement Run for Langflow
- [MiniMax Design] MiniMax - Implement GetRunningState for MiniMax Design
- [Mozilla Firefox] Mozilla Corporation - Update SetAntiphishingState implementation for Mozilla Firefox (User) (x86)
- [Mozilla Firefox] Mozilla Corporation - Update SetAntiphishingState implementation for Mozilla Firefox (User) (x64)
- [Mozilla Firefox] Mozilla Corporation - Update SetAntiphishingState implementation for Mozilla Firefox (User) (arm64)
- [ESET NOD32 Antivirus] ESET - Implement GetAntiphishingState for ESET NOD32 Antivirus
- [Trojan Killer] GridinSoft LLC. - Implement GetRunningState for Trojan Killer
- [Trojan Killer] GridinSoft LLC. - Implement Run for Trojan Killer
- [Trojan Killer] GridinSoft LLC. - Implement TerminateProcesses for Trojan Killer
- [GlobalProtect] Palo Alto Networks, Inc. - Update GetVersion implementation for GlobalProtect
- [Dell Command | Update] Dell Inc. - Implement GetAgentState for Dell Command | Update (UWP)

#### Linux

- [Wireshark] The Wireshark developer community - Update GetVersion implementation for Wireshark

#### Mac

- [Microsoft Defender ATP] Microsoft Corporation - Update GetRealTimeProtectionState implementation for Microsoft Defender ATP
- [FortiClient] Fortinet Inc. - Update GetDefinitionState implementation for FortiClient
- [FortiClient] Fortinet Inc. - Update GetRealTimeProtectionState implementation for FortiClient
