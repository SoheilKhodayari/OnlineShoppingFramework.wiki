#OnlineShoppingFramework wiki 
- Developed by C#.

This framework is still under development.
More documentation will soon be added.

- Framework Class Diagram
![class diagram](http://uupload.ir/files/o3fl_onlineshoppingframework.jpg)



# Framework Usage Instructions
In this section, we will walk through all classes as well as interfaces and see how to use each one. 

## ItemSpec Class
An ItemSpec is used as a result of doing a commonality analysis so as to make it possible to have dynamic properties for items of different categories on an online shopping system. It is basically a dictionary holding each essential item-specific property as needed.

The following codes demonstrates how to use it:

```C#              
// Creation: Method-1
IItemSpec mLaptopItemSpec = new ItemSpec();

// Creation: Method-2
Dictionary<string,Object> properties = new Dictionary<string,Object>();
properties.Add("CPU", "Core i7");
IItemSpec mLaptopItemSpec = new ItemSpec(properties);

// Add individual properties
mLaptopItemSpec.addPropertyIfNotExists("CPU", "Core i7");

// Set a specific property if exists
string key = ...;
object value = ...;
bool status = mLaptopItemSpec.setProperty(key, value);

// Get the object value of a property
string key = ...;
object value =  mLaptopItemSpec.getProperty(key);

// Get All Properties
Dictonary<string, object> properties;
properties = mLaptopItemSpec.getProperties();

// Check if contains a property
string key = ...;
bool result = mLaptopItemSpec.containsProperty(key);

// check if an current existing property also exists in  
// the passed otherSpec object and that the values do match
ItemSpec otherSpec = ...;
string propertyKey = ...;
bool result = mLaptopItemSpec.hasEqualProperty(propertyKey,otherSpec);

// Compare ItemSpecs by getting same properties 
ItemSpec otherSpec = ...;
var sameProperties = mLaptopItemSpec.getSameProperties(otherSpec);

// Comare ItemSpecs by getting different properties as a tuple of dictionaries
var differences = mLaptopItemSpec.getDifferentProperties(otherSpec);

// Check if an ItemSpec object matches another ItemSpec object
// match strategy is specified in the setMatchStrategy method
// default strategy uses ItemSpecMatcher class
ItemSpec otherSpec = ...;
bool result = mLaptopItemSpec.matches(otherSpec);

// Check if an ItemSpec object strictly matches another ItemSpec object
bool result = mLaptopItemSpec.strictlyMatches(otherSpec);

// Get or Set match strategy
IMatchStrategy matcher = mLaptopItemSpec.getMatchStrategy();
mLaptopItemSpec.setMatchStrategy(matcher);

```

## Item Class
An Item class is used to represent items on the desired shopping system.

The following codes demonstrates how to use it:

```C#
    // Creation
    decimal ItemPrice = 2500050;
    unit ItemCount = 10;
    string SerialNumber = Guid.NewGuid().ToString();
    string ItemName = "Acer-Aspire-V571-G";
    IItem mLaptopItem = new Item(SerialNumber, ItemName, ItemPrice, 
                                  ItemCount , mLaptopItemSpec);

    // get or set price
    decmial price = mLaptopItem.getPrice();
    mLaptopItem.setPrice(ItemPrice);

    // get or set ItemSpec
    ItemSpec spec = mLaptopItem.getSpec();
    mLaptopItem.setSpec(mLaptopItemSpec)

   // get or set Item count
   uint count = mLaptopItem.getCount();
   mLaptopItem.setCount(count); 

   // increment or decrement item count 
   bool status =  mLaptopItem.decCount();
   mLaptopItem.incCount();

   // clone item to be saved in histories, internal usage only
   var item = mLaptopItem.clone();

   // get item unique id
   var Id = mLaptopItem.getSerialNumber();
 

```



## ICategory - Category - ItemCategory Classes
In order to handle categories, this framework make use of a composite pattern. That is, both Category Class and ItemCategory Class would inherit from the Abstract ICategory Class, But the Category Class holds a reference to a
Collections of ICategory Classes (Which in turn could be a Category as well) to represent the tree relationships.
The ItemCategory Classes are the leaf nodes and they hold a reference to a list of items.

The following codes demonstrates how to use it:
   
```C#         
 // Create a binary tree of categories
ICateogry digitalProductsCategory = new Category("DigitalProducts");
ICateogry laptopCategory = new ItemCategory("Laptop");
ICateogry mobileCategory = new ItemCategory("Mobile");


// search the category for items
ItemSpec spec = ...;
IList<item> items = digitalProductsCategory.search(spec);

// strict search the category for items
ItemSpec spec = ...;
IList<item> items = digitalProductsCategory.strictSearch(spec);

// get child categories
digitalProductsCategory.getCategories()

// add child category
digitalProductsCategory.addCategory(laptopCategory);
digitalProductsCategory.addCategory(mobileCategory);

var shop = Shop.getInstance();
shop.addMainCategory(digitalProductsCategory);

// remove child category
digitalProductsCategory.removeCategory(laptopCategory);

// get all actual items (not cloned ones)
digitalProductsCategory.getItems();


```

## Basket Class
The following lines of codes demonstrates how to use the Basket Class:

```C#
// Creation: Method-1
var basketId = Guid.NewGuid().ToString();
IBasket basket = new Basket(basketId);

// Creation: Method-2
var basketId = Guid.NewGuid().ToString();
List<Item> basketItems = new List<Item>();
basketItems.Add(mLaptopItem);
IBasket basket = new Basket(basketId, basketItems);

// Add Items individually
basket.addItem(mLaptopItem);

// Remove Items
uint countToBeDeleted = 5;
basket.removeItem(mLaptomItem, countToBeDeleted);

// Calculate Basket Price
 decimal price = basket.getTotalPrice();

// Other useful Properties
var items = basket.getItems();


```

## Customer Class
The following lines of codes demonstrates how to use the Customer Class:

```C#
// Creation
string firstName = ...;
string lastName = ...;
string customerId = Guid.NewGuid.ToString();
Customer customer = new Customer(customerId, firstName, lastName)

// set Delivery Address;
string address = ...;
customer.setDeliveryAddress(address);

// get/set Customer Basket instance
customer.getCurrentBasket();
customer.setCurrentBasket(basket);

// add item to basket
var count = 2;
customer.addItemToBasket(mLaptopItem, count);

// remove item from basket
var count = 2;
customer.removeItemFromBasket(mLaptopItem, count);

// purchase current basket
customer.PurchaseCurrentBasket();

// get purchase history object
customer.getPurchaseHistory();
```

## Purchase History Class
The following lines of codes demonstrates how to use the Purchase History Class:

```C#
// Creation
var Id = ...;
IPurchaseHistory history = new PurchaseHistory(Id);

// get/set records of purchased baskets
List<Basket> baskets = ...;
List<Basket> baskets = history.getPurchasedRecords();
history.setPurchaseRecords(baskets);

// add/remove a purchase record
history.addPurchaseRecord(basket);
history.removePurchaseRecord(basket);
history.removePurchaseRecords(baskets);

```
