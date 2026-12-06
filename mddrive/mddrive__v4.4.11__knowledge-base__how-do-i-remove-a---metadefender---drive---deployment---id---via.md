<!-- source: https://www.opswat.com/docs/mddrive/v4.4.11/knowledge-base/how-do-i-remove-a---metadefender---drive---deployment---id---via -->

# How do I remove a MetaDefender Drive Deployment id via API calls from an activation key (clear up a license slot)?

View as Markdown Ask ChatGPT about this page Ask Claude about this page Connect your AI tool

**Check Your Version:**

This article applies to all *MetaDefender Drive Deployments*.

**Please Note:**

To deactivate (remove it from the Activation key) your *MetaDefender Drive Deployment* via API calls, you will need the following variables:

1. Obtain your valid **License/Activation Key**.

2. Obtain your **Deployment ID**.

Apply the following API call, as illustrated in the screenshot below:

**curl -X GET** [**https://activation.dl.opswat.com/deactivation?key=<activation-key>&deployment=<deployment**](https://activation.dl.opswat.com/deactivation?key=<activation-key>&deployment=<deployment) **unique-ID>**

Make sure you have the correct parameters set for the API call as highlighted in the image from below.

- Once the API call is done and you get the “200” response you should be able to use the license slot you cleared with the API call to activate a different deployment if needed.

**Support:**

If you have any difficulty**Activating or Deactivating a *MetaDefender Drive* Deployment Via API Calls, please follow these instructions on**[**How To Create a Support Package**](https://docs.opswat.com/mdmft/troubleshooting), before logging a [Support Ticket](https://www.opswat.com/support) with the OPSWAT team.
