<!-- source: https://www.opswat.com/docs/cm/product-management/backup-and-restore -->

# Backup and Restore

Backup & Restore is a feature in My OPSWAT Central Management that lets you automatically back up the full system image of Windows endpoints across your organization. When a machine fails or needs to be rolled back, you can restore it to a known-good point in time from the same console.

Backup and Restore feature is currently available for **MetaDefender Endpoint** and **MetaDefender Kiosk**.

- [Backup & Restore for MetaDefender Endpoint](https://www.opswat.com/docs/cm/endpoint-security-solution/backup---restore)
- [Backup & Restore for MetaDefender Kiosk](https://www.opswat.com/docs/cm/product-management/backup-restore-for-metadefender-kiosk)

> This feature is available only through on-demand configuration. Please contact [OPSWAT Support](https://www.opswat.com/support/contact-support) for assistance.

## **Main Screens and Navigation**

You open the feature from the left-hand menu under **Backup Restore**.

![](https://uploads.developerhub.io/prod/97qW/wwxpa9918gleiw0bhmcwv3ivua6cgjufsiw11edsk7pej8w2798x0vqjdg5fc3bd.png)

Backup & Restore has the following **sub-pages:**

| Sub-pages | Details |
| ---- | ---- |
| **Dashboard** | See fleet-wide backup coverage, run statuses, top failure reasons, and the devices that need attention ![](https://uploads.developerhub.io/prod/97qW/438mv3nijeux9kk178xnyasfiv08nm5uf1j3supoi3s06jdqtfcse1rxogg11kro.png) |
| **Backup** | Use the product tabs at the top to switch between MetaDefender Endpoint and MetaDefender Kiosk. 1. **Active Jobs** lists every backup job that is currently set up, with its status, target, schedule, and a per-status device count. This gives you a quick view of how the latest run is going across all targeted devices ![](https://uploads.developerhub.io/prod/97qW/gxapkn42y8401fiety3kf3wbpwv9x0ak8tp8stu2r7e2knpllws9ck15wsnfzvwn.png) When a job finishes a run, it moves automatically to the **History **tab. If the job is recurring (Hourly, Daily, Weekly, or Monthly), a new active job is created automatically to handle the next scheduled run 2. **History **tab records each completed run with its start and end time and the number of devices that ended in each status. Use it to audit past backups and confirm whether they succeeded ![](https://uploads.developerhub.io/prod/97qW/vz8py88u1jg0aa38kgnk1jwek5y0xzfhbbhxdd4spfpp4ja2lo7eretputq1qbti.png) |
| **Devices** | Lets you browse the backups that have been stored by device, as well as  the backup scope, destination, size, and the time of the last backup for each device ![](https://uploads.developerhub.io/prod/97qW/4wd7t0hw5iabpidwn0f4ewsa5szlur28ha9eg3qebuv7kpfymk84mxnoi4awm5fd.png) |
| **File Browser** |  Shows what has actually been stored by file, you can see the backup scope, destination, size, and the time of the last backup for each device ![](https://uploads.developerhub.io/prod/97qW/08qojd589wuc46f54fy4wfbhvwa1xso8slxxf44sex91bavnpblun634g9xzgjfx.png) |
| **Restore** | Create and manage restore jobs, including two separate tabs for MetaDefender Endpoint and MetaDefender Kiosk. The **Active Job** list shows restores that are scheduled or in progress, and the **History** tab records finished restores. ![](https://uploads.developerhub.io/prod/97qW/ea5wahvsj7xshs7bk1hgjwq9h5u7b123c8rfqwzn0bo7gvzu7zs1wb2nn1clcwpz.png) |
| **Reports** | Automated and on-demand report definitions (PDF/CSV) with scheduled stakeholder email delivery ![](https://uploads.developerhub.io/prod/97qW/2vawkyd6bk3k0f6a7bzjmyipee16yr55urrpctnyrqc8xw1xk7bipawgldb64g9k.png) |
| **Notifications** | ![](https://uploads.developerhub.io/prod/97qW/fa5l0r4k6obdayhz6636tu4kbh0695jbloxwgyrw3x1j1zyhniytw1edph6w0u77.png) |

---

[All pages in this documentation](https://www.opswat.com/docs/cm/llms.txt)
