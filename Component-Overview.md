# Back End

## Scanners

The scanners aim to provide a cloud-native and platform-agnostic solution that can be extended easily and scaled to handle any workload or traffic volume.

When the "Scan Queue" Knative service receives an inbound request from the API containing a valid payload, the request will be parsed, enqueued, and finally dispatched to the designated scanner(s) corresponding to the scan request. In short, it is the Scan Queue's job to determine where to direct scan requests.

After successful scanning, each individual "Scanner" Knative service will then send a request to the Result Queue containing the raw scan data. This result processing request is then enqueued before being dispatched to the Result Processor service, which is responsible for the parsing and evaluation of scan results in order to generate all applicable guidance tags. These guidance tags will link to related corrective guidance on improving/ensuring policy compliance when inspected from the scan detail page. 

[[images/ScannerDiagram.png]]

The technology stack in use consists of:

[Knative Serving](https://knative.dev/docs/serving/) - Cloud-native scanning services with configurable autoscaling

[Gunicorn](https://gunicorn.org/) - Python WSGI server running on scanner deployments

[Uvicorn](https://www.uvicorn.org/deployment/) - ASGI worker class providing asynchronous computation ability for scanner services

[Flask](https://flask.palletsprojects.com/en/1.1.x/) - WSGI framework in use by queue services

### Queues

[Redis](https://redis.io/) - In-memory data structure store

[RQ](https://python-rq.org/) - Python library supporting the worker-handled queueing and processing of jobs

### HTTPS Scanning

HTTPS scanning functionality adapted and extended from [pshtt](https://github.com/cisagov/pshtt)

### SSL Scanning

[sslyze](https://github.com/nabla-c0d3/sslyze) - TLS/SSL scanning library 

### DNS Scanning

[checkdmarc](https://github.com/domainaware/checkdmarc) - SPF/DMARC DNS record validator 

[dkimpy](https://launchpad.net/dkimpy) - DKIM (DomainKeys Identified Mail) validation 

### Logging and Metrics

Logging stack consists of 4 components:

[Prometheus](https://prometheus.io/) - Metric exporting

[Promtail](https://grafana.com/docs/loki/latest/clients/promtail/) - Log collection

[Loki](https://github.com/grafana/loki) - Log aggregation and storage

[Grafana](https://grafana.com/) - Fully configurable monitoring dashboard


## API
We are using Python with [Graphene](https://graphene-python.org/) a Python GraphQL implementation to serve a GraphQL API to the user. The API is run inside a Docker Container that is provisioned by Kubernetes and scaled appropriately as determined by the volume of inbound HTTP requests.

![GraphQL API](https://user-images.githubusercontent.com/7891920/79467571-4673a600-7fd4-11ea-819c-e228f5855e8b.png)
