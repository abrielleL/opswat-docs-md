<!-- source: https://www.opswat.com/docs/mddrive/configuration/preferences-telemetry -->

# Preferences → Telemetry

View as Markdown Ask ChatGPT about this page Ask Claude about this page Connect your AI tool

**Telemetry** sends OPSWAT reports about the scans run on the drive. Here you turn it on and choose when reports are sent and what they contain.

Info

- The **Telemetry** card is on Bare Metal only (not In-Session, not Toolkit).
- Drives managed by My OPSWAT Central Management: set in the policy's Telemetry Settings.
## Turn On Telemetry

**Send telemetry to OPSWAT** is off by default: nothing is counted or sent.

1. Go to **Settings** > **Preferences**.
2. On the **Telemetry** card, turn on **Send telemetry to OPSWAT**.

The card shows when reports are sent and how many categories are selected, e.g. "After each scan · 4 categories".

The **Telemetry** card on the **Preferences** page

Network Access

Reports go to an OPSWAT collector over the network. Behind a firewall or proxy, allow **activation.dl.opswat.com** on port **443** (gRPC over TLS).

## Telemetry Settings

1. On the **Telemetry** card, click **Edit**.
2. Optional: select **Send every hour** (one report per hour instead of one per scan).
3. Under **Data to send**, select the categories.
4. Click **Save**.

The **Telemetry Settings** popup

### Data to Send

| Category | Selected by default |
| --- | --- |
| **Scan count** | Yes |
| **Scan results** | Yes |
| **Scan time** | Yes |
| **Enabled features** | Yes |
| **Resource usage** | No |

**Scan results** = "Threats, vulnerabilities, blocked files and skipped files".

Every report also includes:

- Deployment ID
- Product version
- Operating system
- CPU count
- Memory size
- License type (commercial or evaluation)

### Rules

- Select at least one category. Otherwise **Save** shows "Select at least one category to send, or turn telemetry off."
- Default: one report after each scan ends (completed or cancelled).
- **Send every hour**: one report per hour.

## Reports That Are Not Sent

| Situation | What happens |
| --- | --- |
| You turn off **Send telemetry to OPSWAT** | Reports that have not been sent yet are dropped. |
| You power off the device | Reports that have not been sent yet are dropped. |
| The collector does not accept a report | The report is not sent again. |

## Managed by My OPSWAT Central Management

On a managed drive the **Telemetry** card is locked: **Edit** becomes **View** (read-only).

**Telemetry Settings** on a drive managed by My OPSWAT Central Management (view only)
