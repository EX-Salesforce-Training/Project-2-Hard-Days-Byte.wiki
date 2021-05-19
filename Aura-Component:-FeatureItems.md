# Featured Items
inventory List of all Featured Items Available.

### Controller Methods
|Name|Purpose|
|-|-|
|doInit|Initializes page to set Inventory|

### Helper Methods
|Name|Purpose|
|-|-|
|initialize|Initializes Inventory List with values from AuraStoreController.getFeaturedInventory|


### Attributes
|Name|Type|Default|Purpose|
|-|-|-|-|
|errorMessage|String|--|sets an ErrorMessage if inventory not up to date|
|featuredItems|List|--|Inventory List of Featured Items|

### Apex Controller
|Name|Purpose|
|-|-|
|AuraStoreController|Gets featured inventory data.|

### Events
#### Handled
|Name|Event|Action|
|-|-|-|
|init|--|doInit|
|-|updateFeaturedItems|doInit|