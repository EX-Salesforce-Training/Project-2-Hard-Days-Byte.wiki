# Inventory List
List of available Products.

### Controller Methods
|Name|Purpose|
|-|-|
|doInit|Initializes inventory list|

### Helper Methods
|Name|Purpose|
|-|-|
|initialize|Sets inventory list from AuraStoreController.getInventoryList|


### Attributes
|Name|Type|Default|Purpose|
|-|-|-|-|
|errorMessage|String|--|Error message if inventory is not up to date.|
|inventory|List|--|Inventory List|

### Apex Controller
|Name|Purpose|
|-|-|
|AuraStoreController|Gets available inventory from database|

### Events
#### Handled
|Name|Event|Action|
|-|-|-|
|init|--|doInit|
|-|Updateinventory|doInit|