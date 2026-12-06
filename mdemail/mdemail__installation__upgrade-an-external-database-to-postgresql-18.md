<!-- source: https://www.opswat.com/docs/mdemail/installation/upgrade-an-external-database-to-postgresql-18 -->

# Upgrade an external database to PostgreSQL 18

View as Markdown Ask ChatGPT about this page Ask Claude about this page Connect your AI tool

From release 6.4.4, Email Gateway Security supports PostgreSQL 18 as an external database. An upgrade of Email Gateway Security does not change the external database server. Systems that were upgraded from an earlier release continue to operate on their PostgreSQL 14 server. The database administrator should upgrade this server to PostgreSQL 18 in a maintenance window. For the supported PostgreSQL versions, see [Prerequisites](/docs/mdemail/installation/prerequisites#3rd-party-frameworks-or-components).

Embedded database

This page is only for an external database server. For the embedded database, see [Upgrade the embedded database to PostgreSQL 18](/docs/mdemail/installation/upgrade-the-embedded-database-to-postgresql-18).

## [Overview](/docs/mdemail/installation/upgrade-an-external-database-to-postgresql-18#overview)

### [Supported versions](/docs/mdemail/installation/upgrade-an-external-database-to-postgresql-18#supported-versions)

- Email Gateway Security 6.4.4 supports the PostgreSQL major version 18, minor release 18.4 or later
- On systems that were upgraded from an earlier release, Email Gateway Security still works with the major version 14 until the database server is upgraded. But PostgreSQL 14 is not supported, because it has no vendor support any more
- PostgreSQL 15, 16 and 17 are not supported
- A later release of Email Gateway Security will not operate on PostgreSQL 14

### [Who needs the upgrade](/docs/mdemail/installation/upgrade-an-external-database-to-postgresql-18#who-needs-the-upgrade)

Systems with an external database server that still runs PostgreSQL 14. These signs show it:

- The management console shows the *Database server upgrade required* notification. You cannot dismiss it
- The **About product** dialog shows a 14.x release in the *PostgreSQL Version* row. To open the dialog, click the user icon in the upper right corner of the management console, then click *About product*
- During the upgrade of Email Gateway Security from a 6.x release, the installer shows a notification about the database version in a message box after you click *Install*. For details see [Installation](/docs/mdemail/installation/installation)

### [Who does the upgrade](/docs/mdemail/installation/upgrade-an-external-database-to-postgresql-18#who-does-the-upgrade)

The database administrator of your organization upgrades the database server. Email Gateway Security does not upgrade an external database server. The `Upgrade-EmbeddedDatabase.ps1` script is only for the embedded database, and it refuses to run on a system with an external database.

## [Before you start](/docs/mdemail/installation/upgrade-an-external-database-to-postgresql-18#before-you-start)

1. Upgrade all Email Gateway Security instances that use the database to release 6.4.4 or later. Release 6.4.4 is the first release that supports PostgreSQL 18. OPSWAT cannot guarantee that earlier releases work with it. For details see [Installation](/docs/mdemail/installation/installation). If the upgrade stops with *Access is denied*, see *Troubleshooting* below
2. Plan a maintenance window. While the database server is not available, Email Gateway Security cannot process emails
3. Make a full backup of the database server
4. We recommend that you stop the Email Gateway Security services on all instances that use the database. If you do not stop them, they cannot use the database during the upgrade. For details see [Scalable deployment operation](/docs/mdemail/operating/scalable-deployment-operation)

## [Upgrade methods](/docs/mdemail/installation/upgrade-an-external-database-to-postgresql-18#upgrade-methods)

Use one of the methods that the PostgreSQL documentation describes. For an overview, see [Upgrading a PostgreSQL Cluster](https://www.postgresql.org/docs/18/upgrading.html).

- [pg_upgrade](https://www.postgresql.org/docs/18/pgupgrade.html): converts the existing database cluster to the new major version. This is usually the fastest method
- Dump and restore: [pg_dumpall](https://www.postgresql.org/docs/18/app-pg-dumpall.html), [pg_dump](https://www.postgresql.org/docs/18/app-pgdump.html) and [pg_restore](https://www.postgresql.org/docs/18/app-pgrestore.html). Use the programs of PostgreSQL 18 to make the dump
- [Logical replication](https://www.postgresql.org/docs/18/logical-replication.html): copies the data to a running PostgreSQL 18 server. This method needs more preparation, but the downtime is short

## [Notes for Email Gateway Security](/docs/mdemail/installation/upgrade-an-external-database-to-postgresql-18#notes-for-email-gateway-security)

- **Address:** keep the host name and the port of the database server. Email Gateway Security uses the values that you gave at the installation, and an upgrade of Email Gateway Security does not ask for them again
- **Database user:** Email Gateway Security connects with the same database user and password as before. With dump and restore or with logical replication, copy the roles first, for example with `pg_dumpall --globals-only`
- **pg_trgm:** the new server must have the *pg_trgm* extension. On a new database, a superuser must create it before Email Gateway Security starts: `CREATE EXTENSION pg_trgm WITH SCHEMA pg_catalog;` For details see [pg_trgm](https://www.postgresql.org/docs/18/pgtrgm.html)
- **pgcrypto:** Email Gateway Security 6.4.4 does not need the *pgcrypto* extension any more. A database from an earlier release can still contain it. Then the new server must also have it for pg_upgrade and for a restore. The standard PostgreSQL packages contain it
- **Statistics:** after a restore or after logical replication, run [ANALYZE](https://www.postgresql.org/docs/18/sql-analyze.html) on the Email Gateway Security database

## [After the upgrade](/docs/mdemail/installation/upgrade-an-external-database-to-postgresql-18#after-the-upgrade)

1. Start the Email Gateway Security services on all instances, if you stopped them
2. Check that all instances connect to the database and that emails are processed, for example on the **Email History** page
3. Check that the *Database server upgrade required* notification is gone. The **About product** dialog shows the PostgreSQL 18 minor release, for example 18.7

## [Troubleshooting](/docs/mdemail/installation/upgrade-an-external-database-to-postgresql-18#troubleshooting)

### [The upgrade of Email Gateway Security stops with "Access is denied"](/docs/mdemail/installation/upgrade-an-external-database-to-postgresql-18#the-upgrade-of-email-gateway-security-stops-with-access-is-denied)

**Symptom:** you upgrade an Email Gateway Security system with an external database from an earlier 6.x release. After you click *Install*, the installer shows this message and stops:

*The installer cannot connect to the database server* `<host>:<port>` *to read its version. The installation stopped, and no change was made. Make sure that the database server operates and that the connection settings are correct. Details: Access is denied*

**Cause:** before it changes anything, the installer reads the version of the database server. For this, it starts its own copy of `psql.exe` from a temporary folder, `C:\Windows\Installer\MSI<number>.tmp-\`. The attack surface reduction (ASR) rule *Use advanced protection against ransomware* of Microsoft Defender can block this program. Then Windows refuses to start it, and the installer reports *Access is denied*. The connection settings and the password of the database are not the cause.

**How to check it:**

- In **Windows Security** > **Protection history**, look for an entry *Risky action blocked* with these details: *Blocked by: Attack surface reduction*, *Rule: Use advanced protection against ransomware*, and the affected item `C:\Windows\Installer\MSI<number>.tmp-\psql.exe`
- In a verbose log of the installer, the error is `System.ComponentModel.Win32Exception (0x80004005): Access is denied` at `System.Diagnostics.Process.StartWithCreateProcess`. To write such a log, start the installer from an administrator command prompt: `msiexec /i "<path of the .msi file>" /l*v "C:\Temp\egs-upgrade.log"`

**What to do:**

1. Ask the administrator of Microsoft Defender in your organization to set the rule *Use advanced protection against ransomware* to *Audit* mode on this server for the time of the upgrade, or to add an exclusion for the `psql.exe` that the installer starts. The name of the temporary folder changes with each run of the installer. If the protection history says *Your administrator has blocked this action*, the rule comes from a central policy, and you cannot change it on the server
2. Run the installer again. The stopped attempt did not change the installed system
3. After the upgrade, ask the administrator to set the rule back to its earlier mode, or to remove the exclusion
