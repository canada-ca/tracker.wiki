**DMARC**

Stage1 - Assess
* No tags necessary

Stage2 - Deploy
* Must have dmarc1, dmarc4

Stage3 - Enforce
* Must have dmarc2

Stage4 - Maintain
* Must have dmarc3, dmarc4, dmarc8
* Cannot have dmarc1, dmarc2, dmarc5, dmarc9

External Links
* [CCCS DMARC Implementation Guidance](https://cyber.gc.ca/en/guidance/implementation-guidance-email-domain-protection)
* [DMARC RFC](https://tools.ietf.org/html/rfc7489)
* [HTTPS ITPIN](https://www.canada.ca/en/government/system/digital-government/modern-emerging-technologies/policy-implementation-notices/implementing-https-secure-web-connections-itpin.html)

Notes:
* dmarc4 / Pct-100 also applied if pct tag is missing

| tag_id | tag_name | guidance | ref_links | ref_links_tech
| ------ | ------ | ------ | ------ | ------
 | dmarc1 | DMARC-GC | Government of Canada domains subject to TBS guidelines | IT PIN | |
 | dmarc2 | DMARC-missing | Follow implementation guide | A.2.3 Deploy Initial DMARC record | |
 | dmarc3 | P-missing | Follow implementation guide | A.2.3 Deploy Initial DMARC record | | 
 | dmarc4 | P-none | Follow implementation guide | A.3.5 Monitor DMARC Reports and Correct Misconfigurations | RFC 6.3 General Record Format, P | 
 | dmarc5 | P-quarantine | Follow implementation guide | A.4 Enforce | RFC 6.3 General Record Format, P |
 | dmarc6 | P-reject | Maintain deployment | A.5 Maintain | RFC 6.3 General Record Format, P |
 | dmarc7 | PCT-100 | Policy applies to all of mailflow | B.3.1 DMARC Records | RFC 6.3 General Record Format, PCT | 
 | dmarc8 | PCT-xx | Policy applies to percentage of mailflow | TBD | RFC 6.3 General Record Format, PCT | 
 | dmarc9 | PCT-invalid | Invalid percent | B.3.1 DMARC Records | RFC 6.3 General Record Format, PCT | 
 | dmarc10 | RUA-CCCS | CCCS added to Aggregate sender list | B.3.1 DMARC Records | | 
 | dmarc11 | RUF-CCCS | CCCS added to Forensic sender list | TBD | |
 | dmarc12 | RUA-none | No RUAs defined | Owner has not configured Aggregate reporting. A.2.3 Deploy Initial DMARC record | RFC 6.3 General Record Format, RUA |
 | dmarc13 | RUF-none | No RUFs defined | Owner has not configured Forensic reporting. Missing from guide- need v1.1 | RFC 6.3 General Record Format, RUF | 
 | dmarc14 | TXT-DMARC-enabled | Verification TXT records for all 3rd party senders exist | TBD | |
 | dmarc15 | TXT-DMARC-missing | Verification TXT records for some/all 3rd party senders missing | Contact 3rd party | RFC 7.1 Verifying External Destinations |
 | dmarc16 | SP-missing | Follow implementation guide | A.2.3 Deploy Initial DMARC Record | | 
 | dmarc17 | SP-none | Follow implementation guide | A3.5 Monitor DMARC Reports and Correct Misconfigurations | RFC 6.3 General Record Format, SP | 
 | dmarc18 | SP-quarantine | Follow implementation guide | A.4 Enforce | RFC 6.3 General Record Format, SP | 
 | dmarc19 | SP-reject | Maintain deployment | A.5 Maintain | RFC 6.3 General Record Format, SP | 
 | dmarc20 | PCT-none-exists | PCT should be 100, or not included, if p=none | link | RFC 6.3 General Record Format, PCT |
 | dmarc21 | PCT-0 | Policy applies to no part of mailflow - irregular config | B.3.1 DMARC Records | pct=0 will use the next lower level of enforcement and may result in irregular mail flow if parsed incorrectly (p=quarantine; pct=0 should be 'none' but mail agents may process messages based on Quarantine) |
 | dmarc22 | CNAME-DMARC | Domain uses potentially-outsourced DMARC service | link | RFC 7.1 Verifying External Destinations |

**SPF**

| tag_id | tag_name | guidance | ref_links
| ------ | ------ | ------ | ------ |
| spf1 | SPF-GC | Government of Canada domains subject to TBS guidelines | IT PIN | 
| spf2 | SPF-missing | Follow implementation guide | link | 
| spf3 | SPF-bad-path | SPF implemented in incorrect subdomain | link | 
| spf4 | ALL-missing | Follow implementation guide | link | 
| spf5 | ALL-allow | Follow implementation guide | link | 
| spf6 | ALL-neutral | Follow implementation guide | link | 
| spf7 | ALL-softfail | Maintain deployment | link | 
| spf8 | ALL-hardfail | Maintain deployment | link | 
| spf9 | ALL-redirect | Uses redirect tag with All | link |
| spf10 | A-all | Follow implementation guide | link |
| spf11 | INCLUDE-limit | More than 10 lookups - Follow implementation guide | link |

**DKIM**

| tag_id | tag_name | guidance | ref_links
| ------ | ------ | ------ | ------ |
| dkim1 | DKIM-GC | Government of Canada domains subject to TBS guidelines | IT PIN | 
| dkim2 | DKIM-missing | Follow implementation guide | link |
| dkim3 | DKIM-missing-mx-O365 | DKIM record missing but MX uses O365. Follow cloud-specific guidance | link |
| dkim4 | DKIM-missing-O365-misconfigured | DKIM CNAMEs do not exist, but MX points to *.onmicrosoft.com and SPF record includes O365. | link | 
| dkim5 | P-sub1024 | Public key RSA and key length <1024 | link | 
| dkim6 | P-1024 | Public key RSA and key length 1024 | link | 
| dkim7 | P-2048 | Public key RSA and key length 2048 | link | 
| dkim8 | P-4096 | Public key RSA and key length 4096 or higher | link | 
| dkim9 | P-invalid | Invalid public key | link |
| dkim10 | P-update-recommended | Public key in use for longer than 1 year | link |
| dkim11 | DKIM-invalid-crypto | DKIM key does not use RSA | link |
| dkim12 | DKIM-value-invalid | DKIM TXT record invalid | link |
| dkim13 | T-enabled | Testing enabled | link | 

**IP Address**

| tag_id | tag_name | guidance | ref_links
| ------ | ------ | ------ | ------ |
| ip1 | IP-spf-failed | IP address not authorized for envelope-from domain | DMARC summary / SPF record | 
| ip2 | IP-spf-passed | IP address authorized for envelope-from domain | DMARC summary / SPF record | 
| ip3 | IP-spf-misaligned | Mismatch between header-from and envelope-from domains | DMARC summary | 
| ip4 | IP-spf-aligned | SPF passed and domains aligned | DMARC summary | 
| ip5 | IP-dkim-failed | DKIM signature verification failed | DMARC summary |
| ip6 | IP-dkim-passed | DKIM signature verification succeeded | DMARC summary |
| ip7 | IP-dkim-misaligned | Mismatch between DKIM header and envelope-from domains | DMARC summary |
| ip8 | IP-dkim-aligned | DKIM passed and domains aligned | DMARC summary |
 
**SSL**

| tag_id | tag_name | guidance | ref_links
| ------ | ------ | ------ | ------ |
| ssl1 | SSL-GC | Government of Canada domains subject to TBS guidelines | IT PIN | 
| ssl2 | SSL-missing | Follow implementation guide | link |
| ssl3 | SSL-bod-crypto | SSL/TLS implementation is not compliant with Binding Operational Directive. Follow guidance. | link |
| ssl4 | SSL-rc4 | Accepted cipher list contains RC4 stream cipher, as prohibited by BOD 18-01 | link | 
| ssl5 | SSL-3des | Accepted cipher list contains 3DES symmetric-key block cipher, as prohibited by BOD 18-01 | link | 
| ssl6 | SSL-starttls | Domain implements STARTTLS (upgrading of insecure connections to encrypted connections using TLS) | link | 
| ssl7 | SSL-acceptable-certificate | Certificate chain signed using SHA-256/SHA-384/AEAD | link | 
| ssl8 | SSL-invalid-cipher | One or more ciphers in use are not compliant with guidelines | link | 
| ssl9 | Vulnerability-heartbleed | Vulnerable to Heartbleed bug | link |
| ssl10 | Vulnerability-ccs-injection | Vulnerable to OpenSSL CCS Injection | link |

**HTTPS**

| tag_id | tag_name | guidance | ref_links
| ------ | ------ | ------ | ------ |
| https1 | HTTPS-GC | Government of Canada domains subject to TBS guidelines | IT PIN | 
| https2 | HTTPS-missing | Follow implementation guide | link |
| https3 | HTTPS-downgraded | Canonical HTTPS endpoint internally redirects to HTTP. Follow guidance. | link |
| https4 | HTTPS-bad-chain | HTTPS certificate chain is invalid | link | 
| https5 | HTTPS-bad-hostname | HTTPS endpoint failed hostname validation | link | 
| https6 | HTTPS-not-enforced | Domain does not enforce HTTPS | link |
| https7 | HTTPS-weakly-enforced | Domain does not default to HTTPS | link | 
| https8 | HTTPS-moderately-enforced | Domain defaults to HTTPS, but eventually redirects to HTTP | link | 
| https9 | HSTS-missing | HTTP Strict Transport Security (HSTS) not implemented | link | 
| https10 | HSTS-short-age | HTTP Strict Transport Security (HSTS) policy maximum age is shorter than one year | link |
| https11 | HSTS-preload-ready | Domain not pre-loaded by HSTS, but is pre-load ready | link |
| https12 | HSTS-not-preloaded | Domain not pre-loaded by HSTS | link | 
| https13 | HTTPS-certificate-expired | HTTPS certificate is expired | link | 
| https14 | HTTPS-certificate-self-signed | HTTPS certificate is self-signed | link |
