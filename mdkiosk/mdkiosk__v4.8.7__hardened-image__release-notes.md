<!-- source: https://www.opswat.com/docs/mdkiosk/v4.8.7/hardened-image/release-notes -->

# Release Notes

View as Markdown Ask ChatGPT about this page Ask Claude about this page Connect your AI tool New Version of Deployment Tool is required

The new version of Deployment Tool is required to deploy Kiosk Hardened Image 25.06.0

| **Version** | Kiosk Hardened Image 26.11.0 |
| --- | --- |
| **Release Date** | Nov 25, 2026 |
| **Scope** | This release updates the hardened image's applications and system components to their latest versions for improved performance, security, and compatibility. It bundles MetaDefender Kiosk 4.8.7.1503 and MetaDefender Core 5.24.2 on Windows 10 IoT Enterprise LTSC (21H2, Build 19044.7846). Enhance and support Kiosk Hardened Image Upgrade from a USB |

| Kiosk Hardened Image 26.11.0 - Nov 25, 2026 | |
| --- | --- |
| **MD KIOSK version** | 4.8.7.1503 [Release Notes](https://www.opswat.com/docs/mdkiosk/v4.8.7/release-notes) |
| **MD Core version** | 5.24.2 [Release Notes](https://www.opswat.com/docs/mdcore/v5.24.2/release-notes/release-notes) |
| **Windows OS version** | Windows 10 IoT Enterprise LTSC (21H2, Build 19044.7846) |
| **BIOS version** | - Kiosk Tower (D19U): 1.20.0 - Kiosk Tower (D18S-XE5): 1.20.0 - Kiosk Tower (D17S-XE4): 1.43.0 - Kiosk Tower (D17S-7000): 1.43.0 - Kiosk Tower (D15S-7090): 1.44.0 - Kiosk Desktop (Dell Pro 24): 1.20.0 - Kiosk Desktop (Dell 7420): 1.29.0 - Kiosk Desktop (Dell 7410): 1.39.0 - Kiosk Desktop (Lenovo M70a): M2SKT2EA - Kiosk Mobile/Mini (Dell Pro Rugged 12): 1.14.0 - Kiosk Mobile/Mini (Dell 7230): 1.35.0 - Kiosk Mobile (Dell 7220): 1.48.0 |
| **What's new** |  |
| Application and system update | Updated applications and system components to the latest versions (Windows 10 IoT Enterprise LTSC (21H2, Build 19044.7846), MD Kiosk 4.8.7.1503, MD Core 5.24.2) to ensure optimal performance, security, and compatibility. |
| Kiosk UI stays on the loading screen after a hardened image upgrade | Fixed an issue where, after a hardened image upgrade over the Internet, restoring the Kiosk configuration could fail and leave the Kiosk UI on the loading screen at every startup, even though the upgrade reported the restore as successful. |
| Hardened image rollback from Central Management (CM10) does not reach the Kiosk | Fixed an issue where a hardened image rollback started from My OPSWAT Central Management (CM10) was not applied on the Kiosk if CM10 was briefly unreachable when the Kiosk first started after the upgrade. |
| Security Enhancements | Various security issues have been addressed to enhance the overall security of the system, including upgrading Amazon Corretto JDK to 17.0.21.1.2 to remediate critical vulnerability. |
