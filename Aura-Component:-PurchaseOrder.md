# Purchase Order / Shopping List
Dynamically shows the Account Purchase orders or shopping list based on type.

### Controller Methods
|Name|Purpose|
|-|-|
|doInit|calls helper.initialize|
|addInventory|calls helper.addInventory|
|handleDelete|calls helper.deleteCartItem|
|saveInventory|calls helper.saveOrder|
|handleDeleteOrder|calls helper.deleteOrder|
|sendOrder|calls helper.placeOrder|

### Helper Methods
|Name|Purpose|
|-|-|
|initialize|Sets columns for datatables and purchase orders in datatables|
|deleteCartItem|deletes Item from shopping list|
|saveOrder|saves shopping list as new purchase order|
|deleteOrder|deletes a new order that is not pending or approved|
|placeOrder|places orders to shift to pending status|

### Attributes
|Name|Type|Default|Purpose|
|-|-|-|-|
|columns|List|--|Defines shopping list columns for datatable|
|orderColumns|List|--|Defines purchase order columns for datatable|
|type|String|--|Defines the type of component to be viewed "Account"/"Cart"|
|shoppingList|List|--|Global Shopping List values|
|new|List|--|new purchase order list|
|pending|List|--|pending purchase order list|
|approve|List|--|approved purchase order list|


### Apex Controller
|Name|Purpose|
|-|-|
|AuraStoreController|Gets updates and deletes Purchase Orders|

### Events
#### Registered
|Name|Type|Purpose|
|-|-|-|
|updateInventory|UpdateInventory|updates inventory list on purchase order actions|
|updateRes|UpdateItemReservation|updates reserved items on purchase order action|
|updateFeatured|UpdateFeaturedItems|updates featured items on purchase order action|
|updateOrders|UpdatePurchaseOrders|updates purchase orders on purchase order action|
|updateCart|UpdateShoppingList|updates global shopping list on purchase order action|

#### Handled
|Name|Event|Action|
|-|-|-|
|init|--|doInit|
|updateRes|--|doInit|