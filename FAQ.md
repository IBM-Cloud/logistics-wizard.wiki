This demo is composed of quite a few components and as such, it is likely that users will run into various issues while setting up their own version and playing with the live demo. This FAQ contains common problems and their solutions. If you run into a problem that is not mentioned here, please file a new issue in the respective repo.

## Common Issues

### The ERP simulator app is throwing a "too many connections" error on startup

The free *turtle* plan of ElephantSQL allows at most 5 concurrent connections. The **max** parameter in [`server/datasources.local.json`](https://github.com/IBM-Bluemix/logistics-wizard-erp/blob/master/server/datasources.local.template.json) defines the number of connections that can be established to the database and is set to 3 to allow the 2 remaining connections to be used by the ElephantSQL dashboard where you can look at your database tables and content. Loopback uses a pool of connections and will create **max** connections in this pool.

  ```
  {
    "db": {
      "name": "db",
      "connector": "postgresql",
      "database": "<database>",
      "host": "<host>",
      "port": "<port>",
      "username": "<username>",
      "password": "<password>",
      "max": 3
    }
  }
  ```

If you set **max** to 5 or if you create multiple instances of the ERP service all connecting to the same ElephantSQL database using the *turtle* plan, you may get "too many connections" errors like:
  
  ```
  { [error: too many connections for role "dncfoed"]
  name: 'error',
  length: 103,
  severity: 'FATAL',
  code: '53300',
  detail: undefined,
  hint: undefined,
  position: undefined,
  internalPosition: undefined,
  internalQuery: undefined,
  where: undefined,
  schema: undefined,
  table: undefined,
  column: undefined,
  dataType: undefined,
  constraint: undefined,
  file: 'miscinit.c',
  line: '480',
  routine: 'InitializeSessionUserId' }
  ```
  
In that case, the option is to only run one of these apps at a time or move to a larger plan that allows more concurrent connections to the database.  