# Talaxie ESB Runtime

Talaxie ESB Runtime (trun) is powered by [Apache Karaf](https://karaf.apache.org).
It's basically a custom Karaf distribution packaging the modules required to deploy and run Talaxie ESB routes and services.

## Services

* [Apache Camel](https://camel.apache.org)
* [Apache ActiveMQ](https://activemq.apache.org)
* Talaxie DI/ESB controller

## Features

* Cloud support (packaging/docker/helm/kubernetes)
* Immutable or hot deployment
* Dynamic configuration (standalone or via ConfigMap)
* Logging and observability
* Shell console with optional SSH server
* Security & ACL
* and much more!

## Getting started

You can simply start the Talaxie ESB Runtime Docker image.

If you use the distribution (zip or tar.gz), you can start with:

```
bin/trun
```

## License

Copyright (c) 2026 Talaxie

Licensed under the Apache V2 License
