# Navigation Bar Controller
Determines the user's type (guest or PowerPartner) so the navbar can display the correct options, as well as the current page.

### Controller Methods
|Name|Returns|Purpose|
|-|-|-|
|getLogged|boolean|Checks if user is a 'PowerPartner'. If yes, returns true; if not, returns false.|

### Associated Components
|Name|Purpose|
|-|-|
|NavBar|Component that displays the navigation bar; navbar options depend on if user is guest or partner.|
|AppWrapper||