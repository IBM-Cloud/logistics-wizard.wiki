### Business Value

This service acts as the "brain" of the logistics wizard. It serves as an backend service running on Bluemix OpenWhisk. The services takes input from weather data and outputs the logistics recommendations for the users to approve.

### Tech Showcase

The weather analytics service demonstrates some key concepts in microservices application implementation. They include:

- **OpenWhisk**: This service is implemented as a set of OpenWhisk actions - no backend to deploy, no server to manage or to scale.

- **Weather Cloud Services**: This service is an example for meaningful consumption of the weather services for the business use case. The obtained forecast would define events, that would impact outcomes and behavior of the entire system. Based on the generated weather events system could generates orders or change the logistics routs for the packages.
