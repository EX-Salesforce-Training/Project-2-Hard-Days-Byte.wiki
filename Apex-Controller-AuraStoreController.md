# Aura Store Controller
Handles logic for Purchase Orders and Store Inventory

### Controller Methods
|Name|Returns|Purpose|
|-|-|-|
|getInventoryList|List<Inventory__C>|Returns Inventory where status is approved and no Purchase orders have been made|
|getFeaturedInventory|List<Inventory__c|Returns Inventory where status is approved, no related Purchase Orders and Featured is checked|
|addInventoryListToCart|List<Integer>|Creates Purchase Orders for new Items added to Cart and returns Integer List of indexes of out of stock orders|
|getPurchaseOrdersByType|Map<String, List<Purchase_Orders__c>>|Returns Accounts related Purchase Orders by status|
|deletePurchaseOrder|void|Deletes purchase order|
|sendNewOrders|void|Updates new orders to Pending status|
|getAccountId|Id|private static method to return AccountId of current user|

### Associated Components
|Name|Purpose|
|-|-|
|FeaturedItems|Featured Items Inventory component|
|InventoryList|Inventory List for Store|
|ProductCard|Inventory Card can update shoppingList|
|PurchaseOrder|Shows ShoppingList and Account Purchase Orders|
