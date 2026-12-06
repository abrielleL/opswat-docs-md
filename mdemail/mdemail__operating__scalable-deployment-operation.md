<!-- source: https://www.opswat.com/docs/mdemail/operating/scalable-deployment-operation -->

# Scalable deployment operation

View as Markdown Ask ChatGPT about this page Ask Claude about this page Connect your AI tool
## [Overview](/docs/mdemail/operating/scalable-deployment-operation#overview)

## [The problem](/docs/mdemail/operating/scalable-deployment-operation#the-problem)

Each Email Gateway Security standalone instances have their own *database*. The database stores the information about configuration, email processing results and quarantine among others.

As a consequence, in standalone deployments, the exact instance that processed a particular email must be known, so that a certain email can be released from the quarantine, for example.

The separate email history databases are not synchronized.

## [Solution](/docs/mdemail/operating/scalable-deployment-operation#solution)

In a scalable deployment Email Gateway Security instances work on a shared database. The database runs either on one the instances

or as a separate database server

and the (other) instances connect to the shared database.

With this solution all instances see the same data. It is irrelevant, on which instance an email history or quarantine operation is performed, all instances will see the same.

Email Gateway Security instances must be installed appropriately so that a scalable deployment can be set up. For details about the scalable mode installation see [Installation/Scalable deployment](/docs/mdemail/installation/scalable-deployment).

### [Limitations](/docs/mdemail/operating/scalable-deployment-operation#limitations)

Eliminate single point of failure

The shared database can be a single point of failure in a scalable deployment. The solution is to set up a PostgreSQL database cluster that provides high availability for the database. For details see <https://www.postgresql.org/docs/18/high-availability.html>.

### [Upgrade of the shared database to PostgreSQL 18](/docs/mdemail/operating/scalable-deployment-operation#upgrade-of-the-shared-database-to-postgresql-18)

From release 6.4.4, Email Gateway Security uses PostgreSQL 18. An upgrade of Email Gateway Security does not upgrade the shared database. To upgrade it:

- Shared database on an Email Gateway Security instance: see [Upgrade the embedded database to PostgreSQL 18](/docs/mdemail/installation/upgrade-the-embedded-database-to-postgresql-18)
- Shared external database: see [Upgrade an external database to PostgreSQL 18](/docs/mdemail/installation/upgrade-an-external-database-to-postgresql-18)

## [Dashboard](/docs/mdemail/operating/scalable-deployment-operation#dashboard)

In a scalable deployment the **Dashboard** shows information about emails on all connected instances.

For **Dashboard** details see [Operating/Dashboard](/docs/mdemail/operating/dashboard).

## [Email History](/docs/mdemail/operating/scalable-deployment-operation#email-history)

In a scalable deployment the **Audit > Email History** shows emails from all connected instances by default.

In *Detailed* *view* the email history list also displays the instance that processed or is processing the email, or the instance that received the email (for emails in [Pending](/docs/mdemail/operating/email-history#processing-status-values) status).

For **Audit > Email History** details see [Operating/Email History](/docs/mdemail/operating/email-history).

## [Processing information](/docs/mdemail/operating/scalable-deployment-operation#processing-information)

The *Processing information* view shows the name of the actual instance where the particular email was processed.

Instance naming

For information about how to name instances see [Configuration/Scalable deployment related registry configuration](/docs/mdemail/configuration/scalable-deployment-related-registry-configuration).

## [Filtering](/docs/mdemail/operating/scalable-deployment-operation#filtering)

In a scalable deployment the **Audit > Email History** can be filtered for a particular instance, or multiple instances.

Example

To filter for emails processed by the actual instance only, select the name of this instance from the list of instances in the filter.

## [Quarantine](/docs/mdemail/operating/scalable-deployment-operation#quarantine)

**Quarantine** is a subset of email history. In a scalable deployment –similarly to **Audit > Email History**– quarantined items from all instances can be viewed and operated.

For **Quarantine** details see [Operating/Quarantine](/docs/mdemail/operating/quarantine).

Example

In a scalable deployment an email can be released from the quarantine even if it was quarantined by an other instance.

## [Operations](/docs/mdemail/operating/scalable-deployment-operation#operations)

Quarantine operations in a scalable deployment can be executed on emails irrelevant from on which instance the email was processed.

## [Filtering](/docs/mdemail/operating/scalable-deployment-operation#filtering)

In a scalable deployment the **Quarantine** can be filtered for a particular instance, or multiple instances similarly to **Audit > Email History**.

##
