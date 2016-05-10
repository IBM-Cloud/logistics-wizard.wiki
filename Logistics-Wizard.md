### Business Value

This service acts as the front-facing API to the Logistics Wizard system of services. It serves the UI pages, as well as handles AJAX calls for data, either from the recommendations service or the ERP service.

### Tech Showcase

The core service demonstrates some key concepts in distributed application implementation. They include:

- **Scalable REST API**: The core service acts as the front-facing API to the entire Logistics Wizard system. This means that it must scale and elastically load balance in accordance with the number of users interacting with it. This service demonstrates a good model of implementing such an API.

- **Service Discovery**: The core service needs to interface with the ERP and Recommendation services to fulfill it's API requirements. These services have no direct knowledge of each other, instead knowing only the interface they define. There can also be multiple instances of each service and requests to them must be load balanced accordingly.

	Since these services are loosely coupled and have dynamic IP addresses, we cannot make the accumption that they are running at a specific location. To solve this problem, we use service registration to discover and call them at runtime. Other considerations need to be made when determining service discovery, those of which I will elaborate in a forthcoming blog post
	
- **Security**: The app delivers information and data to [several personas](../Personas). We need to be sure that these people only see the information they are authorized to see and that unauthenticated users cannot access any sensitive information whatsoever. In our system, the user credentials are stored on-premises with the ERP system. The core service uses authentication tokens to provide a way of authenticating users and ensuring that they are authorized to hit each API endpoint they attempt to access.