# Back End

## Scanners

The scanners aim to provide a cloud-native and platform-agnostic solution that can be extended easily and scaled to handle any workload or traffic volume.

![](https://user-images.githubusercontent.com/29904852/79458119-bfb8cc00-7fc7-11ea-888c-bab576e46b6d.png)

This consists of:

Knative Serving - Cloud-native scanning services with configurable autoscaling

Waitress - Python WSGI server running on scanner deployments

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
