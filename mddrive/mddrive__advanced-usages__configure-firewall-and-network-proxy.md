<!-- source: https://www.opswat.com/docs/mddrive/advanced-usages/configure-firewall-and-network-proxy -->

# Configure Firewall and Network Proxy

View as Markdown Ask ChatGPT about this page Ask Claude about this page Connect your AI tool

A firewall or proxy can block MetaDefender Drive from reaching OPSWAT Central Management, or the Toolkit from downloading updates. If so:

- allow the hosts below in the firewall;
- set the proxy if your network uses one.

## [Hosts to Allow](/docs/mddrive/advanced-usages/configure-firewall-and-network-proxy#hosts-to-allow)

Your network admin must allow the hosts each product needs:

| **Address** | **Used for** | **Needed by** |
| --- | --- | --- |
| `update.dl.opswat.com` (HTTPS, port 443) | Engine updates | MetaDefender Drive, Drive Toolkit |
| `installer-cdn.opswat.com` (HTTPS, port 443) | Drive software upgrades (`/MD_Drive/3.0/update_infra/main/`) and Toolkit upgrades (`/MD_Drive_Toolkit/3.0/update_infra/main/`) | MetaDefender Drive, Drive Toolkit |
| `activation.dl.opswat.com` (HTTPS, port 443) | License activation; telemetry reports when **Send telemetry to OPSWAT** is on (gRPC over TLS) | MetaDefender Drive, Drive In-Session, Drive Toolkit |
| Your on-premises Central Management server | Settings, reports, and updates from Central Management | MetaDefender Drive, Drive In-Session, Drive Toolkit (only when the Drive is enrolled in Central Management) |
| Your MetaDefender Managed File Transfer server | Sending files to MetaDefender Managed File Transfer | MetaDefender Drive (only when this is set up) |
| `ip-api.com` (HTTP, port 80) | Location of the scanned device shown in the report | Drive In-Session (optional) |

Updates From Central Management

Updates from on-premises Central Management need a direct connection to that server. License activation still uses `activation.dl.opswat.com`.

Location Lookup

If `ip-api.com` is blocked, In-Session still scans; only the device location in the report is empty.

## [Editing Network Proxy](/docs/mddrive/advanced-usages/configure-firewall-and-network-proxy#editing-network-proxy)

On Linux:

1. Open the system settings.
2. Open **Network** (left pane or search).
3. Click the **Gear Icon** in **Network Proxy**.
4. Select **Manual**.
5. Enter the proxy details from your IT team.

Network Proxy settings on Linux
