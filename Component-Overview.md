# Back End

## Scanners

The scanners aim to provide a cloud-native and platform-agnostic solution that can be extended easily and scaled to handle any workload or traffic volume.

When the scanners receive an inbound request from the API containing a valid JSON Web Token, the "Dispatcher" Knative service will parse the request and dispatch the scan job to all scanners corresponding to the flags provided in the request from the API. 

For instance, if a scan's request headers include the flag "dkim = true", the provided domain will be sent to the DKIM and DMARC scanners for evaluation. Conversely, if "dkim = false", the provided domain will be designated for HTTPS, SSL and DMARC scanning. In short, it is the Dispatcher's job to determine where to direct scan requests.

After successful scanning, each individual "Scanner" Knative service will then send a request to the Result Processor containing the raw scan data. This data will be parsed and evaluated by the Result Processor and finally, inserted into the database. This data is then retrieved by the application, and guidance tags are generated based on parsed results.

![](https://user-images.githubusercontent.com/29904852/79458119-bfb8cc00-7fc7-11ea-888c-bab576e46b6d.png)

This consists of:

Knative Serving - Cloud-native scanning services with configurable autoscaling

Waitress - Python WSGI server running on scanner deployments

Flask - https://flask.palletsprojects.com/en/1.1.x/

### HTTPS Scanning

HTTPS scanning functionality adapted and extended from pshtt
https://github.com/cisagov/pshtt

### SSL Scanning

sslyze - TLS/SSL scanning library 
https://github.com/nabla-c0d3/sslyze

### DMARC Scanning

checkdmarc - SPF/DMARC DNS record validator 
https://github.com/domainaware/checkdmarc

### DKIM Scanning

dkimpy - DKIM (DomainKeys Identified Mail) validation 
https://launchpad.net/dkimpy

### Logging and Metrics

Logging stack consists of 3 components:

Prometheus (https://prometheus.io/)

Prometheus Node Exporter (https://github.com/prometheus/node_exporter)

Grafana (https://grafana.com/)
