### ERP Model

![Architecture](http://g.gravizo.com/g?
  /**
   *@opt inferrel
   *@opt collpackages java.util.*
   *@opt inferdep
   *@opt inferdepinpackage
   *@opt hide java.*
   *@opt all
   *@opt !constructors
   *@opt !operations
   *@hidden
   */
  class UMLOptions {
  }
  /**
   *@hidden
   */
  class UMLNoteOptions{}
  /**
   */
  class Supplier {
    String name;
  }
  /**
   */
  class Product {
    String name;
    Supplier supplier;
  }
  /**
   */
  class LineItem {
    Product product;
    int quantity;
  }
  /**
   */
  class Shipment {
    LineItem[] items;
    DistributionCenter from;
    Retailer to;
    ShipmentStatus status;
    Date createdAt;
    Date updatedAt;
    Date deliveredAt;
    Address currentLocation;
    Date estimatedTimeOfArrival;
  }
  /**
   */
  enum ShipmentStatus {
    NEW, APPROVED, IN_TRANSIT, DELIVERED
  }
  /**
   */
  class Address {
    String city;
    String state;
    String country;
    long latitude;
    long longitude;
  }
  /**
   */
  class Location {
    Address address;
  }
  /**
   */
  class DistributionCenter extends Location {
    Contact manager;
  }
  /**
   */
  class Contact {
    String name;
  }
  /**
   */
  class Retailer extends Location {
    User manager;
  }
  /**
   */
  class Inventory {
    Product product;
    Location dc;
    int quantity;
  }
  /**
   */
  class User {
  }
)

### User Model

![Architecture](http://g.gravizo.com/g?
  /**
   *@opt inferrel
   *@opt collpackages java.util.*
   *@opt inferdep
   *@opt inferdepinpackage
   *@opt hide java.*
   *@opt all
   *@opt !constructors
   *@opt !operations
   *@hidden
   */
  class UMLOptions {
  }
  /**
   *@hidden
   */
  class UMLNoteOptions{}
  /**
   */
  class User {
    String username;
    String password;
    String email;
  }
)

### Object Ownership
Each demo session will manage it's own set of ERP objects so that we enable multiple people to run the live demo at the same time. This creates the need to distinguish between objects that will be shared across sessions vs. objects that will be unique per demo session. These sessions may involve several users, so the unique objects are not owned by a specific user. Instead, they correspond to a particular session.

#### Unique
* Shipments
* LineItems
* Inventory
* Retailers

#### Shared
* Distribution Centers
* Addresses
* Contacts
* Products
* Suppliers