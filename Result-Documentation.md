## HTTPS

### implementation
Describes the state of the HTTPS implementation on the server and any issues therein

    Reference:
    * "Valid HTTPS" -- HTTPS implementation is complete
    * "Downgrades HTTPS" -- Susceptible to the downgrading of secure HTTPS connections to HTTP
    * "Bad Chain" -- HTTPS endpoint contains problematic certificate chain
    * "Bad Hostname" -- HTTPS endpoint fails hostname validation


### enforced
Describes the degree to which HTTPS is enforced on the server based on behaviour

    Reference:
    * "Strict" -- Defaults to HTTPS or immediately redirects HTTP to HTTPS
    * "Moderate" -- HTTPS is present, but not in use by default. HTTP eventually redirects to HTTPS
    * "Weak" -- HTTPS is present, but not in use by default. HTTP does NOT redirect to HTTPS
    * "Not Enforced" -- Downgrades HTTPS and/or HTTPS endpoint fails hostname validation


### hsts
Describes the presence and completeness of HSTS implementation

    Reference:
    * "HSTS Fully Implemented" -- HSTS in use and max-age is at least one year in length
    * "HSTS Max Age Too Short" -- HSTS in use but max-age is less than one year in length
    * "No HSTS" -- HSTS not implemented and/or non-existent max-age value


### hsts_age
HSTS "max-age" directive value (in seconds). Denotes how long the domain should only be accessed using HTTPS


### preload_status
Denotes whether the domain has been submitted and included within HSTS preload list

    Reference:
    * "HSTS Preloaded" -- Domain is included within HSTS preload list
    * "HSTS Preload Ready" -- Domain is not included within HSTS preload list but is ready to be submitted to HSTS preload list
    * "HSTS Not Preloaded" -- Domain is not included within HSTS preload list and is not ready for submission


### expired_cert
Denotes whether HTTPS certificate in use is still valid

### self_signed_cert
Denotes whether HTTPS certificate in use has been self-signed* 