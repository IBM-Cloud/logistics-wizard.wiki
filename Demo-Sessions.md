### Session Creation
1. User goes to the Logistics Wizard splash page (e.g. `logistics-wizard.mybluemix.net`)
2. User decides to create a new demo session
	- At this point, a new set of ERP objects specific to this session are generated
3. A default Supply Chain Manager is created for the new demo session.
4. The next page asks users whether they want to log in as an existing user or create a new Retail Store Manager
	- [Supply Chain Manager](./Personas#supply-chain-manager) - Brings the user to the admin view where they can see shipments, distribution centers, and all other objects in the ERP system. Only one of these people can exist per demo session.
	- [Retail Store Manager](./Personas#retail-store-manager) - A user can select a specific retail location for which to play the role of store manager. The user is then brought to a view where they can view all the ERP objects relevant to their retail location. Multiple retail managers per demo session can exist.

### Session Continuation
1. User goes to their Logistics Wizard demo login page (e.g. `logistics-wizard.mybluemix.net/3BnELdj2jssj`)
	- The ERP objects and users will be the same as when the session was last used
2. User chooses to log in as an existing persona or create a new one
3. User can also choose to revert the ERP objects back to their initial state

### Session Management
1. Client sends `POST /demos/{guid}/login` API request to the Controller with demo guid and user ID
2. Controller takes the data and uses it to make a `POST /Demos/{guid}/loginAs` API request to the ERP service
3. ERP service authenticates the user and generates a Loopback API token
4. ERP service returns the Loopback token to the Controller
5. Controller retrieves the User data associated with the logged in user ID
6. This data is received by the Controller and used to generate a JSON Web Token (JWT)
7. Controller returns the JWT token to the Client