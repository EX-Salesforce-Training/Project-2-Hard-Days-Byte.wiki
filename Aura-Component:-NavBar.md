# Navigation Bar
Component that displays the navigation bar; navbar options depend on if user is guest or partner.

### Controller Methods
|Name|Purpose|
|-|-|
|doInit|Hands component over to helper perform isLogged method.|
|handleClick|Handles clicking on links in the navbar send currentPage attribute to display the correct page.|

### Helper Methods
|Name|Purpose|
|-|-|
|isLogged|Checks, through use of Apex controller, if the current user is logged in or not; stores boolean in component attribute.|

### Attributes
|Name|Type|Default|Purpose|
|-|-|-|-|
|userType|String|--|Deprecated.|
|isLogged|Boolean|False|Stores whether user is logged in or not.|

### Apex Controller
|Name|Purpose|
|-|-|
|NavBarController|Checks if user is logged in or not.|

### Events
#### Registered
|Name|Type|Purpose|
|-|-|-|
|SendCurrentPage|c:NavBarClick|Sends the currentPage parameter to the CurrentPage component to handle displaying current page.|

#### Handled
|Name|Event|Action|
|-|-|-|
|init|--|doInit|