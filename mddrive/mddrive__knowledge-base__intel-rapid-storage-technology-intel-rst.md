<!-- source: https://www.opswat.com/docs/mddrive/knowledge-base/intel-rapid-storage-technology-intel-rst -->

# Warning: Intel RST Enabled

View as Markdown Ask ChatGPT about this page Ask Claude about this page Connect your AI tool
## [Issue](/docs/mddrive/knowledge-base/intel-rapid-storage-technology-intel-rst#issue)

MetaDefender Drive boots the device, but **Disk Status and Remediation** finds no disk.

The **RAID/RST enabled** warning at startup, with the **Reboot** and **Ignore and Continue** buttons

### [RAID/RST enabled warning](/docs/mddrive/knowledge-base/intel-rapid-storage-technology-intel-rst#raidrst-enabled-warning)

From v4.4.12, the **RAID/RST enabled** warning opens at startup when storage is set to RAID (Intel RST or RAID On).

- On RAID On, the Drive reads the local drives but scans much slower than in AHCI.
- The warning lists the steps to switch SATA to AHCI. Its QR code opens **Solutions** below.
- **Reboot**: restart and change the setting in the BIOS.
- **Ignore and Continue**: keep going without changing it.

## [Cause](/docs/mddrive/knowledge-base/intel-rapid-storage-technology-intel-rst#cause)

Some devices ship with Intel RST on. Intel RST stops MetaDefender Drive from detecting and accessing the storage partitions.

## [Solutions](/docs/mddrive/knowledge-base/intel-rapid-storage-technology-intel-rst#solutions)

1. In the BIOS, open the SATA configuration.
2. If SATA Mode is RAID ("RAID: ON", "with RAID"…), switch it to AHCI.
3. Plug in MetaDefender Drive and boot it again.
4. Before booting Windows again, set the SATA configuration back in the BIOS.

Warning

OPSWAT MetaDefender Drive doesn't alter your data.

Changing the storage configuration can corrupt data beyond recovery:

- Breaking a RAID setup may make the data unreadable.
- Changing RST to AHCI may stop Windows from booting.

Follow these steps carefully: <https://discourse.ubuntu.com/t/ubuntu-installation-on-computers-with-intel-r-rst-enabled/15347>
