<!-- source: https://www.opswat.com/docs/mdcore/container-deployment/upgrade-metadefender-core-version-on-k8s -->

# Upgrade/Deployment Strategy on K8S

View as Markdown Ask ChatGPT about this page Ask Claude about this page Connect your AI tool

For upgrading MetaDefender Core the container of the application contains the automation to upgrade the database schema and migrate the configuration data. The strategy that we would like to point out to use when upgrading it.

- Rolling Update ( Easy deployment where functionality test with new version is based on Kubernetes Probes )

Zero-downtime upgrades: when they apply

Every MetaDefender Core release migrates the database schema and data. In **shared database mode** (`MDCORE_DB_MODE=4`, a remote/shared PostgreSQL, the chart default) the data is migrated to a new database during the upgrade, and the pods running the previous version cannot work against it. In this mode the upgrade **is not zero-downtime**: plan a maintenance window and follow the [shared database upgrade](/docs/mdcore/container-deployment/upgrade-metadefender-core-version-on-k8s#shared-database-mode-maintenance-window) steps.

Zero-downtime Rolling Update is only expected for **non-persistence** and **standalone database** modes.

As indicated in [Deploying on K8S](/docs/mdcore/container-deployment/deployment-strategies-kubernetes) , the Kubernetes probes like Readiness and Liveness probes help the application to control the expected behavior when doing an upgrade. They avoid sending traffic to pods that are not ready, but they cannot avoid the downtime caused by the database migration in shared database mode.

## [Rolling Update Strategy](/docs/mdcore/container-deployment/upgrade-metadefender-core-version-on-k8s#rolling-update-strategy)

When using the Rolling Update strategy provided by Kubernetes technology, these are the main points to consider

- Traffic wont be sent to new pods until readiness probe is successful
- Old version pods won’t be terminated until new version pods are ready to serve traffic
- Rolling Update is the default strategy for deployment (the chart default is `RollingUpdate` with `maxSurge: 0`)

### [Shared database mode (maintenance window)](/docs/mdcore/container-deployment/upgrade-metadefender-core-version-on-k8s#shared-database-mode-maintenance-window)

When MetaDefender Core uses a shared database, stop the running pods before migrating:

1. Take a backup of the PostgreSQL database (for example `pg_dump -Fc`) and of the persistent storage volume if used. Note the current Helm revision with `helm history <release> -n <namespace>`.
2. Scale MetaDefender Core to 0 (if KEDA is enabled, disable it or pause the ScaledObject first):

BashCopykubectl scale deployment md-core -n <namespace> --replicas=0

3. Run the upgrade (see *Step by step using helm* below) with `UPGRADE_DB=true`. With Core image **5.23.0 or later** the chart adds an `upgrade-db` initContainer (`MDCORE_RUN_MODE=upgrade-only`) that performs the migration and exits, and sets `UPGRADE_DB_SKIP=true` on the main container. Follow the progress with:

BashCopykubectl logs -f deploy/md-core -n <namespace> -c upgrade-db

4. When the pod is ready, scale back to the desired replicas, re-enable KEDA if used, and set `UPGRADE_DB` back to `"false"`.

The downtime is the time from the scale down until the new pod is ready. It depends mainly on the database size and on whether **MIGRATE_HISTORY** is enabled.

### [How to upgrade using Rolling Update](/docs/mdcore/container-deployment/upgrade-metadefender-core-version-on-k8s#how-to-upgrade-using-rolling-update)

#### [Decide what data to migrate from version to version](/docs/mdcore/container-deployment/upgrade-metadefender-core-version-on-k8s#decide-what-data-to-migrate-from-version-to-version)

When upgrading from one version to another, MetaDefender Core will create a new database migrating different data depending on what is indicated during the process. It can be migrated only configuration data or configuration data + processing history data.

- Configuration data:

  - Workflow
  - Health check
  - User Management
- Processing History Data

  - Scan results of previous scanned files

#### [Pre-steps when migrating Processing History Data](/docs/mdcore/container-deployment/upgrade-metadefender-core-version-on-k8s#pre-steps-when-migrating-processing-history-data)

**Feature available starting from version 5.10.1**

As the processing history data is the heaviest part of the data stored and is not always needed to be migrated, OPSWAT offers a way to only migrate the configuration data and save the time that it takes to migrate that sometimes can be high depending on the size of the processing history data.

There is a limitation when migrating the processing history, it is that is needed to stop the current pods running as we need to terminate all the connections to the database to migrate.

Following pre-steps are needed to follow when migrating the processing history

Pre-steps

- Must disable health check liveness probe in the helm chart before run with **MIGRATE_HISTORY** (Depending on the size of the database it can take a while to migrate all the data)
- Check that there is enough space in the database server before starting the migration
- Needed to stop MetaDefender Core pods
#### [Configure Rolling Update Strategy](/docs/mdcore/container-deployment/upgrade-metadefender-core-version-on-k8s#configure-rolling-update-strategy)

When using the Rolling Update strategy, there are two more options that let you fine-tune the update process:

- **maxSurge:** The number of pods that can be created above the desired amount of pods during an update
- **maxUnavailable:** The number of pods that can be unavailable during the update process

Both maxSurge and maxUnavailable can be specified as either an integer (e.g. 2) or a percentage (e.g. 50%), and they cannot both be zero.

To change this you need to edit the deployment strategy.

YamlCopycore_components:
md-core:
strategy:
type: RollingUpdate
rollingUpdate:
maxSurge: 0
maxUnavailable: 1

When the chart runs MetaDefender Core as a StatefulSet (`statefulset.enabled=true`) the strategy is set with `statefulset.updateStrategy.type` (default `RollingUpdate`). The same shared database considerations apply.

#### [Variables to use during an upgrade](/docs/mdcore/container-deployment/upgrade-metadefender-core-version-on-k8s#variables-to-use-during-an-upgrade)

1. **MDCORE_UPGRADE_FROM_DB_NAME**: old database name to migrate from (1st installation metadefender_core, concurrent installations **metadefender_core_<version>**, for example metadefender_core_5_17_0)
2. **UPGRADE_DB**: To indicate if we want to enable the DB upgrade to the new version. It will create a new database with database name metadefender_core_<new_version>. With `MDCORE_DB_MODE=4` and Core 5.23.0+ the upgrade runs in the `upgrade-db` initContainer.
3. **MIGRATE_HISTORY**: To migrate processing history. Follow Pre-steps

#### [Step by step using kubectl](/docs/mdcore/container-deployment/upgrade-metadefender-core-version-on-k8s#step-by-step-using-kubectl)

- Set Up the environment variables for the pod to know what data will be needed to migrate

  - For MIGRATE_HISTORY please see pre-steps above and decide if it is really needed or not

BashCopykubectl patch configmap mdcore-env -n <namespace> \
--type merge \
-p '{
"data": {
"MDCORE_UPGRADE_FROM_DB_NAME": "<CURRENT_DB_NAME>",
"UPGRADE_DB": "true",
"MIGRATE_HISTORY": "false"
}
}'

