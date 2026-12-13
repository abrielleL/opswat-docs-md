<!-- source: https://www.opswat.com/docs/cm/deployment/upgrading-my-opswat-central-management -->

# Upgrading My OPSWAT Central Management

Copy page[View as Markdown](https://www.opswat.com/docs/cm/deployment/upgrading-my-opswat-central-management.md) Summarize this page Ask ChatGPT about this page Ask Claude about this page Connect your AI tool

For AI agents: every page of this documentation is listed in [llms.txt](https://www.opswat.com/docs/cm/llms.txt), with a link to its markdown. This page is also available as [markdown](https://www.opswat.com/docs/cm/deployment/upgrading-my-opswat-central-management.md).

Info

If you installed My OPSWAT Central Management version 10.2.2509 or earlier, use Option 1. If you installed version 10.2.2510 or later, use Option 2.

**Important (Windows):** Starting with version 10.8.26110, .NET Desktop Runtime 10.0 (64-bit) is required. Install it before you upgrade. See [MSI Installation — Windows](/docs/cm/deployment/system-requirements#msi-installation--windows)

### [Option 1: Upgrade to version 10.2.2510](/docs/cm/deployment/upgrading-my-opswat-central-management#option-1-upgrade-to-version-1022510)

To upgrade to a newer version of My OPSWAT Central Management, please first [Uninstall My OPSWAT Central Management](/docs/cm/deployment/uninstall-my-opswat-central-management). Then, follow the steps in the appropriate installation guide to reinstall the product using the new package.

- **Windows Installation Guide:** [MSI Installation - Standalone mode](/docs/cm/deployment/msi-installation)
- **Linux[Red Hat Enterprise Linux] Installation Guide:** [RPM Installation](/docs/cm/deployment/rpm-installation)

**Note:** All existing My OPSWAT Central Management configuration and data will be kept during this process.

Info

Uninstalling My OPSWAT Central Management will not cause any data or settings loss including files, configuration, and license. If you want to perform a clean uninstall and reinstall, please refer to [Clean uninstall of OPSWAT Central Management.](https://www.opswat.com/docs/cm/deployment/uninstall-my-opswat-central-management)

### [Option 2: Upgrade to version 10.3.2511 or later](/docs/cm/deployment/upgrading-my-opswat-central-management#option-2-upgrade-to-version-1032511-or-later)

#### [Windows](/docs/cm/deployment/upgrading-my-opswat-central-management#windows)

If you are installing version 10.2.2510 or later, My OPSWAT Central Management supports in-place upgrades. You do not need to uninstall the previous version before installing the new one:

- Download the latest My OPSWAT Central Management installer.
- Run the installer on the system where the current version is installed.
- Follow the on-screen instructions to complete the upgrade.
- Verify that all services are running correctly.

#### [**Linux[Red Hat Enterprise Linux]**](/docs/cm/deployment/upgrading-my-opswat-central-management#linuxred-hat-enterprise-linux)

My OPSWAT Central Management [RPM] supports in-place upgrades. You do not need to uninstall the previous version before installing the new one:

• Download the latest My OPSWAT Central Management installer.

• Run the installer on the system where the current version is installed.

# Upgrade MOCM installation
sudo dnf install MyOPSWATCentralManagement-10.x.x.x.rpm
# Reload the system daemon configuration
sudo systemctl daemon-reload
# Stop all supporting components to ensure that they are started with the latest configuration as part of mocm
sudo systemctl stop redis nginx rabbitmq-server
# Start all OCM services
sudo systemctl start mocm-all.target
# Check the overall OCM target status
sudo systemctl status mocm-all.target
# List the status of all individual OCM services
sudo systemctl list-units mocm-*

• Once all services are up and running, you can access the mocm setup page via your web browser:

- **URL:** `<server_ip>:9000/loading`

*(Replace <server_ip> with the actual IP address of your mocm server.)*
