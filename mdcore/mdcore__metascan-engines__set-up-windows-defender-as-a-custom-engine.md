<!-- source: https://www.opswat.com/docs/mdcore/metascan-engines/set-up-windows-defender-as-a-custom-engine -->

# Set up Windows Defender as a custom engine

View as Markdown Ask ChatGPT about this page Ask Claude about this page Connect your AI tool

In order to set up and use Windows Defender as a custom engine in MetaDefender Core, the following conditions must be met:

1. Microsoft Defender must be the only installed local AV using the AMSI interface.
2. **Real-time protection** must be turned on.

In case of the **Real-time protection** feature is disabled, it can be enabled on the **Manage settings** screen.

3. The MetaDefender Core **Installation** folder must be **Allowlisted** (Excluded):

The **Add or remove exclusions** feature can add a folder as an exclusion.

4. Microsoft Defender Antivirus routine remediation needs to be disabled for Windows Defender:

   1. Open a text editor application, paste the following content, and save the file as `disable_windows_defender_routinely_taking_action.reg`:

      Windows Registry Editor Version 5.00
      [HKEY_LOCAL_MACHINE\SOFTWARE\Policies\Microsoft\Windows Advanced Threat Protection]
      "DisableRoutinelyTakingAction"=dword:00000001
   2. Run `disable_windows_defender_routinely_taking_action.reg` as an administrator to add the key to the registry.

If you want to turn Microsoft Defender Antivirus routine remediation back on, save the following content as `enable_windows_defender_routinely_taking_action.reg` and run it as an administrator, or manually set `DisableRoutinelyTakingAction` to `00000000` in the registry.

BashCopyWindows Registry Editor Version 5.00
[HKEY_LOCAL_MACHINE\SOFTWARE\Policies\Microsoft\Windows Advanced Threat Protection]
"DisableRoutinelyTakingAction"=dword:00000000Pro Tip:

Considering that this custom engine uses the native Windows Defender available on your system, the behavior of the engine relies on your Windows Defender local settings.

So, for example, if you do not want to submit files to Microsoft servers using the cloud feature, you should turn these settings off in the Windows Defender configuration.

## [Turning off Cloud protection](/docs/mdcore/metascan-engines/set-up-windows-defender-as-a-custom-engine#turning-off-cloud-protection)

In order to turn off cloud protection or automatic sample submission, turn each feature off in Windows Defender’s settings
