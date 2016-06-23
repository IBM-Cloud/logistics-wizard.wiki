# Run Odoo (Open Source ERP and CRM) in IBM Bluemix

from [Wikipedia](https://en.wikipedia.org/wiki/Odoo)
> 
Odoo is a suite of open core enterprise management applications. Targeting companies of all sizes, the application suite includes billing, accounting, manufacturing, purchasing, warehouse management, and project management.

The Odoo team provides Docker images. We are going to use these [official Docker images](https://hub.docker.com/_/odoo/).

## Get your IBM Containers environment ready

First, you need to make sure you have access to IBM Containers in Bluemix.

1. Configure your CLI by following the instructions in the [documentation](https://new-console.ng.bluemix.net/docs/containers/container_cli_ov.html#container_cli_ov)
1. Log in into the IBM Containers environment:

  ```
  cf if login
  ```

1. Ensure you are on the new IBM Containers architecture

  ```
  cf ic info
  ```

  You should see a name like *prod-dal09-kraken1* in the Environment name like in the following output:

  ```
  Date/Time                : 2016-06-23 10:46:39.491449083 +0200 CEST
  Debug Mode               : false
  Host/URL                 : https://containers-api.ng.bluemix.net
  Registry Host            : registry.ng.bluemix.net
  Bluemix API Host/URL     : https://api.ng.bluemix.net
  Bluemix Org              : myuser@ibm.com(xxxxx-xxx-xxx-xxxx)
  Bluemix Space            : docker(xxxx-xxxxx-xxxxxx-xxxx)
  CLI Version              : 0.8.889
  API Version              : 3.0 2266 2016-06-17T18:38:59
  Namespace                : mynamespace
  Environment Name         : prod-dal09-kraken1
  Containers Limit         : Unlimited
  Containers Usage         : 0
  Containers Running       : 0
  CPU Limit (cores)        : Unlimited
  CPU Usage (cores)        : 0
  Memory Limit (MB)        : 2048
  Memory Usage (MB)        : 0
  Floating IPs Limit       : 2
  Floating IPs Allocated   : 0
  Public IPs Bound         : 0
  ```

  If you are on the old architecture, follow the steps in [this blog](https://developer.ibm.com/bluemix/2016/03/24/new-deployment-architecture-for-containers/) to move to new architecture.

  It is mostly a matter of using ```cf ic reprovision``` if you don't have any critical workloads running in IBM Containers.

## Run odoo


1. Get the required images into your registry

  ```
  cf ic cpi postgres:9.4 registry.ng.bluemix.net/<yournamespace>/postgres:9.4
  ```

  ```
  cf ic cpi odoo:9.0 registry.ng.bluemix.net/<yournamespace>/odoo:9.0
  ```

1. Start the database

  ```
  cf ic run -d -e POSTGRES_USER=odoo -e POSTGRES_PASSWORD=odoo --name odoo-db registry.ng.bluemix.net/<yournamespace>/postgres:9.4
  ```

1. Start odoo

  ```
  cf ic run -e PGHOST=db -e PGUSER=odoo -e PGPASSWORD=odoo -p 8069:8069 --name odoo --link odoo-db:db -t registry.ng.bluemix.net/<yournamespace>/odoo:9.0
  ```

1. Allocate an IP address for the odoo container

  ```
  cf ic ip request
  ```

1. Bind the IP address to the odoo container

  ```
  cf ic ip bind xxx.xxx.xxx.xxx odoo
  ```

## Configure odoo

1. Go to http://xxx.xxx.xxx.xxx:8069/. It redirects to the initial set up.

1. Fill in the settings

  1. Database name: ERP
  1. Email: your email address
  1. Password: a strong password
  1. Enable the checkbox to load sample data
  
1. Complete the wizard

1. Log in