# Product Card
Container to display information of Asteria Products.

### Controller Methods
|Name|Purpose|
|-|-|
|addInventory|Calls helper.addInventory|

### Helper Methods
|Name|Purpose|
|-|-|
|addInventory|adds Inventory to Shopping List and updates shopping List|

### Attributes
|Name|Type|Default|Purpose|
|-|-|-|-|
|item|Map|--|Item key value pairs to be displayed|


### Apex Controller
|Name|Purpose|
|-|-|
|AuraStoreController|Not used but may be in future if necessary|

### Events
#### Registered
|Name|Type|Purpose
|-|-|-|
|addInventoryEvent|AddInventory|Fires Event to add inventory to Global List|