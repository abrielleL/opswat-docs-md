<!-- source: https://www.opswat.com/docs/cm/knowledge-base/which-server-certificate-types-and-tls-settings-does-ocm-v10-sup -->

# Which server certificate types and TLS settings does OCM v10 support?

Copy page[View as Markdown](https://www.opswat.com/docs/cm/knowledge-base/which-server-certificate-types-and-tls-settings-does-ocm-v10-sup.md) Summarize this page Ask ChatGPT about this page Ask Claude about this page Connect your AI tool

For AI agents: every page of this documentation is listed in [llms.txt](https://www.opswat.com/docs/cm/llms.txt), with a link to its markdown. This page is also available as [markdown](https://www.opswat.com/docs/cm/knowledge-base/which-server-certificate-types-and-tls-settings-does-ocm-v10-sup.md).

OCM v10 works with an RSA or an ECDSA server certificate. The default TLS settings accept TLS 1.2 and TLS 1.3 only, and every TLS 1.2 cipher suite in the list requires one of those two key types.

**Default TLS settings**

ssl_protocols TLSv1.2 TLSv1.3;

ssl_ciphers ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384:ECDHE-ECDSA-CHACHA20-POLY1305:ECDHE-RSA-CHACHA20-POLY1305:DHE-RSA-AES128-GCM-SHA256:DHE-RSA-AES256-GCM-SHA384:DHE-RSA-CHACHA20-POLY1305;

**Certificate key type support**

| **Certificate key type** | **Supported** | **TLS 1.2 suites it can use** |
| --- | --- | --- |
| RSA, 2048-bit or larger | Yes | The six ECDHE-RSA-… and DHE-RSA-… suites |
| ECDSA, P-256 or P-384 | Yes | The three ECDHE-ECDSA-… suites |
| DSA | No | None; the handshake fails |

TLS 1.3 connections work with either supported key type.

**Certificate checklist**

- The key type is RSA (2048-bit minimum) or ECDSA (P-256 or P-384).

- The certificate is signed with SHA-256 or stronger. Current clients reject SHA-1 and MD5 signatures.

- The certificate and its private key match.

- The domain used to reach OCM is listed in the certificate’s Subject Alternative Name (SAN) field. Current clients ignore the Common Name (CN) when a SAN is present.

- If the certificate is self-signed, it is also installed in the trusted certificate store of every client device that connects to OCM.

**Related information**

To upload the certificate and enable HTTPS, see [How to Setup a Secure Connection](https://www.opswat.com/docs/cm/deployment/how-to-setup-a-secure-connection).
