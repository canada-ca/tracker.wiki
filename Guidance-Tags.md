**DMARC**

Annex A of the Canadian Centre for Cyber Security's [Email Domain Protection Implementation Guidance](https://cyber.gc.ca/en/guidance/implementation-guidance-email-domain-protection) describes a four step implementation plan for proper configuration of DMARC. The following is a list of guidance tags required to attain each stage. Requirements are inherited by subsequent stages unless contradicted by new requirements.

Stage 1 - Assess
* No tags required

Stage 2 - Deploy
* Must have: 
    * dmarc4
    * dmarc17
    * dmarc20
    * dmarc23
* Must **not** have:
    * dmarc2
    * dmarc3
    * dmarc5
    * dmarc6
    * dmarc12
    * dmarc16
    * dmarc18
    * dmarc19


Stage 3 - Enforce
* Must have: 
    * spf7 OR spf8
    * spf12
    * dkim7 OR dkim8
* Must **not** have:
    * spf2
    * spf3
    * spf4
    * spf5
    * spf6
    * spf10
    * spf11
    * dkim2
    * dkim5
    * dkim6
    * dkim9
    * dkim10
    * dkim11
    * dkim12
    * dkim13
    * dkim14

Stage 4 - Maintain
* Must have: 
    * dmarc6
    * dmarc7
    * dmarc19
* Must **not** have:
    * dmarc4
    * dmarc9
    * dmarc17
    * dmarc20
    * dmarc21