- Set new image version on the MetaDefender Core deployment

BashCopykubectl set image -n <namespace> deployments/md-core md-core=opswat/metadefendercore-debian:<NEW_IMAGE_TAG>
#### [Step by step using helm](/docs/mdcore/container-deployment/upgrade-metadefender-core-version-on-k8s#step-by-step-using-helm)

- Review your values file against the new chart (`helm show values mdcore/`). Changes to be aware of:

  - `core_ingress.enabled` and `core_route.enabled` were removed. Use `exposure.mode` (`ingress`, `route`, `gateway` or `none`) instead.
  - If your values override the `check-db-ready` initContainer image (for example OpenShift), update its tag to the new version too.
  - A running release cannot switch between Deployment and StatefulSet (`statefulset.enabled`) in place.
- Set new image version in values.yaml helm file

  - For MIGRATE_HISTORY please see pre-steps above and decide if it is really needed or not

values.yamlCopyenv:
MDCORE_UPGRADE_FROM_DB_NAME: <CURRENT_DB_NAME>
UPGRADE_DB: "true"
MIGRATE_HISTORY: <true/false> ## Change to true to migrate processing history. It will delay the upgrade depending on the database size. Needed to follow Pre-steps
core_components:
md-core:
image: opswat/metadefendercore-debian:<NEW_IMAGE_TAG>

- Run helm upgrade command with the environment variables desired if not indicated in values.yaml file when first deployment

BashCopyhelm upgrade mdcore mdcore/ --namespace <Namespace> -f <Additional_yaml_file> \
--set exposure.mode=<ingress|route|gateway|none> \
--set mdcore_license_key=<MDCORE_LICENSE_KEY> \
--set deploy_with_core_db=<boolean_k8s_db_running_pod> \
--set core_components.md-core.replicas=<replicas> \
--set mdcore_password=<mdcore_password> \
--set mdcore_user=<mdcore_user> \
--set db_user=<db_user> \
--set db_password=<db_password> \
--set MDCORE_DB_HOST=<db_host>
#### [Post-upgrade checks](/docs/mdcore/container-deployment/upgrade-metadefender-core-version-on-k8s#post-upgrade-checks)

