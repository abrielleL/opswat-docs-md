<!-- source: https://www.opswat.com/docs/cm/patch-management/monitor-deployment -->

# Monitor Deployment

Copy page[View as Markdown](https://www.opswat.com/docs/cm/patch-management/monitor-deployment.md) Summarize this page Ask ChatGPT about this page Ask Claude about this page Connect your AI tool

For AI agents: every page of this documentation is listed in [llms.txt](https://www.opswat.com/docs/cm/llms.txt), with a link to its markdown. This page is also available as [markdown](https://www.opswat.com/docs/cm/patch-management/monitor-deployment.md).

The **Jobs** page is the central place to monitor and manage all patch deployments across your environment, including On-Demand, Policy, and Ring deployments for both OS patches and application updates.

In the left navigation, select **Patch Management > Jobs**.

## [**Find What You Need**](/docs/cm/patch-management/monitor-deployment#find-what-you-need)

| Goal | Details |
| --- | --- |
| Open the right deployment tabs | Deployments are organized into three tabs:   1. **Running**: Deployments currently in progress 2. **Schedule**: Deployments scheduled to run in the future 3. **History**: Completed deployments |
| Identify deployment type and patch type | Look for the badges and label associated with each deployment to identify their deployment type and patch type |
| Narrow the list to specific deployment or patch types | Open the Filter panel and filter by available criteria. Multiple filters can be combined |

### [Actions](/docs/cm/patch-management/monitor-deployment#actions)

Select the three-dot menu next to the deployment and choose an action.

| Actions | What It Does |
| --- | --- |
| Stop | Stops a deployment that is currently running |
| Clone & Delete *(only for deployments that have not started)* | Creates a copy of a deployment or removes a deployment before it starts |
| Skip *(only for Policy deployment)* | Skips the next scheduled occurrence      Note *Skipping a policy occurrence affects only the next scheduled run. Future runs remain unchanged.* |
| Start *(only for ring deployments configured One Time — Manual Start schedule)* | Starts a deployment manually |
| Create Deployment | Start a new on-demand or ring deployment right from this page |

## [Monitor Deployments](/docs/cm/patch-management/monitor-deployment#monitor-deployments)

Select a deployment to open its details page.

The deployment details page includes the following sections:

| Section/Tab | Details |
| --- | --- |
| Summary | Overall deployment status |
| By Patch | Track patch-level status (OS) |
| By Application | Track application-level status |
| By Device | Track device-level status |
| Log | A complete, timestamped audit trail of deployment activity |
| Ring Tabs (only available for ring deployments) | See total progress and deployment health across every ring or results for an individual ring |
| Scripts | Track pre- and post-script execution status across target devices and download attached script files  Refer to [Deployment Scripts](/docs/cm/patch-management/deployment-scripts) for details |

### [Patching Status](/docs/cm/patch-management/monitor-deployment#patching-status)

Note Patching statuses may change even after a deployment is complete to ensure the latest information is captured.

- **In Progress**: Patch is being installed
- **Installed**: Patch successfully installed
- **Not Applicable**: The patch was not required by the target device
- **Pending Reboot**: Installation is staged; requires a system restart to finalize
- **Not Installed**: The patch was skipped because the deployment window closed before the device could install it
- **Failed**: Installation attempt was unsuccessful

### [Device Status](/docs/cm/patch-management/monitor-deployment#device-status)

Note Device statuses may change even after a deployment is complete to ensure the latest information is captured.

- **In Progress**: The device is executing the deployment
- **Completed**: All assigned patches are successfully installed, or were not required on the targeted device
- **Install Failed**: All attempted patch installations on targeted device failed
- **Incompleted**: Patching job has been initiated on targeted device, but the device did not report its final execution results back to My OPSWAT Central Management
- **Partially Installed**: Some patches are installed
- **Pending Reboot**: At least one patch on targeted device requires a restart
- **Unreachable**: The device was offline or unavailable during the deployment window

## [Review Deployment History](/docs/cm/patch-management/monitor-deployment#review-deployment-history)

Open the **History** tab to review completed deployments.

You can:

- Use Search to find a specific job by name
- Use Filter panel to filter by Type (On-Demand, Policy, or Ring) and Patch Type (OS or Application)
- Select a deployment to view its full details
- Select the download icon for its execution report

## [Related Resources](/docs/cm/patch-management/monitor-deployment#related-resources)

- [Missing Patches:](/docs/cm/patch-management/manage-missing-patches) Find and act on missing patches and outdated application across your environment
- [Patch Dashboard](/docs/cm/patch-management/patch-dashboard): Get a single-pane view of your environment's patch posture
- [Custom Patch Reports](/docs/cm/patch-management/custom-patch-reports): Configure point-in-time patch reports
