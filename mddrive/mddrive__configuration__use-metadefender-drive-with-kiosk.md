<!-- source: https://www.opswat.com/docs/mddrive/configuration/use-metadefender-drive-with-kiosk -->

# Use MetaDefender Drive with MetaDefender Kiosk

View as Markdown Ask ChatGPT about this page Ask Claude about this page Connect your AI tool

From **MetaDefender Drive v4.4.5** and **Toolkit v3.8.5**, inserting the drive into a Kiosk syncs its pre-boot and In-Session reports to **OPSWAT Central Management**. The Kiosk emails the user a signed PDF with a tamper-evident **Media Passport** (QR code) of the latest scan.

Requires **MetaDefender Kiosk v4.8.7** or later.

### What you get

- **Enroll to Central Management**, if not enrolled.
- **Activate or renew the license** over the Kiosk's internet.
- **Config and report sync**, no manual export.
- **Engine and firmware refresh** in the same insertion.
- **Signed PDF and Media Passport** emailed with a QR code.
- **One posture report** for boot and In-Session results.

### Kiosk Setup

Set these on the Kiosk management console before going live.

#### Enable the MetaDefender Drive integration

Go to **Workflows > Integration Workflow > MetaDefender Drive**.

Workflows > Integration Workflow > MetaDefender Drive

- **MetaDefender Drive SIMPLIFIED** ON: default options, no passport.

MetaDefender Drive SIMPLIFIED and DEFAULT workflows

- **Metadefender Drive DEFAULT** ON: customize it like other Kiosk workflows, plus Drive-specific settings:

**User Questions:**

User Questions

**Processing Configurations:**

Processing Configurations

**Report Configurations:**

Report Configurations

**Email Configurations:**

Email Configurations

#### Configure SMTP / Microsoft 365 for sending emails

1. Go to **Configuration > Email > Email Settings**.
2. Pick SMTP or Microsoft 365 (Graph API); fill in host, port, authentication.
3. Click **Test setting** before going live.

Email Settings: SMTP or Microsoft 365

### End-user workflow at the Kiosk

Every screen of this workflow shows the inserted drive on one line: **MetaDefender Drive | Serial Number: … | Version: …**.

Inserting MetaDefender Drive with Smart Touch to Kiosk

A Smart Touch shows this on its screen:

Smart Touch screen when inserted into a Kiosk

#### Activate or Renew the Drive License

A drive with no license (**No license found**) or an expired one opens **MetaDefender Drive License** first. A licensed drive skips it.

No license found: press Continue

1. Click **Continue**: **License Activation** opens (**License Renewal** if expired).
2. Enter the 32-character license key.
3. Click **Activate**.

A rejected key shows **Activation failed** and the reason, e.g. **This key isn't valid. Re-enter it exactly as OPSWAT sent it.** Fix it and click **Activate** again.

Activation failed: the key isn't valid

On success: **License activated**, with **Tier** and **Valid until**.

License activated: Tier and Valid until

4. Click **Continue**. **Update your MetaDefender Drive** shows **Sync reports**, **Update engines** and **Update Drive version**. Click **Start**.

Update your MetaDefender Drive: press Start

**Updating your MetaDefender Drive** shows the progress.

Updating your MetaDefender Drive

**Cancel** on **MetaDefender Drive License** ends the session and ejects the drive.

Depending on the workflow, the user may be asked to log in:

Kiosk login

#### Enter email to receive the scan report

At **Send Scan Report**, the user enters an email address.

Send Scan Report: enter an email address

#### Drive detected — start sync

The Kiosk offers **Syncing Reports**, **Update Engines**, **Upgrade Drive version**. **START** shows only when every check passes.

Drive detected: START

A failed check (Central Management, license, engines or firmware) turns its row red, and **START** becomes **Retry** (runs the checks again).

Cannot reach My OPSWAT Central Management: Retry

Tap a red row for details.

Details of a failed check: server and error

If **START** is refused, **Could not start** shows the cause.

Could not start: nothing was changed on the drive

#### Sync and update progress

Each action runs in turn, with live progress, until **Finish**.

Sync and update in progress

Sync and update finished

Info

The engines are copied to the drive now and installed at its next boot.

- If the session ends during **Update Engines**, the engines on the drive stay intact.
- A failed task shows a headline, the reason and what to check. Expand **Technical details** for the server, proxy, HTTP status, file or Windows error.

View Details: the error of each task

### Email delivered to the user

With SMTP and the workflow set up, one email per scan (In-Session and Bare Metal) is sent after the session:

- **In-Session Scan Email:**

  In-Session scan email
- **Bare Metal Scan Email:**

  Bare Metal scan email

The emailed PDF contains:

- **Page 1 — Media Passport**: SAFE/UNSAFE badge, validity, QR code, scan totals, user + device info.
- **Following pages — Full session log**: report ID, totals, MDD version + hardware, BIOS, archive settings, disks, engine versions, scan paths.

With no totals in the report, the passport uses the final verdict; with no verdict either, it shows **UNSAFE**, never **SAFE**.

Three example outcomes, same template:

#### Outcome 1 — Clean drive (SAFE)

No threats found. Green **SAFE** badge; all files under **Allowed files**.

Media Passport: SAFE

#### Outcome 2 — Cancel / No Threats (UNSAFE)

Scan cancelled. With **Cancelled Scans** in the Scan Result settings, the passport shows **UNSAFE** / **Reflects Scan Result settings** even with no threats.

Media Passport: cancelled scan, UNSAFE

#### Outcome 3 — Infected drive (UNSAFE)

Blocked files detected. **UNSAFE** badge shows the exact count (e.g. **28 blocked files detected**).

Media Passport: infected drive, UNSAFE

In-Session: only a Full Scan generates the Passport.

#### Troubleshooting

- **No email received** — re-run the test in Email Settings; check From address is allowed by your SMTP relay.
- **QR code missing** — confirm Include QR code is enabled and placeholders are valid.
- **Drive not detected** — confirm Enable Drive Integration is ON and the USB port supports USB 3.x.
- **Signature invalid in PDF** — verify the certificate selected under Logging is valid and trusted by the recipient.
- **License activation fails** — the Kiosk shows the reason, for example **Connect to the internet and try again.**, **Check your proxy settings.** or **This key isn't valid. Re-enter it exactly as OPSWAT sent it.** Do what the message says.
- **Run failed** — the error screens show the drive's serial number and version.

An error has occurred: Retry or Finish

- **Could not create the Media Passport … Failed to flush the stream** — the drive is too full. Existing reports are unchanged. Free space, then retry.

Media Passport not created: the drive is too full

- **Could not read settings.json on the MetaDefender Drive, so it was left unchanged** — another program (e.g. antivirus) has it open. Nothing is sent to Central Management. Retry.

settings.json could not be read