- All pods are `Running` and `Ready` (`kubectl get pods -n <namespace>`).
- The health endpoint answers: `curl http://<core-service>:8008/readyz`.
- The MetaDefender Core version shown in the web interface is the new one.
- A test scan finishes successfully.

#### [Rollback](/docs/mdcore/container-deployment/upgrade-metadefender-core-version-on-k8s#rollback)

How to roll back depends on whether the database migration already ran.

The database migration cannot be reverted by Helm or kubectl

Once the migration has run, going back to the previous version requires restoring the database backup taken before the upgrade. Data created after the migration (scan history, configuration changes) is lost with the restore.

**Update failed before the migration started** (for example image pull error or the initContainer did not start):

BashCopykubectl rollout undo deployments/md-core -n <namespace>
# or, with Helm
helm rollback mdcore <REVISION> -n <namespace>

**Update failed or must be reverted after the migration ran:**

1. Scale MetaDefender Core to 0: `kubectl scale deployment md-core -n <namespace> --replicas=0`
2. Restore the PostgreSQL backup taken in the pre-steps (`pg_restore`).
3. Roll back the release so the old image and variables are applied: `helm rollback mdcore <REVISION> -n <namespace>`. If you manage values manually, revert `core_components.md-core.image`, set `env.UPGRADE_DB` to `"false"` and revert `MDCORE_UPGRADE_FROM_DB_NAME` and `MIGRATE_HISTORY`.
4. Scale back to the desired replicas and run the post-upgrade checks.

## [How to upgrade with API Export/Import Configuration (Old-Fashioned way)](/docs/mdcore/container-deployment/upgrade-metadefender-core-version-on-k8s#how-to-upgrade-with-api-exportimport-configuration-old-fashioned-way)

The steps needed to follow are:

**1.** **Export the current configuration,** like user management, worflows or settings configured. For it is needed to use the API endpoint [Export Configuration (New version)](https://docs.opswat.com/mdcore/metadefender-core#adminexportv2)

BashCopycurl --request GET \
--url 'http://localhost:8008/admin/export/v2' \
--header 'apikey: {apikey}' \
--header 'password: {password}' --output <filename>.zip

**2.** Adapt helm configuration to upgrade to the new image version

- In case of **controlling all the data from your values.yaml** file, be sure that the ***maxUnavailable*** and ***maxSurge*** attributes of the deployment strategy is adapted to your deployment use case and the ***image version*** is changed to the new one

YamlCopymd-core:
name: md-core
image: opswat/metadefendercore-debian:<new_core_version> #Change <new_core_version> with any tag in Docke Hub
#....
#....
#....
strategy: #Example for use case when having more than 1 pod running
type: RollingUpdate
rollingUpdate:
maxSurge: 0
maxUnavailable: 1BashCopyhelm upgrade mdcore mdcore/ -f <external_file_for_csp.yaml> \
--set env.UPGRADE_DB=true \
--set env.RETRY_UPGRADE=5

- In case of **controlling attributes from the helm install command,** be sure that the maxUnavailable and maxSurge attributes of the deployment strategy is adapted to your deployment use case and the image version is changed to the new one

BashCopyhelm upgrade mdcore mdcore/ -f <external_file_for_csp.yaml> \
--set exposure.mode=<ingress|route|gateway|none> \
--set mdcore_license_key=<MD_Core_Lincese_Key> \
--set deploy_with_core_db=<Postgres_Pod_Boolean> \
--set core_components.md-core.replicas=<Number_of_replicas_Core> \
--set db_user=<DB_USER> \
--set db_password=<DB_PWD> \
--set MDCORE_DB_HOST=<DB_HOST> \
--set core_components.md-core.image="opswat/metadefendercore-debian:<Image_Version_TAG>" \
--set core_components.md-core.strategy.rollingUpdate.maxUnavailable=1 \
--set core_components.md-core.strategy.rollingUpdate.maxSurge=0 \
--set env.UPGRADE_DB=true \
--set env.RETRY_UPGRADE=5

**3. Import the configuration exported in the step 1** For it is needed to use the API endpoint [Import Configuration (New version)](https://docs.opswat.com/mdcore/metadefender-core#adminimportv2) . See how to use it in the example below.

BashCopycurl --request POST \
--url 'http://localhost:8008/admin/import/v2' \
--header 'Content-Type: application/octet-stream' \
--header 'apikey: {apikey}' \
--header 'password: {password}' \
--data-binary '@<file_name>.zip'