External Links
* [CCCS DMARC Implementation Guidance](https://cyber.gc.ca/en/guidance/implementation-guidance-email-domain-protection)
* [DMARC RFC](https://tools.ietf.org/html/rfc7489)
* [HTTPS ITPIN](https://www.canada.ca/en/government/system/digital-government/modern-emerging-technologies/policy-implementation-notices/implementing-https-secure-web-connections-itpin.html)
* [HTTPS Everywhere Wiki](https://wiki.gccollab.ca/GC_HTTPS_Everywhere)

Notes:
* dmarc4 / Pct-100 also applied if pct tag is missing

| tag_id  | tag_name          | guidance                                                                    | Assess | Deploy |   Maintain  |   Enforce   | ref_links_guide                                                                                                                                                           | ref_links_technical                                                                                                                                                                                            |
|---------|-------------------|-----------------------------------------------------------------------------|:------:|:------:|:-----------:|:-----------:|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| dmarc1  | DMARC-GC          | Government of Canada domains subject to TBS guidelines.                     |        |        |             |             | ITPIN                                                                                                                                                                     |                                                                                                                                                                                                                |
| dmarc2  | DMARC-missing     | No DMARC record found. Follow implementation guide.                         |    -   |    -   |      -      |      -      | [A.2.3 Deploy Initial DMARC record](https://cyber.gc.ca/en/guidance/implementation-guidance-email-domain-protection#anna23)                                               |                                                                                                                                                                                                                |
| dmarc3  | P-missing         | DMARC record is missing p element. Follow implementation guide.             |    -   |    -   |      -      |      -      | [A.2.3 Deploy Initial DMARC record](https://cyber.gc.ca/en/guidance/implementation-guidance-email-domain-protection#anna23)                                               |                                                                                                                                                                                                                |
| dmarc4  | P-none            | DMARC policy is "none". Follow implementation guide.                        |    +   |    +   |      -      |      -      | [A.3.5 Monitor DMARC Reports and Correct Misconfigurations](https://cyber.gc.ca/en/guidance/implementation-guidance-email-domain-protection#anna35)                       | [RFC 6.3.  General Record Format, P](https://tools.ietf.org/html/rfc7489#section-6.3)                                                                                                                          |
| dmarc5  | P-quarantine      | DMARC policy is "quarantine". Follow implementation guide.                  |    -   |    -   | + or dmarc6 | + or dmarc6 | [A.4 Enforce](https://cyber.gc.ca/en/guidance/implementation-guidance-email-domain-protection#anna4)                                                                      | [RFC 6.3.  General Record Format, P](https://tools.ietf.org/html/rfc7489#section-6.3)                                                                                                                          |
| dmarc6  | P-reject          | DMARC policy is "reject". Maintain deployment.                              |    -   |    -   | + or dmarc5 | + or dmarc5 | [A.5 Maintain](https://cyber.gc.ca/en/guidance/implementation-guidance-email-domain-protection#anna5)                                                                     | [RFC 6.3.  General Record Format, P](https://tools.ietf.org/html/rfc7489#section-6.3)                                                                                                                          |
| dmarc7  | PCT-100           | Policy applies to all of mailflow                                           |        |        |             |      +      | [B.3.1 DMARC Records](https://cyber.gc.ca/en/guidance/implementation-guidance-email-domain-protection#annb31)                                                             | [RFC 6.3.  General Record Format, PCT](https://tools.ietf.org/html/rfc7489#section-6.3)                                                                                                                        |
| dmarc8  | PCT-xx            | Policy applies to percentage of mailflow                                    |        |        |      +      |      -      | TBD                                                                                                                                                                       | [RFC 6.3.  General Record Format, PCT](https://tools.ietf.org/html/rfc7489#section-6.3)                                                                                                                        |
| dmarc9  | PCT-invalid       | Invalid percent                                                             |        |        |      -      |      -      | [B.3.1 DMARC Records](https://cyber.gc.ca/en/guidance/implementation-guidance-email-domain-protection#annb31)                                                             | [RFC 6.3.  General Record Format, PCT](https://tools.ietf.org/html/rfc7489#section-6.3)                                                                                                                        |
| dmarc10 | RUA-CCCS          | CCCS added to Aggregate sender list                                         |        |        |             |             | [B.3.1 DMARC Records](https://cyber.gc.ca/en/guidance/implementation-guidance-email-domain-protection#annb31)                                                             |                                                                                                                                                                                                                |
| dmarc11 | RUF-CCCS          | CCCS added to Forensic sender list                                          |        |        |             |             | Missing from guide- need v1.1                                                                                                                                             |                                                                                                                                                                                                                |
| dmarc12 | RUA-none          | No RUAs defined                                                             |    -   |    -   |      -      |      -      | Owner has not configured Aggregate reporting. [A.2.3 Deploy Initial DMARC record](https://cyber.gc.ca/en/guidance/implementation-guidance-email-domain-protection#anna23) | [RFC 6.3.  General Record Format, RUA](https://tools.ietf.org/html/rfc7489#section-6.3)                                                                                                                        |
| dmarc13 | RUF-none          | No RUFs defined                                                             |        |        |             |             | Owner has not configured Forensic reporting. Missing from guide- need v1.1                                                                                                | [RFC 6.3.  General Record Format, RUF](https://tools.ietf.org/html/rfc7489#section-6.3)                                                                                                                        |
| dmarc14 | TXT-DMARC-enabled | Verification TXT records for all 3rd party report destinations exist        |        |        |             |             | TBD                                                                                                                                                                       |                                                                                                                                                                                                                |
| dmarc15 | TXT-DMARC-missing | Verification TXT records for some/all 3rd party report destinations missing |        |        |             |             | Contact 3rd party                                                                                                                                                         | [RFC 7.1.  Verifying External Destinations](https://tools.ietf.org/html/rfc7489#section-7.1)                                                                                                                   |
| dmarc16 | SP-missing        | Follow implementation guide                                                 |        |        |             |             | [A.2.3 Deploy Initial DMARC record](https://cyber.gc.ca/en/guidance/implementation-guidance-email-domain-protection#anna23)                                               |                                                                                                                                                                                                                |
| dmarc17 | SP-none           | Follow implementation guide                                                 |        |        |      -      |      -      | [A.3.5 Monitor DMARC Reports and Correct Misconfigurations](https://cyber.gc.ca/en/guidance/implementation-guidance-email-domain-protection#anna35)                       | [RFC 6.3.  General Record Format, SP](https://tools.ietf.org/html/rfc7489#section-6.3)                                                                                                                         |
| dmarc18 | SP-quarantine     | Follow implementation guide                                                 |        |        |             |             | [A.4 Enforce](https://cyber.gc.ca/en/guidance/implementation-guidance-email-domain-protection#anna4)                                                                      | [RFC 6.3.  General Record Format, SP](https://tools.ietf.org/html/rfc7489#section-6.3)                                                                                                                         |
| dmarc19 | SP-reject         | Maintain deployment                                                         |        |        |             |             | [A.5 Maintain](https://cyber.gc.ca/en/guidance/implementation-guidance-email-domain-protection#anna5)                                                                     | [RFC 6.3.  General Record Format, SP](https://tools.ietf.org/html/rfc7489#section-6.3)                                                                                                                         |
| dmarc20 | PCT-none-exists   | PCT should be 100, or not included, if p=none                               |    +   |    +   |      -      |      -      | link                                                                                                                                                                      | [RFC 6.3.  General Record Format, PCT](https://tools.ietf.org/html/rfc7489#section-6.3)                                                                                                                        |
| dmarc21 | PCT-0             | Policy applies to no part of mailflow - irregular config                    |    -   |    -   |      -      |      -      | [B.3.1 DMARC Records](https://cyber.gc.ca/en/guidance/implementation-guidance-email-domain-protection#annb31)                                                             | pct=0 will use the next lower level of enforcement and may result in irregular mail flow if parsed incorrectly (p=quarantine; pct=0 should be 'none' but mail agents may process messages based on Quarantine) |
| dmarc22 | CNAME-DMARC       | Domain uses potentially-outsourced DMARC service                            |        |        |             |             | link                                                                                                                                                                      | [RFC 7.1.  Verifying External Destinations](https://tools.ietf.org/html/rfc7489#section-7.1)                                                                                                                   |
| dmarc23 | DMARC-valid       | DMARC record is properly formed                                             |    +   |    +   |      +      |      +      | [Implementation Guide](https://cyber.gc.ca/en/guidance/implementation-guidance-email-domain-protection)                                                                   |                                                                                                                                                                                                                |

**SPF**

| tag_id | tag_name      | guidance                                               | ref_links_guide                                                                                                            | ref_links_technical                                                                     |
|--------|---------------|--------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------|
| spf1   | SPF-GC        | Government of Canada domains subject to TBS guidelines | ITPIN                                                                                                                     |                                                                                         |
| spf2   | SPF-missing   | Follow implementation guide                            | [A.3.3 Deploy SPF for All Domains](https://cyber.gc.ca/en/guidance/implementation-guidance-email-domain-protection#anna33) |                                                                                         |
| spf3   | SPF-bad-path  | SPF implemented in incorrect subdomain                 | [B.1.1 SPF Records](https://cyber.gc.ca/en/guidance/implementation-guidance-email-domain-protection#annb11)                |                                                                                         |
| spf4   | ALL-missing   | Follow implementation guide                            | [B.1.1 SPF Records](https://cyber.gc.ca/en/guidance/implementation-guidance-email-domain-protection#annb11)                |                                                                                         |
| spf5   | ALL-allow     | Follow implementation guide                            | [B.1.1 SPF Records](https://cyber.gc.ca/en/guidance/implementation-guidance-email-domain-protection#annb11)                |                                                                                         |
| spf6   | ALL-neutral   | Follow implementation guide                            | [B.1.1 SPF Records](https://cyber.gc.ca/en/guidance/implementation-guidance-email-domain-protection#annb11)                |                                                                                         |
| spf7   | ALL-softfail  | Maintain deployment                                    | [B.1.1 SPF Records](https://cyber.gc.ca/en/guidance/implementation-guidance-email-domain-protection#annb11)                |                                                                                         |
| spf8   | ALL-hardfail  | Maintain deployment                                    | [B.1.1 SPF Records](https://cyber.gc.ca/en/guidance/implementation-guidance-email-domain-protection#annb11)                |                                                                                         |
| spf9   | ALL-redirect  | Uses redirect tag with All                             | link                                                                                                                       | [RFC 6.1.  redirect: Redirected Query](https://tools.ietf.org/html/rfc7208#section-6.1) |
| spf10  | A-all         | Follow implementation guide                            | [B.1.1 SPF Records](https://cyber.gc.ca/en/guidance/implementation-guidance-email-domain-protection#annb11)                |                                                                                         |
| spf11  | INCLUDE-limit | More than 10 lookups - Follow implementation guide     | [B.1.3 DNS Lookup Limit](https://cyber.gc.ca/en/guidance/implementation-guidance-email-domain-protection#annb13)           | [RFC 4.6.4.  DNS Lookup Limits](https://tools.ietf.org/html/rfc7208#section-4.6.4)      |
| spf12  | SPF-valid     | SPF record is properly formed             | [Implementation Guide](https://cyber.gc.ca/en/guidance/implementation-guidance-email-domain-protection)

**DKIM**

| tag_id | tag_name                        | guidance                                                                                   | ref_links_guide                                                                                                                         | ref_links_technical                                                                                                                                                                                             |
|--------|---------------------------------|--------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| dkim1  | DKIM-GC                         | Government of Canada domains subject to TBS guidelines                                     | ITPIN                                                                                                                                  |                                                                                                                                                                                                                 |
| dkim2  | DKIM-missing                    | Follow implementation guide                                                                | [A.3.4 Deploy DKIM for All Domains and Senders](https://cyber.gc.ca/en/guidance/implementation-guidance-email-domain-protection#anna34) |                                                                                                                                                                                                                 |
| dkim3  | DKIM-missing-mx-O365            | DKIM record missing but MX uses O365. Follow cloud-specific guidance                       | [3.2.2 Third Parties and DKIM](https://cyber.gc.ca/en/guidance/implementation-guidance-email-domain-protection#a322)                    | https://docs.microsoft.com/en-us/microsoft-365/security/office-365-security/use-dkim-to-validate-outbound-email?view=o365-worldwide                                                                             |
| dkim4  | DKIM-missing-O365-misconfigured | DKIM CNAMEs do not exist, but MX points to *.onmicrosoft.com and SPF record includes O365. | [3.2.2 Third Parties and DKIM](https://cyber.gc.ca/en/guidance/implementation-guidance-email-domain-protection#a322)                    | https://docs.microsoft.com/en-us/microsoft-365/security/office-365-security/use-dkim-to-validate-outbound-email?view=o365-worldwide                                                                             |
| dkim5  | P-sub1024                       | Public key RSA and key length <1024                                                        | [B.2.2 Cryptographic Considerations](https://cyber.gc.ca/en/guidance/implementation-guidance-email-domain-protection#annb22)            |                                                                                                                                                                                                                 |
| dkim6  | P-1024                          | Public key RSA and key length 1024                                                         | [B.2.2 Cryptographic Considerations](https://cyber.gc.ca/en/guidance/implementation-guidance-email-domain-protection#annb22)            |                                                                                                                                                                                                                 |
| dkim7  | P-2048                          | Public key RSA and key length 2048                                                         | [B.2.2 Cryptographic Considerations](https://cyber.gc.ca/en/guidance/implementation-guidance-email-domain-protection#annb22)            |                                                                                                                                                                                                                 |
| dkim8  | P-4096                          | Public key RSA and key length 4096 or higher                                               | [B.2.2 Cryptographic Considerations](https://cyber.gc.ca/en/guidance/implementation-guidance-email-domain-protection#annb22)            |                                                                                                                                                                                                                 |
| dkim9  | P-invalid                       | Invalid public key                                                                         | [B.2.1 DKIM Records](https://cyber.gc.ca/en/guidance/implementation-guidance-email-domain-protection#annb21)                            |                                                                                                                                                                                                                 |
| dkim10 | P-update-recommended            | Public key in use for longer than 1 year                                                   | [A.5.3 Rotate DKIM Keys](https://cyber.gc.ca/en/guidance/implementation-guidance-email-domain-protection#anna53)                        |                                                                                                                                                                                                                 |
| dkim11 | DKIM-invalid-crypto             | DKIM key does not use RSA                                                                  | [B.2.2 Cryptographic Considerations](https://cyber.gc.ca/en/guidance/implementation-guidance-email-domain-protection#annb22)            |                                                                                                                                                                                                                 |
| dkim12 | DKIM-value-invalid              | DKIM TXT record invalid                                                                    | [B.2.1 DKIM Records](https://cyber.gc.ca/en/guidance/implementation-guidance-email-domain-protection#annb21)                            |                                                                                                                                                                                                                 |
| dkim13 | T-enabled                       | Testing enabled                                                                            | DKIM Flag t                                                                                                                             | As per [RFC section 3.6.1](https://tools.ietf.org/html/rfc6376#section-3.6.1), Testing flag t=y means Verifiers MUST treat messages as unsigned (i.e. DKIM is not enabled), so this flag should not be enabled. |
| dkim14 | P-duplicate                     | Public key used for multiple domains                                                                            | [A.3.4 Deploy DKIM for All Domains and Senders](https://cyber.gc.ca/en/guidance/implementation-guidance-email-domain-protection#anna34) |

**DMARC Aggregate**

| tag_id | tag_name | guidance | ref_links
| ------ | ------ | ------ | ------ |
| agg-spf1 | agg-spf-no-record | No SPF record for envelope-from domain | SPF record |
| agg-spf2 | agg-spf-invalid | SPF record is invalid | SPF record |
| agg-spf3 | agg-spf-failed | IP address not authorized for envelope-from or header-from domain | SPF record | 
| agg-spf4 | agg-spf-mismatch | Header-from and envelope-from are different public domains |  |
| agg-spf5 | agg-spf-strict | Header-from and envelope-from domains are not strictly aligned | DMARC record | 
|  agg-dkim1| agg-dkim-unsigned | No DKIM signature was applied |  |
| agg-dkim2 | agg-dkim-invalid | DKIM record is invalid | DKIM record |
| agg-dkim3 | agg-dkim-failed | DKIM signature verification failed | DKIM record |
| agg-dkim4 | agg-dkim-mismatch | DKIM header and envelope-from are different public domains |  |
| agg-dkim5 | agg-dkim-strict | DKIM header and envelope-from are not strictly aligned | DMARC record

**SSL**

| tag_id | tag_name | guidance | ref_links | ref_technical
| ------ | ------ | ------ | ------ | -------------|
| ssl1 | SSL-GC | Government of Canada domains subject to TBS guidelines | [ITPIN 2018-01](https://www.canada.ca/en/government/system/digital-government/modern-emerging-technologies/policy-implementation-notices/implementing-https-secure-web-connections-itpin.html)| 
| ssl2 | SSL-missing | Follow implementation guide | [6.1.3 Direction](https://www.canada.ca/en/government/system/digital-government/modern-emerging-technologies/policy-implementation-notices/implementing-https-secure-web-connections-itpin.html#toc6) | See [ITSP.40.062](https://cyber.gc.ca/en/guidance/guidance-securely-configuring-network-protocols-itsp40062) for and approved cipher list|
| ssl3 | SSL-rc4 | Accepted cipher list contains RC4 stream cipher, as prohibited by BOD 18-01 | [6.1.5 Direction](https://www.canada.ca/en/government/system/digital-government/modern-emerging-technologies/policy-implementation-notices/implementing-https-secure-web-connections-itpin.html#toc6) | See [ITSP.40.062](https://cyber.gc.ca/en/guidance/guidance-securely-configuring-network-protocols-itsp40062) for approved an cipher list|
| ssl4 | SSL-3des | Accepted cipher list contains 3DES symmetric-key block cipher, as prohibited by BOD 18-01 | [6.1.5 Direction](https://www.canada.ca/en/government/system/digital-government/modern-emerging-technologies/policy-implementation-notices/implementing-https-secure-web-connections-itpin.html#toc6) | See [ITSP.40.062](https://cyber.gc.ca/en/guidance/guidance-securely-configuring-network-protocols-itsp40062) for an approved cipher list|
| ssl5 | SSL-acceptable-certificate | Certificate chain signed using SHA-256/SHA-384/AEAD | [6.1.3 Direction](https://www.canada.ca/en/government/system/digital-government/modern-emerging-technologies/policy-implementation-notices/implementing-https-secure-web-connections-itpin.html#toc6)| See [ITSP.40.062](https://cyber.gc.ca/en/guidance/guidance-securely-configuring-network-protocols-itsp40062) for certificate guidance|
| ssl6 | SSL-invalid-cipher | One or more ciphers in use are not compliant with guidelines |[6.1.3/6.1.4/6.1.5 Direction](https://www.canada.ca/en/government/system/digital-government/modern-emerging-technologies/policy-implementation-notices/implementing-https-secure-web-connections-itpin.html#toc6)  |  See [ITSP.40.062](https://cyber.gc.ca/en/guidance/guidance-securely-configuring-network-protocols-itsp40062) for an approved cipher list|
| ssl7 | Vulnerability-heartbleed | Vulnerable to Heartbleed bug | [6.1.3/6.1.4 Direction](https://www.canada.ca/en/government/system/digital-government/modern-emerging-technologies/policy-implementation-notices/implementing-https-secure-web-connections-itpin.html#toc6) |See [ITSP.40.062](https://cyber.gc.ca/en/guidance/guidance-securely-configuring-network-protocols-itsp40062) for an approved cipher list|
| ssl8 | Vulnerability-ccs-injection | Vulnerable to OpenSSL CCS Injection | [6.1.3/6.1.4 Direction](https://www.canada.ca/en/government/system/digital-government/modern-emerging-technologies/policy-implementation-notices/implementing-https-secure-web-connections-itpin.html#toc6) | See [ITSP.40.062](https://cyber.gc.ca/en/guidance/guidance-securely-configuring-network-protocols-itsp40062) for an approved cipher list|

**HTTPS**

| tag_id | tag_name | guidance | ref_links
| ------ | ------ | ------ | ------ |
| https1 | HTTPS-GC | Government of Canada domains subject to TBS guidelines | [ITPIN 2018-01](https://www.canada.ca/en/government/system/digital-government/modern-emerging-technologies/policy-implementation-notices/implementing-https-secure-web-connections-itpin.html) | 
| https2 | HTTPS-missing | Follow implementation guide | [6.1 Direction](https://www.canada.ca/en/government/system/digital-government/modern-emerging-technologies/policy-implementation-notices/implementing-https-secure-web-connections-itpin.html#toc6) |
| https3 | HTTPS-downgraded | Canonical HTTPS endpoint internally redirects to HTTP. Follow guidance. | [6.1.1 Direction](https://www.canada.ca/en/government/system/digital-government/modern-emerging-technologies/policy-implementation-notices/implementing-https-secure-web-connections-itpin.html#toc6) |
| https4 | HTTPS-bad-chain | HTTPS certificate chain is invalid | [6.1.3 Direction](https://www.canada.ca/en/government/system/digital-government/modern-emerging-technologies/policy-implementation-notices/implementing-https-secure-web-connections-itpin.html#toc6)  | 
| https5 | HTTPS-bad-hostname | HTTPS endpoint failed hostname validation | [6.1.1 Direction](https://www.canada.ca/en/government/system/digital-government/modern-emerging-technologies/policy-implementation-notices/implementing-https-secure-web-connections-itpin.html#toc6) | 
| https6 | HTTPS-not-enforced | Domain does not enforce HTTPS | [6.1.1/6.2 Direction](https://www.canada.ca/en/government/system/digital-government/modern-emerging-technologies/policy-implementation-notices/implementing-https-secure-web-connections-itpin.html#toc6) |
| https7 | HTTPS-weakly-enforced | Domain does not default to HTTPS | [6.1.1/6.2 Direction](https://www.canada.ca/en/government/system/digital-government/modern-emerging-technologies/policy-implementation-notices/implementing-https-secure-web-connections-itpin.html#toc6) | 
| https8 | HTTPS-moderately-enforced | Domain defaults to HTTPS, but eventually redirects to HTTP | [6.1.1 Direction](https://www.canada.ca/en/government/system/digital-government/modern-emerging-technologies/policy-implementation-notices/implementing-https-secure-web-connections-itpin.html#toc6) | 
| https9 | HSTS-missing | HTTP Strict Transport Security (HSTS) not implemented | [6.1.2 Direction](https://www.canada.ca/en/government/system/digital-government/modern-emerging-technologies/policy-implementation-notices/implementing-https-secure-web-connections-itpin.html#toc6) | 
| https10 | HSTS-short-age | HTTP Strict Transport Security (HSTS) policy maximum age is shorter than one year | [6.1.2 Direction](https://www.canada.ca/en/government/system/digital-government/modern-emerging-technologies/policy-implementation-notices/implementing-https-secure-web-connections-itpin.html#toc6) |
| https11 | HSTS-preload-ready | Domain not pre-loaded by HSTS, but is pre-load ready | [6.1.2 Direction](https://www.canada.ca/en/government/system/digital-government/modern-emerging-technologies/policy-implementation-notices/implementing-https-secure-web-connections-itpin.html#toc6) |
| https12 | HSTS-not-preloaded | Domain not pre-loaded by HSTS | [6.1.2 Direction](https://www.canada.ca/en/government/system/digital-government/modern-emerging-technologies/policy-implementation-notices/implementing-https-secure-web-connections-itpin.html#toc6) | 
| https13 | HTTPS-certificate-expired | HTTPS certificate is expired | [6.1.3 Direction](https://www.canada.ca/en/government/system/digital-government/modern-emerging-technologies/policy-implementation-notices/implementing-https-secure-web-connections-itpin.html#toc6) | 
| https14 | HTTPS-certificate-self-signed | HTTPS certificate is self-signed | [6.1.3 Direction](https://www.canada.ca/en/government/system/digital-government/modern-emerging-technologies/policy-implementation-notices/implementing-https-secure-web-connections-itpin.html#toc6) |
