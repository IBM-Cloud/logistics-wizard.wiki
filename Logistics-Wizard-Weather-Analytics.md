### Business Value

This service is responsible for receiving or pulling data from the generic cloud weather services to analyze weather condition and to issue an event or a recommendation in case of the troubling weather situations alike snowstorms, heatwaves, hurricane, etc.

### Tech Showcase

The weather analytics service demonstrates some key concepts in microservices application implementation. They include:

- **Weather Cloud Services**: This service is an example for meaningful consumption of the weather services for the business use case. The obtained forecast would define events, that would impact outcomes and behavior of the entire system. Based on the generated weather events system could generates orders or change the logistics routs for the packages.

- **Fallback Strategy**: The service functionality is based on the other services sometimes from third parties. In case a service is not available the fallback strategy allows to obtain a forecast from a different weather service based on the service discovery technology.

- **Service Discovery**: This weather analytics service needs to interface with the generic weather services and event services to fulfill it's API requirements. These services have no direct knowledge of each other, instead knowing only the interface they define. There can also be multiple APIs for various weather services and requests to them must be adjusted accordingly.
