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
* Internal transfer between warehouses
* Sales delivery

A Shipment between a Distribution Center and a Retail Store sounds more like *Internal transfer* in Odoo rather than Sales delivery.

Internal transfers are created from the Inventory dashboard. They are executed if there is enough goods to fulfil the transfer in the source warehouse. The "Run Schedulers" and "Run Reordering Rules" actions trigger the execution of these transfers.

### Line Item

Within a shipment, there is always a list of products x quantity attached.

### Retailer

Warehouse could be use too here.

## API

http://www.odoo.com/documentation/9.0/api_integration.html

## How to customize Odoo?

To be able to add custom model, fields, one needs to enable the developer mode in Odoo. This can be done in Odoo, in the About box, "Activate the developer mode".

### How to backup the customization?

## How to backup/restore data?
