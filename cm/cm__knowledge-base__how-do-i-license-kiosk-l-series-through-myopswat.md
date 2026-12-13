<!-- source: https://www.opswat.com/docs/cm/knowledge-base/how-do-i-license-kiosk-l-series-through-myopswat -->

# How do I license Kiosk L series through MyOpswat

Copy page[View as Markdown](https://www.opswat.com/docs/cm/knowledge-base/how-do-i-license-kiosk-l-series-through-myopswat.md) Summarize this page Ask ChatGPT about this page Ask Claude about this page Connect your AI tool

For AI agents: every page of this documentation is listed in [llms.txt](https://www.opswat.com/docs/cm/llms.txt), with a link to its markdown. This page is also available as [markdown](https://www.opswat.com/docs/cm/knowledge-base/how-do-i-license-kiosk-l-series-through-myopswat.md).

In order to license a managed Kiosk L series instance through our On-Prem OCM V10 instance the following steps are necessary:

- Navigate to the OCM console (OCM console\License\Kiosk L series tab)

- Type a  License key which has slot available for online mode or upload offline license file for offline mode(upload YML for offline environment)

You can add/update licenses two ways:

-Online Activation — Only requires the license key. Enter it on the License page, and OCM v10 validates it with the Activation Server, then pushes it to enrolled instances automatically via the heartbeat mechanism.

-Offline Activation — For air-gapped environments. You'll need to obtain a license file from the MyOPSWAT Portal and upload it.

**Support:**

If **Further Assistance** is required, please proceed to log a [support case or chat with one of our support engineers](https://my.opswat.com/support).
