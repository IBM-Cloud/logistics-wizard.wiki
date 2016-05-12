### Business Value

This service defines a subset of a full ERP system data model and the API to access this system. It is the bridge between the Logistics Wizard and the company internal systems.

### Tech Showcase

The core service demonstrates some key concepts in distributed application implementation. They include:

- **API Definition with Loopback**: No matter whether the service is running behind a firewall or in the public Internet, it exposes the same REST API. [Loopback](https://loopback.io/) is used to define the API, to generate a [Swagger specification](http://swagger.io/). The service also provides a simulator implemented with Loopback.

- **Hybrid Cloud**: A real ERP system will very likely sit behind the company firewall. The service allows different configuration to highlight this use case. In the context of Bluemix, using the [Secure Gateway](https://console.ng.bluemix.net/catalog/services/SecureGateway) will make the ERP service to applications running in the public Bluemix.