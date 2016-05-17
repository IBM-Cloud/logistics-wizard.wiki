## Ideas

### Content Strategy

| Asset | Type | Sprint | UI | Controller | ERP | Recommendations | Weather |
|-------|:----:|:------:|:--:|:----------:|:---:|:---------------:|:-------:|
|Introduction to the project|Blog|1|X|X|X|X|X|
|Securing a cloud application using on-premises data|Blog|1|X|X|X| | |
|Dynamic service discovery|Blog|2| |X| | | |
|Connecting to on-premises data/setting up Secure Gateway|Blog|2|X|X|X| | |
|Setting up Continuous Delivery for a multi-service solution|Blog|2| | | | | |
|App Logo|Graphics|3|X| | | | |
|Cognitive supply chain infographic|Graphics|3|X| |X|X|X|
|Using Loopback to define and implement a REST API|Blog|3| | |X|X|X|
|Caching big data|Blog|3| | | |X|X|
|Architecture Diagram|Graphics|3|X|X|X|X|X|
|Updating UI data in real time|Blog|4|X|X|X| | |
|How-to Video introduction animations|Animations|4|X|X|X|X|X|
|Animation showing business value of solution|Animations|5|X|X|X|X|X|

### Blogs
- Introduction: Set the context of the solution and lay out solution strategy
	- explain ERP system and its value
- How to secure your application -> particularly when connecting to on-premises applications
	- Ensuring users are authenticated
	- All requests are checked for authorization
	- User authentication with existing user auth system on-premises
- How to perform CI in a multi-service solution
- Dynamic service discovery for loosely-coupled microservices
	- Registration and heartbeat for Service Discovery from nodejs app
- Proper caching of big data
- Connecting to on-premises data and applications, brokering app best practices
- Deploying and configuring the Secure Gateway
- Using Loopback to define and implement REST API
  - recap the high-level steps
  - tips on hiding methods (and helper.js)
  - seeding database with data
  - unit testing
  - generating yaml from Loopback models
- Notifying users in real-time when data on active UI is changed or added

> **Weather Service**

> This is the extremely useful _use case of the cloud based weather data_ that could impact and disrupt logistics and retail business' supply chain. The areas include automation of weather driven orders, and rerouting of the logistic routes to avoid delays.

> In addition to typical Weather Cloud Services the _social media_ could be monitored to further improve retail order and shipment decisions.

> The _service discovery_ would be leveraged to mitigate any shortage of the required cloud services in data or availability, as well as potentially to further extend the capabilities/functionality of the services.

### Visual Artifacts 

- Logo for app, and microservices (i.e. weather analysis microservice)
- Architecture diagram
- Infographic on cognitive supply chain and estimated $$$ impact
- infographics that shows impact of the weather on generating orders and changing logistics routes, and one that shows fallback strategy that if one service is not working how the weather analytics could leverage other services
- Video like this that explains the value of our app

	- i.e. [Watson Natural Language Classifier](https://www.youtube.com/watch?v=h1ZiUIvYdD8)
	- i.e. [Watson in the real world](https://www.youtube.com/watch?v=6VMVzVYibyQ)

- How-to video animations
	- i.e. [Lower Third Animations](https://myriadmedia.egnyte.com/fl/EpjYtfAdIx#folder-link/Graphics)

## Things to Remember
- cater towards the six experiences
    - Discover, Learn, Try, Buy...
- interlink successive content
    - create a journey through our experience with content
- provide suggested reading after each piece