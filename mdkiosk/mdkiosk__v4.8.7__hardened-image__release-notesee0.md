<!-- source: https://www.opswat.com/docs/mdkiosk/v4.8.7/hardened-image/release-notesee0 -->

# Archived Release Notes

View as Markdown Ask ChatGPT about this page Ask Claude about this page Connect your AI tool

| Kiosk Hardened Image 26.10.2 - Nov 2, 2026 | |
| --- | --- |
| **MD KIOSK version** | 4.8.6.0912 [Release Notes](https://www.opswat.com/docs/mdkiosk/v4.8.6/release-notes) |
| **MD Core version** | 5.22.1 [Release Notes](https://www.opswat.com/docs/mdcore/v5.22.0/release-notes/release-notes) |
| **Windows OS version** | Windows 10 IoT Enterprise LTSC (21H2, Build 19044.7807) |
| **What's new** |  |
| Kiosk configuration fails to sync to Central Management (CM10) after a hardened image upgrade | Fixed an issue where, after a hardened image upgrade, Kiosk could fail to upload its configuration to Central Management (CM10), causing errors when viewing the Kiosk instance in the CM10 console. |
| Security Enhancements | Various security issues have been addressed to enhance the overall security of the system. |

| Kiosk Hardened Image 26.10.0 - Oct 21, 2026 | |
| --- | --- |
| **MD KIOSK version** | 4.8.6.0639 [Release Notes](https://www.opswat.com/docs/mdkiosk/v4.8.6/release-notes) |
| **MD Core version** | 5.22.1 [Release Notes](https://www.opswat.com/docs/mdcore/v5.22.0/release-notes/release-notes) |
| **Windows OS version** | Windows 10 IoT Enterprise LTSC (21H2, Build 19044.7807) |
| **BIOS version** | - Kiosk Tower (D19U): 1.19.3 - Kiosk Tower (D18S-XE5): 1.19.3 - Kiosk Tower (D17S-XE4): 1.42.0 - Kiosk Tower (D17S-7000): 1.42.0 - Kiosk Tower (D15S-7090): 1.44.0 - Kiosk Desktop (Dell Pro 24): 1.19.1 - Kiosk Desktop (Dell 7420): 1.38.0 - Kiosk Desktop (Dell 7410): 128.0 - Kiosk Desktop (Lenovo M70a): M2SKT2EA - Kiosk Mobile/Mini (Dell Pro Rugged 12): 1.14.0 - Kiosk Mobile/Mini (Dell 7230): 1.34.0 - Kiosk Mobile (Dell 7220): 1.48.0 |
| **What's new** |  |
| Application and system update | Updated applications and system components to the latest versions (Windows 10 IoT Enterprise LTSC (21H2, Build 19044.7807), MD Kiosk 4.8.6.0639, MD Core 5.22.1) to ensure optimal performance, security, and compatibility. |
| Kiosk Hardened Image Upgrade from a USB Drive | Administrators can now select a USB drive as a hardened image upgrade source in the Kiosk Console, alongside the existing My OPSWAT (Internet) and Folder sources, so offline deployments can apply a new hardened image directly at the Kiosk. When a USB drive containing a valid image package is inserted, the Kiosk UI detects the package, runs validation checks, and prompts for the Exit Password if one is configured before copying the package locally and starting the upgrade. |

| **KIOSK Hardened Image 26.08.0** |  |
| --- | --- |
| **Aug 18, 2026** |  |
| **MD KIOSK version** | 4.8.4.8500 [Release Notes](https://www.opswat.com/docs/mdkiosk/v4.8.4/release-notes) |
| **MD Core version** | 5.20.0 [Release Notes](https://www.opswat.com/docs/mdcore/v5.20.0/release-notes/release-notes) |
| **Windows OS version** | Windows 10 IoT Enterprise LTSC (21H2, Build 19044.7663) |
| **BIOS version** | - Kiosk Tower (D19U): 1.16.0 - Kiosk Tower (D18S-XE5): 1.16.0 - Kiosk Tower (D17S-XE4): 1.40.0 - Kiosk Tower (D17S-7000): 1.40.0 - Kiosk Tower (D15S-7090): 1.42.0 - Kiosk Desktop (Dell Pro 24): 1.15.1 - Kiosk Desktop (Dell 7420): 1.27.0 - Kiosk Desktop (Dell 7410): 1.37.0 - Kiosk Desktop (Lenovo M70a): M2SKT2EA - Kiosk Mobile/Mini (Dell Pro Rugged 12): 1.9.0 - Kiosk Mobile/Mini (Dell 7230): 1.32.0 - Kiosk Mobile (Dell 7220): 1.52.0 |
| **What's new** |  |
| Application and system update | Updated applications and system components to the latest versions (Windows 10 IoT Enterprise LTSC (21H2, Build 19044.7548), MD Kiosk 4.8.3.7906, MD Core 5.20.0) to ensure optimal performance, security, and compatibility. |

| **KIOSK Hardened Image 26.06.0** |  |
| --- | --- |
| **30 Jun 2026** |  |
| **MD KIOSK version** | 4.8.3.7906 [Release Notes](https://www.opswat.com/docs/mdkiosk/v4.8.3/release-notes) |
| **MD Core version** | 5.19.0 [Release Notes](https://www.opswat.com/docs/mdcore/v5.18.1/release-notes/release-notes) |
| **Windows OS version** | Windows 10 IoT Enterprise LTSC (21H2, Build 19044.7291) |
| **BIOS version** | - Kiosk Tower (D19U): 1.15.1 - Kiosk Tower (D18S-XE5): 1.15.1 - Kiosk Tower (D17S-XE4): 1.40.0 - Kiosk Tower (D17S-7000): 1.40.0 - Kiosk Tower (D15S-7090): 1.42.0 - Kiosk Desktop (Dell Pro 24): 1.15.1 - Kiosk Desktop (Dell 7420): 1.26.1 - Kiosk Desktop (Dell 7410): 1.36.0 - Kiosk Desktop (Lenovo M70a): M2SKT2EA - Kiosk Mobile/Mini (Dell Pro Rugged 12): 1.9.0 - Kiosk Mobile/Mini (Dell 7230): 1.32.0 - Kiosk Mobile (Dell 7220): 1.51.0 |
| **What's new** |  |
| Application and system update | Updated applications and system components to the latest versions (Windows 10 IoT Enterprise LTSC (21H2, Build 19044.7417), MD Kiosk 4.8.3.7906, MD Core 5.19.0) to ensure optimal performance, security, and compatibility. |
| Deprecated Visual C++ Versions Removed | Removed deprecated Microsoft Visual C++ Redistributables. The Kiosk Hardened Image now retains only Microsoft Visual C++ 2015–2022 Redistributable (x64 and x86). |

| **KIOSK Hardened Image 26.05.0** |  |
| --- | --- |
| **20 May2026** |  |
| **MD KIOSK version** | 4.8.2.6758 [Release Notes](https://www.opswat.com/docs/mdkiosk/v4.8.2/release-notes) |
| **MD Core version** | 5.18.1 [Release Notes](https://www.opswat.com/docs/mdcore/v5.18.1/release-notes/release-notes) |
| **Windows OS version** | Windows 10 IoT Enterprise LTSC (21H2, Build 19044.7291) |
| **BIOS version** | - Kiosk Tower (D19U): 1.13.2 - Kiosk Tower (D18S-XE5): 1.13.2 - Kiosk Tower (D17S-XE4): 1.38.0 - Kiosk Tower (D17S-7000): 1.38.0 - Kiosk Tower (D15S-7090): 1.40.0 - Kiosk Desktop (Dell Pro 24): 1.12.2 - Kiosk Desktop (Dell 7420): 1.23.0 - Kiosk Desktop (Dell 7410): 1.33.0 - Kiosk Desktop (Lenovo M70a): M2SKT2EA - Kiosk Mobile/Mini (Dell Pro Rugged 12): 1.6.0 - Kiosk Mobile/Mini (Dell 7230): 1.30.1 - Kiosk Mobile (Dell 7220): 1.48.0 |
| **What's new** | Updated applications and system components to the latest versions (Windows 10 IoT Enterprise LTSC (21H2, Build 19044.7291), MD Kiosk 4.8.2.6758, MD Core 5.18.1) to ensure optimal performance, security, and compatibility. |

| **KIOSK Hardened Image 26.04.0** |  |
| --- | --- |
| **23 April 2026** |  |
| **MD KIOSK version** | 4.8.1.6440 [Release Notes](https://www.opswat.com/docs/mdkiosk/v4.8.1/release-notes) |
| **MD Core version** | 5.18.1 [Release Notes](https://www.opswat.com/docs/mdcore/v5.18.1/release-notes/release-notes) |
| **Windows OS version** | Windows 10 IoT Enterprise LTSC (21H2, Build 19044.7184) |
| **BIOS version** | - Kiosk Tower (D19U): 1.13.2 - Kiosk Tower (D18S-XE5): 1.13.2 - Kiosk Tower (D17S-XE4): 1.38.0 - Kiosk Tower (D17S-7000): 1.38.0 - Kiosk Tower (D15S-7090): 1.40.0 - Kiosk Desktop (Dell Pro 24): 1.12.2 - Kiosk Desktop (Dell 7420): 1.23.0 - Kiosk Desktop (Dell 7410): 1.33.0 - Kiosk Desktop (Lenovo M70a): M2SKT2EA - Kiosk Mobile/Mini (Dell Pro Rugged 12): 1.6.0 - Kiosk Mobile/Mini (Dell 7230): 1.30.1 - Kiosk Mobile (Dell 7220): 1.50.0 |
| **What's new** |  |
| Application and system update | Updated applications and system components to the latest versions (Windows 10 IoT Enterprise LTSC (21H2, Build 19044.7184), MD Kiosk 4.8.1.6216, MD Core 5.18.1) to ensure optimal performance, security, and compatibility. |
| Kiosk Desktop supports Oxhoo label printer | Added driver support for the Oxhoo label printer in Kiosk Desktop |

| **KIOSK Hardened Image 26.03.0** |  |
| --- | --- |
| 31 March 2026 |  |
| **MD KIOSK version** | 4.8.1.6216 [Release Notes](https://www.opswat.com/docs/mdkiosk/v4.8.1/release-notes) |
| **MD Core version** | 5.16.1 [Release Notes](https://www.opswat.com/docs/mdcore/v5.161/release-notes) |
| **Windows OS version** | Windows 10 IoT Enterprise LTSC (21H2, Build 19044.7058) |
| **BIOS version** | - Kiosk Tower (D19U): 1.12.2 - Kiosk Tower (D18S-XE5): 1.12.1 - Kiosk Tower (D17S-XE4): 1.36.0 - Kiosk Tower (D17S-7000): 1.33.2 - Kiosk Tower (D15S-7090): 1.40.0 - Kiosk Desktop (Dell Pro 24): 1.12.2 - Kiosk Desktop (Dell 7420): 1.21.0 - Kiosk Desktop (Dell 7410): 1.31.0 - Kiosk Desktop (Lenovo M70a): M2SKT2EA - Kiosk Mobile/Mini (Dell Pro Rugged 12): 1.5.2 - Kiosk Mobile/Mini (Dell 7230): 1.29.1 - Kiosk Mobile (Dell 7220): 1.50.0 |
| **What's new** |  |
| Application and system update | Updated applications and system components to the latest versions (Windows 10 IoT Enterprise LTSC (21H2, Build 19044.6937), MD Kiosk 4.8.1.6216, MD Core 5.16.1) to ensure optimal performance, security, and compatibility. |
| Support new model name - Dell D19U for Kiosk Tower | Ensure image and upgrade package are updated to correctly apply images for devices using this model name - Dell D19U for Kiosk Tower |
| Update the built‑in USB Hub firmware on the Kiosk Desktop (Dell Pro 24) | Update the firmware configuration of the built‑in USB hub on the Kiosk Desktop (Dell Pro 24) to improve the stability and reliability of USB device detection. |

| **KIOSK Hardened Image 26.02.0** |  |
| --- | --- |
| 27 February 2026 |  |
| **MD KIOSK version** | 4.8.0.5836 [Release Notes](https://www.opswat.com/docs/mdkiosk/v4.8.0/release-notes) |
| **MD Core version** | 5.16.1 [Release Notes](Release Notes) |
| **Windows OS version** | Windows 10 IoT Enterprise LTSC (21H2, Build 19044.6937) |
| **BIOS version** | - Kiosk tower (D18S-XE5): 1.12.1 - Kiosk Tower (D17S-XE4): 1.36.0 - Kiosk Tower (D17S-7000): 1.33.2 - Kiosk Tower (D15S-7090): 1.40.0 - Kiosk Desktop (Dell Pro 24): 1.11.2 - Kiosk Desktop (Dell 7420): 1.21.0 - Kiosk Desktop (Dell 7410): 1.31.0 - Kiosk Desktop (Lenovo M70a): M2SKT2EA - Kiosk Mobile/Mini (Dell Pro Rugged 12): 1.5.2 - Kiosk Mobile/Mini (Dell 7230): 1.29.1 - Kiosk Mobile (Dell 7220): 1.50.0 |
| **What's new** |  |
| Application and system update | Updated applications and system components to the latest versions (Windows 10 IoT Enterprise LTSC (21H2, Build 19044.6937), MD Kiosk 4.8.0.5836, MD Core 5.16.1) to ensure optimal performance, security, and compatibility. |

| KIOSK Hardened Image 26.01.0 |  |
| --- | --- |
| 4 February 2026 |  |
| **MD KIOSK version** | 4.8.0.5836 [Release Notes](https://www.opswat.com/docs/mdkiosk/v4.8.0/release-notes) |
| **MD Core version** | 5.16.1 [Release Notes](https://www.opswat.com/docs/mdcore/v5.161/release-notes) |
| **Windows OS version** | Windows 10 IoT Enterprise LTSC (21H2, Build 19044.6809) |
| **BIOS version** | - Kiosk tower (D18S-XE5): 1.10.1 - Kiosk Tower (D17S-XE4): 1.36.0 - Kiosk Tower (D17S-7000): 1.33.2 - Kiosk Tower (D15S-7090): 1.39.0 - Kiosk Desktop (Dell Pro 24): 1.10.1 - Kiosk Desktop (Dell 7420): 1.21.0 - Kiosk Desktop (Dell 7410): 1.31.0 - Kiosk Desktop (Lenovo M70a): M2SKT2EA - Kiosk Mobile/Mini (Dell Pro Rugged 12): 1.3.1 - Kiosk Mobile/Mini (Dell 7230): 1.29.1 - Kiosk Mobile (Dell 7220): 1.48.0 |
| **What's new** |  |
| Application and system update | Updated applications and system components to the latest versions (Windows 10 IoT Enterprise LTSC (21H2, Build 19044.6809), MD Kiosk 4.8.0.5836, MD Core 5.16.1) to ensure optimal performance, security, and compatibility |
| Support new model name - Dell Pro Rugged 12 for Kiosk Mobile/Mini | Ensure image and upgrade package scripts are updated to correctly apply images for devices using this model name - Dell Pro Rugged 12 for Kiosk Mobile/Mini. |
| Kiosk OOBE supports activation and deployment engine offline | Kiosk OOBE now supports offline activation for both Kiosk and Core licenses, enabling administrators to complete the full setup in air‑gapped environments. This enhancement ensures smoother deployment in highly restricted or isolated networks, and administrators can also update engines offline as part of the setup process. |
| Device information export in Kiosk OOBE | Kiosk OOBE now supports exporting Kiosk system information to a USB, enabling quick access to key device details during initial setup, streamlining troubleshooting, and reducing the time required to collect diagnostic data. |

| KIOSK Hardened Image 25.12.0 |  |
| --- | --- |
| **MD KIOSK version** | 4.7.11.5065 [Release Notes](https://www.opswat.com/docs/mdkiosk/v4.7.11/release-notes) |
| **MD Core version** | 5.16.1 [Release Notes](https://www.opswat.com/docs/mdcore/v5.161/release-notes) |
| **Windows OS version** | Windows 10 IoT Enterprise LTSC (21H2, Build 19044.6691) |
| **BIOS version** | - Kiosk tower (D19U-XE5): 1.9.2 - Kiosk tower (D18S-XE5): 1.8.2 - Kiosk Tower (D17S-XE4): 1.34.1 - Kiosk Tower (D17S-7000): 1.33.2 - Kiosk Tower (D15S-7090): 1.37.0 - Kiosk Desktop (Dell Pro 24): 1.8.1 - Kiosk Desktop (Dell 7420): 1.15.0 - Kiosk Desktop (Dell 7410): 1.30.0 - Kiosk Desktop (Lenovo M70a): M2SKT2FA - Kiosk Mobile/Mini (Dell 7230): 1.27.0 - Kiosk Mobile (Dell 7220): 1.48.0 |
| **What's new** |  |
| Application and system update | Updated applications and system components to the latest versions (Windows 10 IoT Enterprise LTSC (21H2, Build 19044.6691), MD Kiosk 4.7.11, MD Core 5.16.1) to ensure optimal performance, security, and compatibility. |
| Support new model name - Dell XE5 Micro (D19U) for Kiosk Tower | Ensure image and upgrade package scripts are updated to correctly apply images for devices using this model name - Dell XE5 Micro (D19U) for Kiosk Tower |
| Added support for English (UK) language in Windows | Users can now select English (UK) as their display and input language, ensuring region-specific spelling and formatting. |

| KIOSK Hardened Image 25.11.0 |  |
| --- | --- |
| 19 November 2025 |  |
| **MD KIOSK version** | 4.7.10.4551 [Release Notes](https://www.opswat.com/docs/mdkiosk/v4.7.10/release-notes) |
| **MD Core version** | 5.16.0 [Release Notes](https://www.opswat.com/docs/mdcore/v5.16.0/release-notes) |
| **Windows OS version** | Windows 10 IoT Enterprise LTSC (21H2, Build 19044.6575) |
| **BIOS version** | - Kiosk tower (D18S-XE5): 1.8.2 - Kiosk Tower (D17S-XE4): 1.34.1 - Kiosk Tower (D17S-7000): 1.33.2 - Kiosk Tower (D15S): 1.37.0 - Kiosk Desktop (Dell Pro 24): 1.8.1 - Kiosk Desktop (Dell 7420): 1.15.0 - Kiosk Desktop (Dell 7410): 1.30.0 - Kiosk Desktop (Lenovo M70a): M2SKT2EA - Kiosk Mobile/Mini (Dell 7230): 1.27.0 - Kiosk Mobile (Dell 7220): 1.48.0 |
| **What's new** |  |
| Application and system update | Updated applications and system components to the latest versions (Windows 10 IoT Enterprise LTSC (21H2, Build 19044.6456), MD Kiosk 4.7.10, MD Core 5.16.0) to ensure optimal performance, security, and compatibility. |

| KIOSK Hardened Image 25.10.0 |  |
| --- | --- |
| 21 October 2025 |  |
| **MD KIOSK version** | 4.7.10.4551 [Release Notes](https://www.opswat.com/docs/mdkiosk/v4.7.10/release-notes) |
| **MD Core version** | 5.16.0 [Release Notes](https://www.opswat.com/docs/mdcore/v5.16.0/release-notes) |
| **Windows OS version** | Windows 10 IoT Enterprise LTSC (21H2, Build 19044.6456) |
| **BIOS version** | - Kiosk tower (D18S-XE5): 1.8.2 - Kiosk Tower (D17S-XE4): 1.34.1 - Kiosk Tower (D17S-7000): 1.33.2 - Kiosk Tower (D15S): 13.37.1 - Kiosk Desktop (Dell Pro 24): 1.8.1 - Kiosk Desktop (Dell 7420): 1.15.0 - Kiosk Desktop (Dell 7410): 1.30.0 - Kiosk Desktop (Lenovo M70a): M2SKT2EA - Kiosk Mobile/Mini (Dell 7230): 1.27.0 - Kiosk Mobile (Dell 7220): 1.48.1 |
| **What's new** |  |
| Application and system update | Updated applications and system components to the latest versions (Windows 10 IoT Enterprise LTSC (21H2, Build 19044.6456), MD Kiosk 4.7.10, MD Core 5.16.0) to ensure optimal performance, security, and compatibility. |
| Auto-deploy Kiosk with shared Core via .INI in Out-of-Box Experience | Kiosk now supports shared Core configuration through the .INI file during OOBE auto-deployment, allowing administrators to deploy a single Core instance shared across multiple Kiosks. |
| Removed Realtek driver on Kiosk Tower (D17S-7000) for media detection consistency | Realtek driver was removed on Kiosk Tower (D17S-7000) to improve the stability of the media detection |
| Improve stability of Kiosk Hardened Image upgrade | Improved the stability of the Kiosk Hardened Image upgrade process.  Fix for disclaimer language display issue after the Kiosk Hardened Image upgrade. Kiosk now correctly displays disclaimers in the selected language after upgrades, resolving a bug where only the default language appeared despite valid language files.  Enhanced disk space validation for Kiosk Hardened Image Upgrades. Kiosk Hardened Image now includes improved disk space validation to prevent upgrade failures caused by insufficient space in the Recovery (RE) partition. This ensures reliable snapshot creation and avoids rollback issues during auto-upgrade |

| **KIOSK Hardened Image 25.09.0** |  |
| --- | --- |
| **25 September 2025** |  |
| **MD KIOSK version** | 4.7.9.4298 [Release Notes](https://www.opswat.com/docs/mdkiosk/v4.7.9/release-notes) |
| **MD Core version** | 5.15.2 [Release Notes](https://www.opswat.com/docs/mdcore/v5.15.2/release-notes) |
| **Windows OS version** | Windows 10 IoT Enterprise LTSC (21H2, Build 19044.6332) |
| **BIOS version** | - Kiosk tower (D18S-XE5): 1.6.2 - Kiosk Tower (D17S-XE4): 1.32.1 - Kiosk Tower (D17S-7000): 1.32.1 - Kiosk Tower (D15S): 13.34.1 - Kiosk Desktop (Dell Pro 24): 1.6.3 - Kiosk Desktop (Dell 7420): 1.26.1 - Kiosk Desktop (Dell 7410): 1.15.0 - Kiosk Desktop (Lenovo M70a): M2SKT2EA - Kiosk Mobile/Mini (Dell 7230): 1.25.2 - Kiosk Mobile (Dell 7220): 1.46.1 |
| **What's new** |  |
| Application and system update | Updated applications and system components to the latest versions (Windows 10 IoT Enterprise LTSC (21H2, Build 19044.6332), MD Kiosk 4.7.9, MD Core 5.15.2) to ensure optimal performance, security, and compatibility. |
| Updated Core enrollment URL with My OPSWAT | Updated the URL that Out-of-Box Experience uses to enroll Core with MyOPSWAT, ensuring compatibility and preventing integration issues |

| **KIOSK Hardened Image 25.08.0** |  |
| --- | --- |
| 29 August 2025 |  |
| **MD KIOSK version** | 4.7.9.4298 [Release Notes](https://www.opswat.com/docs/mdkiosk/v4.7.9/release-notes) |
| **MD Core version** | 5.15.0 [Release Notes](https://www.opswat.com/docs/mdcore/v5.15.0/release-notes) |
| **Windows OS version** | Windows 10 IoT Enterprise LTSC (21H2, Build 19044.6216) |
| **BIOS version** | - Kiosk tower (D18S-XE5): 1.6.2 - Kiosk Tower (D17S-XE4): 1.32.1 - Kiosk Tower (D17S-7000): 1.32.1 - Kiosk Tower (D15S): 13.34.1 - Kiosk Desktop (Dell Pro 24): 1.6.3 - Kiosk Desktop (Dell 7420): 1.26.1 - Kiosk Desktop (Dell 7410): 1.15.0 - Kiosk Desktop (Lenovo M70a): M2SKT2EA - Kiosk Mobile/Mini (Dell 7230): 1.25.2 - Kiosk Mobile (Dell 7220): 1.46.1 |
| **What's new** |  |
| Application and system update | Updated applications and system components to the latest versions (Windows 10 IoT Enterprise LTSC (21H2, Build 19044.6216), MD Kiosk 4.7.9, MD Core 5.15.0) to ensure optimal performance, security, and compatibility. |
| Support new model - Kiosk Tower (D18S-XE5) | Kiosk Hardened Image now supports a new model Kiosk Tower (XE5) |
| Refined Kiosk Hardened Image upgrade settings layout | In Kiosk Hardened Image upgrade settings, separated upgrade source and upgrade schedule settings to improve clarity and make configuration more intuitive. |
| Pop up warning for upgrade restrictions | A popup message has been added to inform users of upgrade limitations before starting the upgrade, ensuring they are aware of restrictions in advance |
| Label printer driver updated on Kiosk Tower | Updated driver for label printer BTP-S80 on Kiosk Tower |
| Added driver for NFC on Kiosk Mobile/Mini | Added driver for the build-in Broadcom contactless smart card reader on Kiosk Mobile/Mini. This allows users use NFC card for authentication with Kiosk |
| Resolved model detection issue for Kiosk Desktop 7420 | Resolved an issue where the Kiosk Desktop with 7420 model may be incorrectly detected as a 7410 model, which could cause drivers and BIOS updates to be applied improperly during fresh deployment or hardened image upgrades. |
| Included fix for Eclypt drive detection | Resolve an issue where the EMA software failed to launch, which caused Eclypt drives to not be detected in Kiosk |
| **Known issues** |  |
| BIOS version remains the same after the Kiosk Hardened Image version rollback | When rolling back from Kiosk Hardened Image 25.08.0 to 25.07.1 (or older versions), the BIOS version will not be downgraded, as Dell no longer supports downgrading the BIOS |

| **KIOSK Hardened Image 25.07.1** |  |
| --- | --- |
| **25 July 2025** |  |
| **MD KIOSK version** | **4.7.8.4064** [Release Notes](https://www.opswat.com/docs/mdkiosk/v4.7.8/release-notes) |
| **MD Core version** | **5.15.0** [Release Notes](https://www.opswat.com/docs/mdcore/v5.15.0/release-notes) |
| **Windows OS version** | Windows 10 IoT Enterprise LTSC (21H2, Build 19044.6093) |
| **BIOS version** | - Kiosk Tower (D17S-7000): 1.32.1 - Kiosk Tower (D17S-XE4): 1.32.1 - Kiosk Tower (D15S): 13.34.1 - Kiosk Desktop (Dell Pro 24): 1.6.3 - Kiosk Desktop (Dell 7420): 1.26.1 - Kiosk Desktop (Dell 7410): 1.15.0 - Kiosk Desktop (Lenovo M70a): M2SKT2EA - Kiosk Mobile/Mini (Dell 7230): 1.25.2 - Kiosk Mobile (Dell 7220): 1.46.1 |
| **What's new** |  |
| Application and system updates | Updated applications and system components to the latest versions (Windows 10 IoT Enterprise LTSC (21H2, Build 19044.6093), MD Kiosk 4.7.8, MD Core 5.15.0) to ensure optimal performance, security, and compatibility. Include Critical BIOS updates that address stability of 13th and 14th generation Intel processors in some models. |
| New features supported for Kiosk Hardened Image Upgrade | - **Preserve folders** after the Kiosk Hardened Image upgrade - Kiosk now allows administrators to configure specific folders to be preserved during a Hardened Image upgrade, increasing deployment and configuration flexibility. - The **upgrade page** of the Kiosk Hardened Image has been improved to display clearer information about the current device. This enhancement helps avoid confusion when configuring the upgrade |
| Enhanced Out-of-Box Experience (OOBE) process | **Support OOBE initial configuration files**  Kiosk now support initial configuration files to automate the Out-of-Box Experience (OOBE) enable faster deployment at large scale. When the OOBE initial file exists, Kiosk will automatically proceed with the defined settings. It enables faster deployment at large scale  **Display key device information**  Key device information (including Serial Number, Kiosk Model, Image Version, Core Version, Kiosk Version, and OS Build) are displayed during the OOBE process to provide better visibility during setup.  **Popup prompting when exiting Kiosk OOBE**  Kiosk Hardened Image now displays a popup message when the user exits the Out-of-Box Experience (OOBE), informing them of the consequences:   - If OOBE is exited before the Admin account is created, it will reappear on the next system boot. - If OOBE is exited after the Admin account is created, it will not appear again   **Support custom script during OOBE process**  Supports running a custom script during the auto setup process. If a script is defined in the OOBE initialization file, the Kiosk will automatically trigger and execute the script during the deployment process. This allows additional customization and automation as part of the Out-of-Box Experience |
| Improve stability of Kiosk Hardened Image upgrade | **Immediately stop the upgrade process when unable to complete the process**  Kiosk Hardened Image now halts the upgrade process immediately when critical conditions are detected, such as BitLocker being enabled or Core using HTTPS with a password-protected certificate. In such cases, clearer and more informative messages are displayed to assist with troubleshooting and resolution.  **Support Core configurations with excluded engines enabled**  Backup and upgrade now support MetaDefender Core configurations with excluded engines. Previously, such configurations could cause the upgrade to roll back.  **Fixed Hostname backup and restore**  Resolved an issue where the hostname was not properly restored, which caused the Core deployment ID to change unexpectedly. |
| **Known issues** |  |
| Engine Status shows Invalid after OOBE Completion | After completing Out-of-Box Experience, the engine status may show as invalid even if all engines were downloaded and deployed successfully. This is a display issue. Reboot the system to refresh the engine status. |

| KIOSK Hardened Image 25.06.0 |  |
| --- | --- |
| 21 Jun 2025 |  |
| MD KIOSK version | **4.7.6. 3642** [Release Notes](https://www.opswat.com/docs/mdkiosk/v4.7.6/release-notes) |
| MD Core version | **5.14.1** [Release Notes](https://www.opswat.com/docs/mdcore/v5.14.1/release-notes) |
| Windows OS version | Windows 10 IoT Enterprise LTSC (21H2, Build 19044.5965) |
| BIOS version | - Kiosk Tower (D17S-7000): 13.31.1 - Kiosk Tower (D17S-XE4): 13.31.1 - Kiosk Tower (D15S): 13.34.1 - Kiosk Desktop (Dell Pro 24): 1.5.0 - Kiosk Desktop (Dell 7420): 1.16.1 - Kiosk Desktop (Dell 7410): 1.26.1 - Kiosk Desktop (Lenovo M70a): M2SKT2EA - Kiosk Mobile/Mini (Dell 7230): 1.25.2 - Kiosk Mobile (Dell 7220): 1.44.0 |
| What's new |  |
| Application and system updates | Updated applications and system components to the latest versions (Windows 10 IoT Enterprise LTSC (21H2, Build 19044.5965), MD Kiosk 4.7.6.3642, MD Core 5.14.1) to ensure optimal performance, security, and compatibility. Include Critical BIOS updates that address stability of 13th and 14th generation Intel processors in some models. |
| New version of Deployment Tool | New version of [Deployment Tool](https://kiosk-hardened-image.s3.dualstack.us-west-1.amazonaws.com/kiosk-hardened-image/official-releases/deployment-tool/2506/WINPEBootable.vhd) is required to deploy Kiosk Hardened Image 25.06.0. Refer to the full document for deployment instruction [here](https://www.opswat.com/docs/mdkiosk/hardened-image/guideline---deploying-kiosk-hardened-image) |
| Fixed issue with graphic driver | Fixed an issue where incorrect drivers caused graphic display problems on some devices. All required drivers are now properly installed. |
| Fixed issue with outdated BIOS | Fixed an issue where the device BIOS was not automatically checked or triggered for update when outdated. |
| Fixed OOBE reappearing after the setup was completed | Fixed an issue where Out-of-Box Experience (OOBE) screen reappeared after rebooting the device, even after the setup was completed. |

| **KIOSK Hardened Image 25.05.0** |  |
| --- | --- |
| **30 May 2025** |  |
| **MD KIOSK version** | **4.7.6** [Release Notes](https://www.opswat.com/docs/mdkiosk/v4.7.5/release-notes) |
| **MD Core version** | **5.14.1** [Release Notes](https://www.opswat.com/docs/mdcore/v5.14.1/release-notes) |
| **Windows OS version** | Windows 10 IoT Enterprise LTSC (21H2, Build 19044.5854) |
| **What's new** |  |
| Application and system updates | Updated applications and system components to the latest versions (Windows 10 IoT Enterprise LTSC (21H2, Build 19044.5854), MD Kiosk 4.7.6, MD Core 5.14.1) to ensure optimal performance, security, and compatibility. |
| Support model Dell Pro 24 All-in-One Plus Desktop | Kiosk Hardened Image now supports a new model - Dell Pro 24 All-in-One Plus Desktop |
| Enabling App & Browser Control to for security enhancement | App & Browser Control is now enabled by default in the Kiosk Hardened Image, enhancing protection against untrusted apps, files, and websites. |
| Disabling handwriting feature | Handwriting feature is disabled to simplifies the user interface and removes unnecessary input options. |
| Disabling WSearch | WSearch and its associated DCOM services are disabled to improve system stability |

| **KIOSK Hardened Image 25.04.0** |  |
| --- | --- |
| **19 April 2025** |  |
| **MD KIOSK version** | **4.7.5** [Release Notes](https://www.opswat.com/docs/mdkiosk/v4.7.5/release-notes) |
| **MD Core version** | **5.13.3** [Release Notes](https://www.opswat.com/docs/mdcore/v5.13.3/release-notes) |
| **Windows OS version** | Windows 10 IoT Enterprise LTSC (21H2, Build 19044.5737) |
| **What's new** |  |
| Application and system updates | Updated applications and system components to the latest versions (Windows 10 IoT Enterprise LTSC (21H2, Build 19044.5737)), MD Kiosk 4.7.5, MD Core 5.13.3) to ensure optimal performance, security, and compatibility. |
| Improved Out-of-box Experience Initial Setup Wizard | The UX of Out-of-box Experience is redesigned to provide more intuitive, streamlined, and visually improved interface. The new user experience makes it easier and faster to get started. |
| Enhanced Auto-Upgrade process for Kiosk Hardened Image | The auto-upgrade for Kiosk Hardened image has been improved for greater stability. This release also includes refined messages and visual enhancements for a better user experience. Certificates stored in .SSH folder will be fully backup. |
| Kiosk Hardened Image upgrade supports in My OPSWAT | Kiosk Hardened Image upgrade options are now supported in My OPSWAT, allowing administrators to manage software updates more efficiently |
| Included required dependency for SBOM engine | JDK dependency is included to ensure SBOM engine will deploys successfully without requiring any additional steps |
| Improve USB detection time in Kiosk devices with floppy drive connected | Optimized USB detection performance in environments where floppy disk drive is present. |

| **KIOSK Hardened Image 25.03.0** |  |
| --- | --- |
| **28 February 2025** |  |
| **MD KIOSK version** | **4.7.4** [Release Notes](https://www.opswat.com/docs/mdkiosk/v4.7.4/release-notes) |
| **MD Core version** | **5.13.3** [Release notes](https://www.opswat.com/docs/mdcore/v5.13.2/release-notes) |
| **Windows OS version** | Windows 10 IoT Enterprise LTSC (21H2, Build 10944.5608) |
| **What's new** |  |
| Application and system updates | Updated applications and system components to the latest versions (Windows 10 IoT Enterprise LTSC (21H2, Build 10944.5608), MD Kiosk 4.7.4, MD Core 5.13.3) to ensure optimal performance, security, and compatibility. |
| Updated BIOS version | Updated BIOS to the latest version. |
| Include BIOS version information in description | BIOS version information is included in the Hardened Image description to enhance troubleshooting process. |

| **KIOSK Hardened Image 25.02.0** |  |
| --- | --- |
| **28 February 2025** |  |
| **MD KIOSK version** | **4.7.4** [Release Notes](https://www.opswat.com/docs/mdkiosk/v4.7.4/release-notes) |
| **MD Core version** | **5.13.2** [Release notes](https://www.opswat.com/docs/mdcore/v5.13.2/release-notes) |
| **Windows OS version** | Windows 10 IoT Enterprise LTSC (21H2, Build **19044.5371**) |
| **What's new** |  |
| Application and system updates | Updated applications and system components to the latest versions (Windows 10 IoT Enterprise LTSC (21H2, Build 19044.5487), MD Kiosk 4.7.4, MD Core 5.13.2) to ensure optimal performance, security, and compatibility. |
| Initial Setup Wizard | On the first startup, Kiosk automatically launches an initial setup wizard, allowing the administrator to create an account and activate the license |
| Enhanced Auto-Upgrade for Kiosk Hardened Image | The auto-upgrade for Kiosk Hardened image has been improved for greater stability. This release also includes refined wording and visual enhancements for a better user experience. |
| Disable camera on Kiosk K1001 | Camera is disabled on Kiosk K1001 by default |

| **KIOSK Hardened Image 25.01.1** |  |
| --- | --- |
| **7 February 2025** |  |
| **MD KIOSK version** | **4.7.3** [Release Notes](https://www.opswat.com/docs/mdkiosk/v4.7.3/release-notes) |
| **MD Core version** | **5.13.0** [Release notes](https://www.opswat.com/docs/mdcore/v5.13.0/release-notes) |
| **Windows OS version** | Windows 10 IoT Enterprise LTSC (21H2, Build **19044.5371**) |
| **What's new** |  |
| System updates | Updated system components to the latest versions to ensure optimal performance, security, and compatibility. |
| Backup and restore IP address of MD Core | Kiosk backups include and restore the configured IP address of MD Core |

| **KIOSK Hardened Image 25.01.0** |  |
| --- | --- |
| **30 December 2024** |  |
| **MD KIOSK version** | **4.7.3** [Release Notes](https://www.opswat.com/docs/mdkiosk/v4.7.3/release-notes) |
| **MD Core version** | **5.13.0** [Release notes](https://www.opswat.com/docs/mdcore/v5.13.0/release-notes) |
| **Windows OS version** | Windows 10 IoT Enterprise LTSC (21H2, Build **19044.5247**) |
| **What's new** |  |
| System updates | Updated system components to the latest versions to ensure optimal performance, security, and compatibility. |
| Auto Upgrade Kiosk Hardened Image | With MetaDefender Kiosk 4.7.3 bundled in Kiosk Hardened Image 25.01.0, administrators can initiate the upgrade for Kiosk Hardened Image (25.01.0 or later) directly from Kiosk WebMC. The upgrade process backs up essential system and product configurations, automatically downloads the latest version of Kiosk Hardened Image, and performs the upgrade. In case of failure, Kiosk would automatically revert to the previous version to ensure continuity. |
| Enable RDP (Remote Desktop Protocol) from Kiosk WebMC | Administrators can enable RDP (Remote Desktop Protocol) through Kiosk WebMC. Once enabled, Kiosk will modify the necessary services and settings. |

| KIOSK Hardened Image 24.09.0 |  |
| --- | --- |
| **30 September 2024** |  |
| **MD KIOSK version** | **4.7.1.9897** [Release Notes](https://docs.opswat.com/mdkiosk/v4.7.1/release-notes/release-notes) |
| **MD Core version** | **5.11.1** [Release notes](https://docs.opswat.com/mdcore/v5.11.1/release-notes/release-notes) |
| **Windows OS version** | Windows 10 IoT Enterprise LTSC (21H2, Build **19044.4894**) |
| **What's new** |  |
| System updates | Updated system components to the latest versions to ensure optimal performance, security, and compatibility. |

| **KIOSK Hardened Image 24.06.0** |  |
| --- | --- |
| **27 June 2024** |  |
| **MD KIOSK version** | **4.6.8** [Release Notes](https://docs.opswat.com/mdkiosk/v4.6.8/release-notes/release-notes) |
| **MD Core version** | **5.10.0** [Release notes](https://docs.opswat.com/mdcore/v5.10.0/release-notes/release-notes) |
| **Windows OS version** | Windows 10 IoT Enterprise TLSC 21H2 (Build **19044.4529**) |
| **What's new** |  |
| Update MS Edge Application | In the new hardened image, only the MS Edge browser is included, and it has been updated to the latest version. |
| Hostname Naming Convention | The hardened image version information will be included in the hostname of the hardened image. This will help customers easily identify the version of the hardened image deployed on the KIOSK machine.  The format is: `<DeviceModel>-<YYMM>-<version>` (e.g., `K2100-2406-0`: The first release in June 2024 for K2100 device). |
| Enhanced Hardening for KIOSK | In this version, additional hardening measures have been applied to enhance the security of the KIOSK device. |
