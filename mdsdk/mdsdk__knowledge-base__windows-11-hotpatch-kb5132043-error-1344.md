<!-- source: https://www.opswat.com/docs/mdsdk/knowledge-base/windows-11-hotpatch-kb5132043-error-1344 -->

# Windows 11 hotpatch KB5132043: SDK fails to load with error 1344 (ERROR_ALLOTTED_SPACE_EXCEEDED)

View as Markdown Ask ChatGPT about this page Ask Claude about this page Connect your AI tool Summary

On Windows 11 devices that installed the November 2026 hotpatch **KB5132043**, applications that load the Windows Installer library (`msi.dll`) can fail to install, launch or run. This is a known issue in Windows that Microsoft has confirmed and is working to fix. It is not a defect in the OESIS SDK, but because the SDK loads `msi.dll`, integrations that use the SDK on these devices can be affected. Microsoft provides a registry workaround, described below.

## [What is happening](/docs/mdsdk/knowledge-base/windows-11-hotpatch-kb5132043-error-1344#what-is-happening)

Microsoft released hotpatch KB5132043 on November 10, 2026 for Windows 11 versions 24H2, 25H2 and 26H2. Microsoft has confirmed that devices with this update can show an error similar to `ERROR_ALLOTTED_SPACE_EXCEEDED (0xC0000099)` when installing, launching or running some applications.

According to Microsoft, the issue occurs for applications that load the 32-bit Windows Installer library, `msi.dll`, and can also occur for 64-bit applications under certain conditions. Microsoft names Outlook, other Office products and some third-party applications as affected.

Microsoft states that devices that installed the standard November 2026 Windows monthly security update, instead of the hotpatch, are not expected to be affected.

## [How this affects the SDK](/docs/mdsdk/knowledge-base/windows-11-hotpatch-kb5132043-error-1344#how-this-affects-the-sdk)

The OESIS SDK core library, `libwaapi.dll`, depends on `msi.dll`, which the SDK uses for product detection and patching. On an affected device, if Windows cannot load `msi.dll`, it also cannot load the SDK.

You may see:

- your application failing to load `libwaapi.dll`, with Windows error `1344` (`ERROR_ALLOTTED_SPACE_EXCEEDED`), the Win32 form of `0xC0000099`,
- SDK initialization (`wa_api_setup`) not running, so no SDK method can be called on that device.

| Item | Detail |
| --- | --- |
| Cause | Windows known issue introduced by hotpatch KB5132043 |
| Affected devices | Windows 11 24H2, 25H2 and 26H2 devices that installed hotpatch KB5132043 |
| Not expected to be affected | Devices that installed the standard November 2026 monthly security update instead of the hotpatch |
| Error seen by SDK integrations | `libwaapi.dll` fails to load with error `1344` (`ERROR_ALLOTTED_SPACE_EXCEEDED`) |
| SDK fix required | No. The fix is expected from Microsoft in a future Windows update. |

## [Workaround from Microsoft](/docs/mdsdk/knowledge-base/windows-11-hotpatch-kb5132043-error-1344#workaround-from-microsoft)

Microsoft provides the following workaround in the KB5132043 article. Back up the registry before you change it.

1. Open **Registry Editor** (`regedit`) as an administrator.
2. Go to `HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\Session Manager\Memory Management`.
3. Open the **HotPatchTableSize** value, set **Value data** to `2000` (Hexadecimal, the Registry Editor default) and click **OK**.
4. Close Registry Editor and restart the device.

After the restart, applications, including integrations that use the SDK, should load and run normally.

Deploying at scale

If you manage many affected devices, apply the same registry change through your usual device management tooling, then restart the devices. Follow the KB5132043 article for any update to Microsoft's guidance.

## [Status](/docs/mdsdk/knowledge-base/windows-11-hotpatch-kb5132043-error-1344#status)

Microsoft has stated that it is working on a resolution, planned for a future Windows update. No date has been announced. No change to the SDK is needed for the workaround or the fix. We will update this article when Microsoft releases the fix.

## [References](/docs/mdsdk/knowledge-base/windows-11-hotpatch-kb5132043-error-1344#references)

- [Microsoft Support: November 10, 2026, Hotpatch KB5132043 (OS Builds 26300.9911, 26200.9911 and 26100.9911)](https://support.microsoft.com/help/5132043)

*Last updated: December 4, 2026*

Support

If **Further Assistance** is required, please proceed to log a [**support case or chatting with our support engineer**](https://my.opswat.com/support).
