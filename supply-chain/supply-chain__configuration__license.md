<!-- source: https://www.opswat.com/docs/supply-chain/configuration/license -->

# License

The license of your MetaDefender Software Supply Chain deployment is managed in **Settings** → **License**.

A license comes from one of two sources: you activate a license key, or an on-premise OPSWAT License Manager Service (OLMS) leases a volume license to the deployment. See [Volume licensing with OLMS](#volume-licensing-with-olms).

## Activating a license

When no license has been added yet, the License tab shows **No license added yet**. Click **Add License** to open the **Activate New License** dialog and choose one of the two activation methods:

- **Online Activation:** enter your **License Key** and click **Activate**. The deployment activates directly against the OPSWAT licensing service.
- **Offline Activation:** for air-gapped deployments - use your license key and deployment ID to generate and download a license file from the OPSWAT portal on a machine with internet access, then upload the license file in the dialog.

Activating a new license while one is already active replaces the current license.

## Active License

Once activated, the **Active License** card shows the details of your license: the deployment ID, the product ID and name, the expiration date, the masked activation key, and the maximum number of developers covered:

![](https://uploads.developerhub.io/prod/jdK6/rna629idadxskj8lgju0zkdi4z27ydz2eeksnh5o81s6b10q39yob68jh3yf8rmy.png)

Use **Deactivate** to release the license from this deployment - for example before moving it to another instance. You will be asked to confirm the deactivation.

## Volume licensing with OLMS

With volume licensing, an on-premise OPSWAT License Manager Service (OLMS) holds the license key and leases a license to each MetaDefender Software Supply Chain deployment. You do not activate a key or upload a license file. OLMS can run in an air-gapped network.

Before you begin, make sure you have:

- An OLMS server with a MetaDefender Software Supply Chain volume key activated on it.
- A rule in OLMS that covers MetaDefender Software Supply Chain.
- A token from the OLMS console. Use the token value from the **View token** action, not the Token ID in the list.
- Network access from the MetaDefender Software Supply Chain host to the OLMS socket port.

To connect the deployment to OLMS, set the `OLMS_*` values described in [Custom Configuration](https://www.opswat.com/docs/supply-chain/configuration/custom-configuration#olms-volume-licensing). At start-up, the deployment registers with OLMS and applies the leased license.

### License page in OLMS mode

- **Licensing Mode:** **OLMS** when the license comes from OLMS, **Key activation** otherwise.
- **OLMS Connection:** the last state the licensing service observed: **Connecting**, **Connected**, **Disconnected**, **Retrying**, **Registration failed**, **Token rejected** or **Not configured**.
- **Test Connection:** checks the connection to OLMS now. **Connected to OLMS** means that OLMS answered and the deployment is registered. Otherwise the result shows the connection state or **OLMS did not answer**.

![](https://uploads.developerhub.io/prod/jdK6/36q1lhy7m3tdrf2t4k6896wey2uij8sjxhow6uq4yvtsbln84l53y2a1t5j25152.png)

When the connection fails, the state and the test result show the reason, for example **Registration failed** after a wrong token.

![](https://uploads.developerhub.io/prod/jdK6/zri5lkpio87ewh1yv67ivv6i2hamhflotldoazsecnyl3o9gv7ow8qev67j6yru9.png)

Until OLMS grants the license, the page shows **Waiting for a license from OLMS**.

### How the lease behaves

- **OLMS restart:** the deployment registers again by itself and applies the license again. No restart of MetaDefender Software Supply Chain is necessary.
- **OLMS unreachable:** the license stays valid for the offline time set in the OLMS license (for example, 10 minutes). After that, licensed actions stop until OLMS answers again.
- **Revoke in OLMS:** when you delete the deployment ID in the OLMS console, licensed actions stop at once. To get a license again, restart the platform container.
- **OLMS settings removed:** a license leased from OLMS is no longer valid. Activate a license key, or set the OLMS values again.

You can still use **Add License** in OLMS mode. A manually activated license is replaced by the next license from OLMS.

> **Deactivate in OLMS mode**
>
> **Deactivate** gives the seat back to OLMS. The deployment does not get a license from OLMS again until you restart the platform container, which needs host access.

![](https://uploads.developerhub.io/prod/jdK6/9oziikpm7cujcchogr29o698owasm1ugd151lkrqwo43a4nj9rvvq1kzmp52lyed.png)

## License expiration

When the license expires or no active license is present, a banner is displayed and license-gated actions - such as creating jobs or adding users - are disabled with the message **This action is restricted due to license limitations**. Reactivate a valid license to restore full functionality.

---

[All pages in this documentation](https://www.opswat.com/docs/supply-chain/llms.txt)
