<!-- source: https://www.opswat.com/docs/supply-chain/configuration/cross-domain-transfer -->

# Cross Domain Transfer

**Cross Domain Transfer** is a feature that allows users to securely transfer data from a **Low Side** environment to a **High Side** environment using **MetaDefender Software Supply-Chain and optionally,** **Data Diodes**.

![](https://uploads.developerhub.io/prod/jdK6/w27e51g8iha1oqlscqml9eo9ovys0mpz0l7djftzouric44nn7gm3kj1dyu9w85i.png)

This feature is designed for environments where strict separation between networks is required while still allowing controlled data flow into a secure zone.

### **Who can configure Cross Domain Transfer**

Only a **Cross Domain Administrator** configures Cross Domain Transfer. A Cross Domain Administrator is an Administrator with the **Cross Domain Administrator** privilege. A holder turns the privilege on or off for an Administrator on the **Users** page.

| User | Settings > Cross Domain Transfer tab | Cross Domain Transfer page |
| ---- | ---- | ---- |
| **Cross Domain Administrator** | Visible. Can change the setup and the High-Side Receive Key. | Can add, edit and delete mappings and connections. |
| **Other users** | Hidden. | Read-only. Can view mappings, connections and the Activity Log. |

---

### **High Side Configuration**

The **High Side** environment is the secure destination where **scanned** source code or data is transferred after passing inspection.

This is typically the production or more restricted environment.

#### **High Side Setup**

- In your **High Side MDSSC Instance** -> Open **Settings**.
- Navigate to the **Cross Domain Transfer** tab.
- Select "**High Side**" to configure this as a High Side environment.
- Accept incoming transfers using the **toggle switch**.
- Configure your **Push Behavior** either via **pull request** or **direct push**.
- Next to **Pairing Secret**, click **Generate**. The secret is shown only once. Copy it now. You need it for the Low Side Setup.
  - After the secret is generated, the field shows it masked and the button changes to **Rotate**.
  - **Warning:** Rotating issues a new secret. Transfers from the current low side fail until you enter the new secret on the low side.
- Click on the "**Save**" button.
- Next to **High-Side Receive Key**, click **Create**. The key is shown only once. Copy it now. You need it for the Low Side Setup.

The import scan settings are set on each connection mapping, not here. See [Mapping the Transfer](#mapping-the-transfer).

![](https://uploads.developerhub.io/prod/jdK6/nhxmf1rugusf3wq0pfgz82y86xg6jj2hf4b0i4p97tbzzey74ve67umymz0yunkc.png)

#### **High-Side Receive Key**

The High-Side Receive Key is a dedicated API key for Cross Domain Transfer. The Low Side sends it with each transfer, together with the pairing secret.

- The key works only for Cross Domain Transfer. MDSSC rejects it for any other request.
- The High Side accepts transfers only with this key. A user's personal API key cannot send transfers.
- The key is shown once. After that, the setup shows only who created it and when.

| Action | Result |
| ---- | ---- |
| **Rotate** | Replaces the key at once. Transfers from the Low Side fail until you paste the new key there. |
| **Revoke** | Deletes the key at once. Transfers from the Low Side fail until you create a new key and paste it there. |
| Turn off **Accept Incoming Transfers** | Disables the High Side and deletes the key at once. While incoming transfers are off, the High Side refuses transfers and notifications. |
| Delete the user who created the key | Deletes the key. Create a new key and paste it on the Low Side. |
| The user who created the key changes their password | Deletes the key. The setup then shows that no key exists. Create a new key and paste it on the Low Side. |

To push code to the High Side, ensure your API tokens have write permissions. You may need to regenerate them if they were created with read-only access.

1. [Add A GitHub Service](https://www.opswat.com/docs/supply-chain/integrations/add-a-github-service)
2. [Add A GitLab Service](https://www.opswat.com/docs/supply-chain/integrations/add-a-gitlab-service)

---

### **Low Side Configuration**

The **Low Side** environment is where the source code or data resides before being scanned and transferred to the **High Side** (secure zone).

This is typically the development or less restricted environment.

#### **Low Side Setup**

- In your **Low Side MDSSC Instance** -> Open **Settings**.
- Navigate to the **Cross Domain Transfer** tab.
- Select "**Low Side**" to configure this as a Low Side environment.
- Enable transfers using the **toggle switch**.
- In **High-Side Address**, enter the address of the High Side instance or the **Data Diode**.
- In **High-Side Receive Key**, paste the key you created on the High Side. This field is required.
- Next to **Pairing Secret**, paste the secret you generated on the high side. This field is required.
- Click on the "**Save**" button.

> When the High-Side Receive Key is rotated, revoked or deleted on the High Side, paste the new key in **High-Side Receive Key** on the Low Side. Transfers fail until you do.

![](https://uploads.developerhub.io/prod/jdK6/2zuzxkkfy75f9zo9h6wbs0ed2mjkvqle5anl0n5yaxpimg25a85ded5hqta60zxh.png)

#### **Enable the transfer in the workflow**

After you configure both sides, enable the transfer in a workflow on the Low Side instance.

- Navigate to **Workflow** in the left sidebar and open or create a custom workflow.
- In the workflow diagram, click the **Promote to Secure Zone** node and turn it on.
- Click **Save Changes**.

The workflow's **Blocked File Definition** decides which files block the transfer. To change it, click **Edit Blocked File Definition**. For details, see [Workflows](https://www.opswat.com/docs/supply-chain/configuration/workflow-creation#promote-to-secure-zone).

After the scan completes, the Low Side sends the transfer to the High Side only when all files scan successfully and pass the workflow's **Blocked File Definition**.

![](https://uploads.developerhub.io/prod/jdK6/6m6ibgcx9tgeybrjpe2xzc40vtz4sua20bt3rrleyhuw2xtgdxxhxv6erufpugoa.png)

---

### **Supported Services**

The following cross-domain transfer routes are supported:

#### Source code

| Source | Destination |
| ---- | ---- |
| ![](https://cdn.simpleicons.org/gitlab) GitLab | ![](https://cdn.simpleicons.org/gitlab) GitLab |
| ![](https://cdn.simpleicons.org/gitlab) GitLab | ![](https://cdn.simpleicons.org/github) GitHub |
| ![](https://cdn.simpleicons.org/github) GitHub | ![](https://cdn.simpleicons.org/gitlab) GitLab |
| ![](https://cdn.simpleicons.org/github) GitHub | ![](https://cdn.simpleicons.org/github) GitHub |

#### Git LFS objects

| Source | Destination |
| ---- | ---- |
| ![](https://cdn.simpleicons.org/github) GitHub LFS | ![](https://cdn.simpleicons.org/github) GitHub LFS |
| ![](https://cdn.simpleicons.org/sonatype) Nexus LFS | ![](https://cdn.simpleicons.org/sonatype) Nexus LFS |

#### Containers

| Source | Destination |
| ---- | ---- |
|  Amazon ECR | ![](https://cdn.simpleicons.org/harbor) Harbor |
| ![](https://cdn.simpleicons.org/harbor) Harbor |  Amazon ECR |
| ![](https://cdn.simpleicons.org/sonatype) Nexus Containers | ![](https://cdn.simpleicons.org/sonatype) Nexus Containers |

#### Binaries

| Source | Destination |
| ---- | ---- |
| ![](https://cdn.simpleicons.org/jfrog) JFrog Binary | ![](https://cdn.simpleicons.org/jfrog) JFrog Binary |
| ![](https://cdn.simpleicons.org/jfrog) JFrog Binary | ![](https://cdn.simpleicons.org/sonatype) Nexus Binary |
| ![](https://cdn.simpleicons.org/sonatype) Nexus Binary | ![](https://cdn.simpleicons.org/jfrog) JFrog Binary |
| ![](https://cdn.simpleicons.org/sonatype) Nexus Binary | ![](https://cdn.simpleicons.org/sonatype) Nexus Binary |

---

### Operating

Once both MDSSC instances are individually set up, you will need to link the connections for which you want cross-domain transfers.

#### **Mapping the Transfer**

1. On the **Low Side**, navigate to **Cross Domain Transfer** > **Connections** and add a connection. Give it a label. The label routes the transfer to the correct High Side target.
2. On the **High Side**, navigate to **Cross Domain Transfer** > **Connection Mapping** and click **Add Mapping**.
3. Fill in the fields:
   - **High-Side Connection**: the local connection that receives the transfer. Required.
   - **Low-Side Connection Label**: the label of the Low Side connection. Required. You can set it only when you add the mapping.
   - **Scan Before Import**: scans each incoming transfer before it is imported. On by default.
   - **Workflow**: the workflow for the import scan. It appears only when **Scan Before Import** is on. The default is the **Default Workflow**.
4. Click **Save**.

To change the import scan settings later, open the mapping and click **Edit Mapping**.

> **Push directly requires Scan Before Import**
>
> When **Push Behavior** is **Push directly**, every mapping must have **Scan Before Import** on. The High Side refuses to save a mapping with scanning off. It also refuses to switch to **Push directly** while such a mapping exists.

![](https://uploads.developerhub.io/prod/jdK6/cwnls891j9p2zd7krfuvroyhy7lfcq72s6f3bdorr5oet1edgqvlsqdl7aturlb3.png)

![](https://uploads.developerhub.io/prod/jdK6/3x9sjoc6ci0lw3dv3n74xeskcl8yjuvaujodmaijnomakotqkioq6ggwoeojfjcu.png)

#### Import scan on High Side

When **Scan Before Import** is on, the High Side scans each transfer with the mapping's workflow before it imports it. The High Side imports the transfer when all files scan successfully and pass the workflow's **Blocked File Definition**. Infected files always block the import.

The High Side starts the import scan itself. The import scan does not need a user's personal API key.

If the High Side does not import a transfer, the **Activity Log** shows that the scan blocked it. Click **View Scan** to see the file results.

If the workflow has **Hash Scanning** on, the High Side does not scan again the files it already scanned within **Days Before Rescan**. This makes repeated imports faster.

#### Transferring Git LFS objects

A GitHub repository that uses Git LFS stores only small pointer files in Git. The files themselves are LFS objects on an LFS server. Cross Domain Transfer can transfer the LFS objects together with their pointers, from a GitHub LFS or Nexus LFS server on the Low Side to an LFS server of the same type on the High Side. For the Git LFS connections, see [Git LFS](https://www.opswat.com/docs/supply-chain/integrations/git-lfs).

To transfer the LFS objects:

1. On the **Low Side**, add the GitHub connection and its Git LFS connections in **Cross Domain Transfer** > **Connections**.
2. On the **High Side**, map each Low Side Git LFS connection to a High Side Git LFS connection of the same server type. Only a Nexus LFS or GitHub LFS connection can be mapped.
3. On the **Low Side**, open the workflow, click the **Promote to Secure Zone** node and turn on **Copy Git LFS Objects**.
4. Click **Save Changes**.

![](https://uploads.developerhub.io/prod/jdK6/u2fve10fnr0kmjzkiufg0i76v2eb98uoi7w8kektkrdzizixzr5ntf850x72b0ca.png)

When **Copy Git LFS Objects** is off, only the pointer files transfer.

When it is on, a scan of a GitHub repository starts one more transfer for each Git LFS connection that the repository uses:

- The repository transfer and each LFS transfer have their own scan, verdict and **Activity Log** row.
- The High Side scans each LFS object as a normal file and stores it on its own LFS server.
- An infected LFS object blocks only its LFS transfer. The repository transfer can still complete. The High Side repository then has the pointer files, but not the blocked LFS objects.
- If a Git LFS connection that the repository uses is not added in **Cross Domain Transfer** > **Connections** on the Low Side, the scan fails at start and nothing transfers.
- If the Low Side cannot download the LFS objects, for example because of wrong credentials, the LFS transfer fails. The error names the LFS server.

![](https://uploads.developerhub.io/prod/jdK6/5rja2wjqfsfzhsh6mlv6zr7b24jzrdvgkghaa5i39p6fooabog5bmelg7zg3g48l.png)

![](https://uploads.developerhub.io/prod/jdK6/bxwwv3e4zchnkvium0i6ocb9fmxxzra7zdkggp6owvmcepcuvnabxpxx07j63z8m.png)

A job that you start on a Git LFS connection with a Cross Domain Transfer workflow also transfers its LFS objects, through the mapping of that Git LFS connection.

#### **Triggering & Monitoring**

Once the feature is configured:

1. Start a scan on the Low Side with the workflow that has **Promote to Secure Zone** on.
2. Use the **Activity Log** on both the Low Side and High Side to monitor the transfer in real time.
3. If the transfer completes successfully, your code will now be available on the High Side.

> The Activity Log uses a real-time connection. Behind a TLS-terminating load balancer, it needs [ALLOWED_ORIGINS](https://www.opswat.com/docs/supply-chain/configuration/custom-configuration#allowed-origins).

![](https://uploads.developerhub.io/prod/jdK6/gfoykthc17waglxr04t2zbhb0ql4tjdvtbxwoknhyr5eumylovlf7tbczbz2kwwy.png)

#### **Concurrent changes and replayed notifications**

- The High Side applies one change at a time to the setup, the High-Side Receive Key and the mappings. The Low Side applies one change at a time to its setup. If two users save a change at the same time, MDSSC rejects one of them. Save it again.
- The High Side rejects a transfer notification that it already received.

---

### Recommended Optical Diode Setup

1. Enter on the **NetWall Blue Server**, go to Streams and create a new HTTP one:

![](https://uploads.developerhub.io/prod/jdK6/u9mzd9iiftzzs6fd74kfbdugrblnbnm98by004e3i5ok28yds1uncakljs657gz0.png)

2. Complete with the following settings:

![](https://uploads.developerhub.io/prod/jdK6/rgnvrd56r4uprqn2volx9501cpa8595kavz3fizlk5ihys18ptnk6khirwlc46jk.png)

3. Click on **Submit**

![](https://uploads.developerhub.io/prod/jdK6/n8ft6jwrk1qcqpk8xa26g0dy97k3syxvdabtinc8vx4csn0gnto8gb52jvjacdcf.png)

Afterwards, go to **Redwall Server** and repeat the procedure as following:

1. Add a new HTTP Stream:

![](https://uploads.developerhub.io/prod/jdK6/n699mnthzefj8kxbvbb8ut3y7zk4noj5bd5vzdg9cpgtmwrbfb43b3epqzai7y5p.png)

2. Complete with the following settings:

![](https://uploads.developerhub.io/prod/jdK6/gf392pll805a3znhop0ub7hxx7ed99t89ocfwbqclo1h0cd6zwdm9gco2b8vrkfx.png)

3. Click on submit:

![](https://uploads.developerhub.io/prod/jdK6/smfo88ozgz7ks2yo7buatzpvv0124kwc4e6rm1epz80jyvyx3wvdbyyp6funm08f.png)

---

[All pages in this documentation](https://www.opswat.com/docs/supply-chain/llms.txt)
