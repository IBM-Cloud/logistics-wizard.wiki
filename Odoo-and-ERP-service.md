Odoo is built around the concept of apps. It goes beyond an ERP system. It can be extended with apps.

The applications needed to implement our smart ERP scenario are:
* [Inventory app](https://www.odoo.com/documentation/user/9.0/inventory.html)
* [Sales Management](http://www.odoo.com/documentation/user/9.0/sales.html)

## How does our ERP service model map to Odoo?

### User

* Odoo has a local user database.
* Users can be managed from the tool.
* Users have name, login, password and roles/rights
* Each app contributes its own set of roles. Inventory has User and Manager.

### Supplier

* In Odoo, Products have Vendors (suppliers)
* Suppliers are visible under "Contacts"
* Odoo model: res.partner, field "supplier" = true

### Product

* Odoo model: product.product

### Distribution Center

The Warehouse model looks like a good fit for our Distribution Center.

### Inventory

For each location, start by creating an Inventory Reference for all products. 

### Shipment

Two types of shipments:
* Internal transfer between warehouses - model is stock.picking
* Sales delivery

A Shipment between a Distribution Center and a Retail Store sounds more like *Internal transfer*
in Odoo rather than Sales delivery.

Internal transfers are created from the Inventory dashboard.
They are executed if there is enough goods to fulfil the transfer in the source warehouse.
The "Run Schedulers" and "Run Reordering Rules" actions trigger the execution of these transfers or manually.

### Line Item

Within a shipment in Odoo, there is always a list of products x quantity attached.

### Retailer

Warehouse could be use too here.

## API

Odoo has an [API](http://www.odoo.com/documentation/9.0/api_integration.html) to create/edit/update/delete all objects and relations.

There is a [nodejs client](https://github.com/saidimu/odoo).
Its object model being generic, there is only a few methods to implement to build a complete SDK.
Source code for this node module is one file, 200 lines of code.
Here is an example using this module:

```
var async = require("async");
var Odoo = require('Odoo');

var odoo = new Odoo({
  host: 'xxx.xxx.xxx.xxx',
  port: 8069,
  database: 'ERP',
  username: 'email@acme.com'
  password: 'thepassword'
});

async.waterfall([
  function (callback) {
    odoo.connect(function(err) {
      callback(err);
    });
  },
  function (callback) {
    odoo.search_read("product.product", {
      domain: [],
      limit: 100,
      fields: [ 'name' ]
    }, function (err, products) {
      console.log(err, products);
      callback(err);
    });
  }
], function (err, result) {
  if (err) {
    console.log("[KO]", err);
  } else {
    console.log("[OK]");
  }
});
```

## How to customize Odoo?

To be able to add custom model, fields, one can use the Developer mode in Odoo GUI.
This can be done in Odoo, in the About box, "Activate the developer mode".

However these customizations would be lost if the database is dropped.

Instead Odoo has the concept of custom modules:
* http://www.odoo.com/documentation/9.0/howtos/backend.html
* https://www.odoo.com/forum/help-1/question/add-custom-fields-to-sales-order-45074

### What to customize?

The model for Warehouse or contact in Odoo has an address but no GPS coordinate.

The "Internal Transfer" model does not track the actual transit of goods between locations.
The status for a transfer is "Draft" -> "Available" -> "Done".

## How to backup/restore data?

This module seems to be the answer: https://www.odoo.com/apps/modules/9.0/auto_backup/.
A regular Postgres dump would work too.