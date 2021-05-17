Tracker 1.0 focused on HTTPS/SSL configuration so this comparison concerns only web results.

## Domains

Tracker 1.0 has results for around 3000 domains, while at this time Tracker 2.0 is monitoring 194. There are 136 domains for which both have results. When looking at 4 key metrics (HTTPS enforcement, use of HSTS, use of weak cipher suites, and certificate validity), 69 of these domains have differing results between the two.

## HTTPS Enforcement
There are 4 domains for which the two versions of Tracker differ on detection of HTTPS enforcement. 3 of the differences are a result of Tracker 2.0 having a stricter definition of what it means to "enforce" HTTPS (less tolerant of redirects). The remaining domain was a match until 13/05/2021, when it became unreachable to Tracker 2.0's scanners. This issue is being investigated. 

## HSTS
There are 5 domains for which the two versions of Tracker differ on detection of HSTS implementation. In 3 of these cases Tracker 2.0 was unambiguously correct. Of the remaining two domains, one produced different results when checking for HSTS with different methods and the other is the unreachable domain mentioned above.

## Weak Cipher Suites
There are 44 domains for which the two versions of Tracker differ on detection of weak cipher suites in use. In 42 out of 44 cases Tracker 2.0 successfully detected the use of weak ciphers where 1.0 did not. In the 2 remaining cases, the domain could not be resolved to verify results.

Validation of cipher suite detection was performed with [SSL Labs](https://www.ssllabs.com/ssltest/index.html). 

## Certificates
Note: Although documentation is unclear, it appears Tracker 1.0 only evaluates the signature algorithm used on a domain's certificate. Tracker 2.0 primarily relies on this as well, although it does add checks for expired or self signed certs. Per guidance, it is also required to check if a certificate has been revoked and if the name on the certificate matches the domain request. 

There are 32 domains for which the two versions of Tracker differ on detection of certificate validity. WIP