<!-- source: https://www.opswat.com/docs/cm/product-management/backup-restore-for-metadefender-kiosk -->

# Backup & Restore for MetaDefender Kiosk

Back up every MetaDefender Kiosk's configuration from one console, and roll a Kiosk back to a known-good state when something goes wrong.

![](https://uploads.developerhub.io/prod/97qW/ef76kx6lvw41wwgycao6f4bue57x0tuya1xpc3sgmubf1tpwo7972pmet1hllhyn.png)

- [Backup Workflows](https://www.opswat.com/docs/cm/product-management/backup-restore-for-metadefender-kiosk#backup-workflows)
  - [Create Backup Job](https://www.opswat.com/docs/cm/product-management/backup-restore-for-metadefender-kiosk#create-backup-job)
  - [Manage Backup Job](https://www.opswat.com/docs/cm/product-management/backup-restore-for-metadefender-kiosk#manage-backup-job)
  - [Monitor Backup Progress and Results](https://www.opswat.com/docs/cm/product-management/backup-restore-for-metadefender-kiosk#monitor-backup-progress-and-results)
- [Restore Workflows](https://www.opswat.com/docs/cm/product-management/backup-restore-for-metadefender-kiosk#restore-workflows)
  - [Create Restore Job](https://www.opswat.com/docs/cm/product-management/backup-restore-for-metadefender-kiosk#create-restore-job)
  - [Manage Restore Jobs](https://www.opswat.com/docs/cm/product-management/backup-restore-for-metadefender-kiosk#manage-restore-jobs)
  - [Monitor Restore Progress and History](https://www.opswat.com/docs/cm/product-management/backup-restore-for-metadefender-kiosk#monitor-restore-progress-and-history)
- [Troubleshooting](https://www.opswat.com/docs/cm/product-management/backup-restore-for-metadefender-kiosk#troubleshooting)

## Before You Begin

Keep the following in mind before you create a backup or restore job:

| **Requirement** | **Detail** |
| ---- | ---- |
| Supported devices | MetaDefender Kiosk (Windows) **version** **4.8.7 or later** Kiosk instances that do not meet the version requirement cannot be picked under Specific Devices. When a job targets groups, they still appear in its runs as Skipped, with the reason under Details  |
| License | The **Backup Restore** menu appears when your account has the Backup & Restore license or has at least one Kiosk enrolled. |
| Permissions | To create, edit, stop, delete backup and restore jobs, start a restore, or delete a stored backup, your role needs **Write **permission. Without it you can still view the pages and download backups; the other buttons are disabled. |
| Backup password | A password of at least 8 characters that you can keep safe. My OPSWAT Central Management cannot recover it. |

## Backup Workflows

You create backup jobs, choose which Kiosk to protect, set a backup password, decide how many backups to keep, and set a schedule for them to run automatically. My OPSWAT Central Management sends the command to each Kiosk, tracks the upload, and reports results in the console.

![](https://uploads.developerhub.io/prod/97qW/zvll1jwnh7w6m82bfevij104cctu334qdchmas03knpwsgyhh08nl3yco4x0xnd1.jpeg)

### Create Backup Job

Navigate to** Backup Restore → Backup → MetaDefender Kiosk**, select **Create Backup Job**.

| Step | Details |
| ---- | ---- |
| **Step 1: Enter a job name and description** | Type a Name (required) and an optional Description ![](https://uploads.developerhub.io/prod/97qW/3a181bpj0t2z3iwzau81w2z3fp3nuw6z8wb9s2ulo5xfqc9gaiwkai7dhh9gcfi8.png) |
| **Step 2: Choose target devices to back up** | Pick one option: 1. All Groups applies to every device group 2. Specific Groups applies only to the groups you pick 3. Specific Devices applies only to the individual devices you select ![](https://uploads.developerhub.io/prod/97qW/1qym5weoj5zj3s6btek9r9cdfl4mfnimbqciej0l3p13r4frrfqx29mf1wtpq70i.png) |
| **Step 3: Set the backup password ** | Enter and confirm backup password (at least 8 characters). The password protects every ZIP file this job creates. ![](https://uploads.developerhub.io/prod/97qW/5xfqwck75iy13civcinu7tnkuwdalx5w3ywg98fmmqs1q3fv05t77ifriu63cd8l.png) - My OPSWAT Central Management cannot recover this password - Without password, backups made by this job cannot be restored. - Changing a job's password applies only to new backups; older backups keep the password they were made with. |
| **Step 4: Set retention ** | Choose how many backups to keep per Kiosk: 1, 2 or 3 (default: 3) ![](https://uploads.developerhub.io/prod/97qW/il34optnaybeoqzmgsh3ky850255ww1wkwtn77hx392vmw46976p7rlwr1v0riip.png) When a new backup succeeds, the oldest backup exceeding the limit is removed - **Daily, Weekly, and Monthly **jobs track retention separately. If a Kiosk is included in multiple jobs, it can retain up to the combined limit across those jobs - **One Time** and** Run Immediately **jobs share a single retention count per Kiosk - Backups used for a restore are kept until the restore finishes |
| **Step 5: Set the schedule when backups run on target devices** | 1. **Run immediately after the job is created**: Runs the backup once, as soon as the job is saved ![](https://uploads.developerhub.io/prod/97qW/wje5uiudldli31ek0piw4tm1m37cgm6mo183muvn67hizfqpv9o9uzlwdvi8nelc.png) - **Run on schedule**: runs the backup on a recurring schedule, or once on a specific date ![](https://uploads.developerhub.io/prod/97qW/8v8ovsc82qiwtzjyxjgf10v7jwqe2ii79hv82ds4yavqdawueo0abxua0qgfc6b1.png) - **Frequency** can be One Time, Daily, Weekly, or Monthly. Weekly and Monthly run on the days you pick. If a selected day does not exist in a month (e.g., 31st), the run is skipped - **Timezone**, choose Local device time to run by each device’s own local time, or pick a specific timezone (such as UTC+7) so all devices run at the same moment. For a one-time schedule, the system rejects a start time that is already in the past; with Local device time, a Kiosk whose start time has already passed on its own clock backs up right away - **Max Backup Duration**: from 1 to 24 hours (default 24). measured from the scheduled start time, including offline time. Backups that exceed this limit are marked Timed Out |
| **Step **6**: Create job** | Click **Create **to save the job, or **Discard** to cancel. The job becomes active immediately and appears in Active Jobs ![](https://uploads.developerhub.io/prod/97qW/eq9nls8428cdy4nlalwve7k3icfaawx1vxn4pn2dr3m6c9htoxue9uyg4myvwch3.png) |

### Manage Backup Job

Navigate to **Backup Restore → Backup → MetaDefender Kiosk**, open **Active Jobs** tab.

The tab list jobs that are Scheduled, Running or Stopped; a Run immediately or One Time job moves to History when its run ends. Click a job to open its detail.

![](https://uploads.developerhub.io/prod/97qW/wwaax16q3hs3yu46km0dphsrqtebqminw6xmslvjcff4pnwj9u9ypu0gehhwalk6.png)

The header shows the job status, description, target, and so on.

![](https://uploads.developerhub.io/prod/97qW/3ryjwskcialr9edtn61g9gt1wt8lbndvjhwyeju6bkm6jakp7fubpwe7hpwix11q.png)

Use the **Action** menu at the top right of the detail page, or ⋯ at the end of the job's row, to manage the job:

| Action | What it does |
| ---- | ---- |
| **Clone** | Duplicates the job's settings into a new job. Clone is also available on runs in **History**, so you can re-create a job from a past run |
| **Stop** | No new runs start. Kiosks that have not received the backup command are cancelled. Kiosks that have may still complete and keep the backup |
| **Edit** | Changes the job's settings, such as its targets, password, retention, or schedule. Available before the first run or after the job is stopped. Password fields are cleared and must be re-entered A new password applies only to backups made after the change. Saving a stopped job reactivates it after the last run finishes |
| **Delete** | Removes the job from **Active Jobs**. Past runs remain in **History**, and its stored backups are kept. Available before the job's first run, or once it is stopped |

Note To edit or delete a job that has already run, stop it first

### Monitor Backup Progress and Results

While a backup runs, the job detail page lists every targeted Kiosk with details such as version, group, upload progress, backup size, start time, end time, etc.

Use the status tabs to narrow large runs: All, Pending, In Progress, Success, Failed and Skipped. Timed out counts under Failed; Delivered and Cancelled show under All only.

![](https://uploads.developerhub.io/prod/97qW/zaxpdtm2j2kgaukgrdes0kh49wdt45ma1qu1tqtb2df03m4msnlq382gb1530njb.png)

| Device status | Meaning |
| ---- | ---- |
| **Pending** | The Kiosk has not picked up the backup command yet |
| **Delivered** | The Kiosk received the backup command and has not started yet |
| **Running** | The Kiosk is creating the ZIP file and uploading it to My OPSWAT Central Management storage. Listed under the In Progress tab |
| **Success** | The backup completed and is now a restore point for that Kiosk |
| **Failed** | The backup did not complete. Check **Details** on the row for the reason |
| **Timed out** | The Kiosk did not finish within Max Backup Duration; nothing was stored. Counted under the Failed tab |
| **Cancelled** | The job was stopped or deleted before the Kiosk received the command |
| **Skipped** | The Kiosk was not backed up in this run |

Results are summarized in **Active Jobs** and recorded in **History**. Each History row shows the job name, target, schedule, start and end time, and the number of Kiosks that ended as Success, Failed, or Skipped. A failed or timed-out run never removes an older backup.

![](https://uploads.developerhub.io/prod/97qW/r4ogd4o7zs9942griu7nopohi756opd0w230pecalrc4ced8l9o6l4mf20m9nw43.png)

On a run’s details page, click ⋯ for a Kiosk in Success status:

- Select **Download** to save password-protected ZIP file (link valid for 15 minutes)
- Select **Restore** to Create Restore Job with the Kiosk and backup preselected
- Select **Delete** removes the backup unless it is being used by a restore

![](https://uploads.developerhub.io/prod/97qW/ujl4nlmdx1s70f0v3lk1x1fiacv1339zlrn0xkr6si0nbjupdl2kpa9wtii5lpum.png)

## Restore Workflows

Restore a Kiosk to an earlier, known-good configuration, for example after a misconfiguration or a failed change. A restore takes **one backup from one Kiosk** and writes it back to **that same Kiosk**.

![](https://uploads.developerhub.io/prod/97qW/tazoc1mdtacux1nscfzdv0p6ewfzinqglsqmbe14by7avtosvjk104o7x0am7o88.png)

Three differences from backup affect most of the restore rules:

- **A restore runs once.** It has no frequency or recurring schedule. You can run it immediately or once at a date, time, and timezone you pick.
- **A restore targets a single Kiosk.** You cannot restore to groups, and a backup cannot be restored to a different Kiosk than the one it came from.
- **A restore replaces the current configuration.** The Kiosk's existing configuration is overwritten by the backup. You must confirm this before you can create the job.

Note Restore is available on **MetaDefender Kiosk 4.8.7 or later**. A Kiosk runs one backup or restore at a time, and can have only one restore waiting or running.

### Create Restore Job

Navigate to **Backup Restore → Restore → MetaDefender Kiosk** and select **Create Restore Job**.

| Configuration | Details |
| ---- | ---- |
| **Name & Description** | Enter a **Name** (required, for example `Roll back kiosk-lobby-01`) and an optional **Description** ![](https://uploads.developerhub.io/prod/97qW/b89v37nj9k9gd6e2yxxwskgzvkgl37sv18aq62rvson8kr5pveob31gb4ww6l8ix.png) |
| **Restore Source** | ![](https://uploads.developerhub.io/prod/97qW/6ulbzew8loqhob1djbkw84bpp6xgfv8hjn0zej5zybg47gb2dz8h9pibxwzgs4ww.png) - **Device**: select the Kiosk to restore. All Kiosks running version 4.8.7 or later are available. Enter device name to find it - **Restore Point**: select the backup to restore. The Kiosk's stored backups are listed by the time they were taken. The list is empty when the Kiosk has no backup yet. Below it you see the backup's size, the Kiosk version that made it and its backup job Note A Kiosk backup can only be restored to the Kiosk it came from |
| **Backup Password** | Enter the password that was set on the backup job that made this backup.  ![](https://uploads.developerhub.io/prod/97qW/ow95j3mwza7recl0rpxg0wosl6s4kgcx00sowpwyxojrj5x9l4i5thgsf8yatplw.png) The password is stored only for the duration of the restore and is deleted when the restore completes, is stopped, or is deleted Warning If the password is incorrect or unavailable, the restore fails and the Kiosk keeps its current configuration. Backup passwords cannot be recovered |
| **Schedule** | - **Run immediately after the job is created** starts the restore as soon as the job is saved. It is unavailable while the Kiosk is running a backup ![](https://uploads.developerhub.io/prod/97qW/el8d16tltco00eehqd9fhkix6dmhcj1zp2mfus15n2ljnmqegm1eq8xn22m1irux.png) - **Run on schedule** runs the restore once, at a date, time, and timezone you pick. Local device time uses the Kiosk's own clock and needs the time zone the Kiosk reports; if it has none, pick a fixed timezone. If a backup is running, the restore waits for it to finish ![](https://uploads.developerhub.io/prod/97qW/09xsw86dsz31x3woj0r7xvon94ii8djq07otcdide0ybhtwhlqcs3v8mmy2zyp68.png) - **Max Restore Duration** from 1 to 24 hours (default 24), the same range as backup, counted from the scheduled start, including time spent waiting for a busy Kiosk. If the Kiosk has not finished by then, the restore is marked **Timed out** and counts as Failed |
| **Complete** | Tick "I understand the current configuration will be replaced" and select Create to restore. or Discard to cancel |

### Manage Restore Jobs

Navigate to **Backup Restore → Restore → MetaDefender Kiosk**, open Active Jobs tab. Restores are shown as Scheduled, Running, or Stopped. Use Filter to narrow the list, and click a restore to view its details.

![](https://uploads.developerhub.io/prod/97qW/sa1a7yeh50din9q0o8d9b1x7shvstzzn7roegz1btl7n2uknprq36cu3l8djbjzk.webp)

The header shows the job status, description, target, and so on.

![](https://uploads.developerhub.io/prod/97qW/752u8fqx7rjiwhdbm2nbc7wcehrpbthbmgxwe1mg0cqeliwiqqc02d65i3e6v8gu.png)

Use the** Action **menu on the detail page, or ⋯ on the row, to manage the job.

| Action | What it does |
| ---- | ---- |
| **Clone** | Duplicates the restore job's settings into a new job. Clone is the only action available on a completed job and on runs in **History** |
| **Stop** | Available only while the restore is Scheduled. A stopped restore does not go to History; it stays on Active Jobs |
| **Edit** | Changes the job's settings. Available only while the job is Scheduled or Stopped |
| **Delete** | Removes the job from **Active Jobs**. Available only while the job is Scheduled or Stopped. The restored backup is kept |

### Monitor Restore Progress and History

The job detail page shows the Kiosk being restored with its status, version, group and, when it did not succeed, the reason under Details.

![](https://uploads.developerhub.io/prod/97qW/bxm1oz7e3nlsnsnzollzkvmh542hobuc07p0pp8icbn3hfp29smq2f0qmyiey91a.png)

| Device status | Meaning |
| ---- | ---- |
| **Pending** | The Kiosk has not picked up the restore command yet. It can still be stopped, edited or deleted |
| **Delivered** | The Kiosk received the restore command. It can no longer be stopped, edited or deleted |
| **Running** | The Kiosk is downloading the backup and applying it. Listed under the In Progress tab |
| **Success** | The restore completed and the Kiosk is running the restored configuration |
| **Failed** | The restore did not complete, for example because the backup password was wrong. Check **Details** on the row for the reason. The Kiosk keeps its configuration |
| **Timed out** | The restore did not finish within Max Restore Duration. **Timed out** appears in the **Details** column and in the job's **Error** field, and the run counts as Failed |
| **Stopped** | Stopped before the Kiosk picked it up. It stays on Active Jobs until you edit or delete it |

![](https://uploads.developerhub.io/prod/97qW/djonz1ir6j1srfz783vdr7u291z3lqadg4ff0w6zzogcyv6k4k5cfbliyix3omil.png)

Note A restore has no Skipped or Partial Success result. Either the configuration was replaced or it was not.

Go to **Backup Restore > Restore > MetaDefender Kiosk > History** to review finished restores. History lists every completed restore run, newest first, with the job name, target Kiosk, schedule, start and end time, and the Success and Failed counts.

Each restore job runs once, so History shows one row per finished restore. Use **Search by name** to find a run and **Clone** to re-create its job.

## Troubleshooting

| Issue | Cause | Resolution |
| ---- | ---- | ---- |
| A Kiosk is missing from the backup target picker | The Kiosk is on a version earlier than MetaDefender Kiosk 4.8.7, or it is beyond the first 50 matches | Upgrade the Kiosk to 4.8.7 or later, or search by entering part of its name. Alternatively, add its group as a backup target and the Kiosk will be included in the next scheduled run |
| A Kiosk is missing from the restore **Device** list | The Kiosk is on a version earlier than 4.8.7 | Upgrade the Kiosk to 4.8.7 or later |
| There is no restore point to pick | The Kiosk has no stored backup yet | Run a backup job that targets the Kiosk and wait for a Success result |
| The restore point I need is gone | Retention keeps at most 3 backups per Kiosk in each job. A newer successful backup of the same job removed the oldest one | Set retention to 3 on jobs that protect critical Kiosks, and schedule backups no more often than you need restore points |
| Restore fails or cannot open the backup | The backup password entered does not match the password the backup was made with | Use the password that was set on the backup job at the time of that backup. A later password change does not apply to older backups |
| A Kiosk shows **Timed out** | The backup or restore did not finish within its Max Backup Duration or Max Restore Duration, counted from its scheduled start | Check the Kiosk is online and reachable, then clone the job and increase the duration (up to 24 hours for both backup and restore) |
| A Kiosk shows **Skipped** on a backup run | The Kiosk was not backed up in this run: another backup or restore was running on it, or its version is older than 4.8.7 | Open the job detail page and check the **Details** column for the reason, then confirm the Kiosk still meets the version requirement. A Daily, Weekly or Monthly job tries it again in its next run |
| Edit or Delete of a backup job is refused | The job has already run and is not stopped | Stop the job first, then edit or delete it |
| "Another restore is using this backup. Try again when it finishes." | Another restore is waiting for or running that backup | Wait for it to end, or stop it while it is still Scheduled |
| A stopped restore is still on Active Jobs | Stopped restores stay there until you edit or delete them | Edit it and save to run it again, or delete it |
| Settings come back after a restore | The Kiosk follows its group policy, which My OPSWAT Central Management applies again after the restore | Change these settings in the policy instead |

## Important Notes

- Backup and Restore require MetaDefender Kiosk **4.8.7 or later**.
- Each backup is one password-protected ZIP file containing the whole Kiosk configuration, stored in Central Management storage.
- Backup passwords are never displayed and cannot be recovered. Changing a job's password applies only to new backups.
- At most 3 backups are kept per Kiosk in each job. The oldest is removed when a new backup of that job succeeds.
- A backup can only be restored to the Kiosk it came from, and a restore replaces the Kiosk's current configuration.
- A Kiosk runs one backup or restore at a time, and can have only one restore waiting or running.
- When a Kiosk follows a group policy, My OPSWAT Central Management applies the policy again after a restore, so the policy's settings win over the backup.
- Backups of a Kiosk removed from My OPSWAT Central Management are kept for 30 days, in case it comes back.

---

[All pages in this documentation](https://www.opswat.com/docs/cm/llms.txt)
