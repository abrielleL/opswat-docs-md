<!-- source: https://www.opswat.com/docs/fenddiode/notices/product-discontinuation-notice---fend-ce5-and-ce15 -->

# Product Discontinuation Notice - Fend CE5 and CE15

[View as Markdown](https://www.opswat.com/docs/fenddiode/notices/product-discontinuation-notice---fend-ce5-and-ce15.md) Ask ChatGPT about this page Ask Claude about this page Connect your AI tool

OPSWAT announces End-of-Sale and End-of-Life for the Fend CE5 and CE15 cellular data diodes. The last day to order the affected products is December 31, 2026. Customers with active service contracts will continue to receive service and support under the terms and conditions of customers' service contract until the expiration date of their contract or the affected product's end of life. Table 1 describes the end-of-sale milestones, definitions, and dates for the affected service

During support cycles, OPSWAT will provide fixes for reproducible and verifiable defects in End-of-Sale products when there is no workaround, and the defect is preventing the use of the products. Fixes will be provided in the next release of products after confirmation of the defect.

Table 1. End-of-Sale Milestones and Dates for the Fend CE5 and CE15 cellular data diodes

| Milestone | Definition | Date |
| --- | --- | --- |
| End-of-Sale Announcement Date | The date the document that announces the end-of-sale and end-of-life of a product is distributed to the general public. | 12/15/2026 |
| End-of-Sale Date | The last date to order the product through OPSWAT point-of-sale mechanisms. The product is no longer for sale after this date. | 12/31/2026 |
| End of Maintenance Releases Date | The last date that OPSWAT may release any final software maintenance releases or bug fixes. After this date, OPSWAT will no longer develop, repair, maintain, or test the product software. | 12/31/2027 |
| End-of-Life Date | The last date to receive applicable service and support for the product as entitled by active support service contracts or by warranty terms and conditions. After this date, all support services for the product are unavailable, and the product becomes obsolete. | 12/31/2027 |

## [Product Migration Options](/docs/fenddiode/notices/product-discontinuation-notice---fend-ce5-and-ce15#product-migration-options)

To maintain uninterrupted data diode operation, customers are encouraged to:

1. Upgrade your diodes to the latest firmware release (at leave v4.3.1), which allows the Fend CE diode OT protocol conversion feature to be used with any 3rd party MQTT broker or service.
2. Set the Fend CE data diode output to "Ethernet mode" for use with an external 3rd-party internet backhaul connection (satellite or cellular)
3. Set the output side protocol to MQTT for use with any external 3rd-party MQTT broker of your choice.

This [page](https://www.opswat.com/docs/fenddiode/deployment-examples/modbus-examples#example-3-diode-settings-for-modbus-tcp-client-to-mqtt-publisher) shows and example of how to set up a diode for Modbus to MQTT publisher for use with a 3rd-party broker.

**For More Information**

If you have any questions or concerns, please open a support case at [my.opswat.com](http://my.opswat.com/). We value your partnership and are here to assist you.

**Reference**

[OPSWAT End of Sale and End of Support policy](https://www.opswat.com/legal/terms-of-service/end-of-sale-and-end-of-life-policy-for-on-site-opswat-products)
