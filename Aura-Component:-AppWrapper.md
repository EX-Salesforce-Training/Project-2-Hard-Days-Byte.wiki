# Application Container
Container for the entire Asteria Application.

### Controller Methods
|Name|Purpose|
|-|-|
|doInit|Initializes appwrapper to set currentPage|
|handleCurrentPage|handles the CurrentPage event fired from Navbar|
|addToShoppingList|Adds inventory to shopping List|
|updateShoppingList|Updates inventory in shopping List on event|

### Helper Methods
|Name|Purpose|
|-|-|
|getLogged|Checks, through use of Apex controller, if the current user is logged in or not; stores boolean in component attribute.|
|addInventory|Adds inventory to Shopping List|
|setShoppingList|Sets shoppingList from Input|

### Attributes
|Name|Type|Default|Purpose|
|-|-|-|-|
|currentPage|String|--|sets currentPage for currentPage component|
|isLogged|Boolean|False|Stores whether user is logged in or not.|
|shoppingList|List|[]|Global shopping list values|

### Apex Controller
|Name|Purpose|
|-|-|
|NavBarController|Checks if user is logged in or not.|

### Events
#### Handled
|Name|Event|Action|
|-|-|-|
|init|--|doInit|
|-|AddInventory|addToShoppingList|
|-|UpdateShoppingList|updateShoppingList|
|-|SendCurrentPage|handleCurrentPage|