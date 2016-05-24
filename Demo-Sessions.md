### Session Creation
1. User goes to the Logistics Wizard splash page (e.g. `logistics-wizard.mybluemix.net`)
2. User decides to create a new demo session
	- At this point, a new set of ERP objects specific to this session are generated
3. The next page asks users whether they want to log in as a supply chain manager or a retail store manager persona
	- [Supply Chain Manager](../Personas#supply-chain-manager) - Brings the user to the admin view where they can see shipments, distribution centers, and all other objects in the ERP system. Only one of these people can exist per demo session.
	- [Retail Store Manager](../Personas#retail-store-manager) - A user can select a specific retail location for which to play the role of store manager. The user is then brought to a view where they can view all the ERP objects relevant to their retail location. Multiple retail managers can exist per demo session.

### Session Continuation
1. User goes to the Logistics Wizard splash page (e.g. `logistics-wizard.mybluemix.net`)
2. User decides to join a demo session that was previously created
	- The ERP objects will be the same as when the session was last used
3. User chooses to log in as an existing persona or create a new one
4. User can also choose to revert the ERP objects back to their initial state

### Session Management
1. Client sends `POST /auth` API request to Controller with username/email and password in the payload
2. Controller takes the data and uses it to make a `POST /User/login` API request to the ERP service
3. ERP service authenticates the user using the data and generates a Loopback API token
4. ERP service returns the Loopback token and user data to the Controller
5. The response is received by the Controller and used to create a JSON Web Token (JWT)
6. Controller returns the JWT token to the Client