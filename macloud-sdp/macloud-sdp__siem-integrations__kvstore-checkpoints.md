<!-- source: https://www.opswat.com/docs/macloud-sdp/siem-integrations/kvstore-checkpoints -->

# KVStore Checkpoints

Copy page[View as Markdown](https://www.opswat.com/docs/cm/integrations/kvstore-checkpoints.md) Summarize this page Ask ChatGPT about this page Ask Claude about this page Connect your AI tool

For AI agents: every page of this documentation is listed in [llms.txt](https://www.opswat.com/docs/cm/llms.txt), with a link to its markdown. This page is also available as [markdown](https://www.opswat.com/docs/cm/integrations/kvstore-checkpoints.md).

The application saves important data like script execution timestamps and API authentication tokens to Splunk’s KVStore as “checkpoints”. The checkpoints should not require any maintenance, but if needed, can be found at the following location within Splunk on data collection node(HF).

$Splunk_home/var/lib/splunk/kvstore/mongo/s_TA-ops<random data>
