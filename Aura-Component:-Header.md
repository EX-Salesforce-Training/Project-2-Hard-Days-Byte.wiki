# CreateCase
Displays header for the experience site.

### Controller Methods
|Name|Purpose|
|-|-|
|DoInit|Sets the quote attribute as the value returned from the generateQuote helper method.|

### Helper Methods
|Name|Purpose|
|-|-|
|generateQuote|From an array of quotes, uses a randomly generated number to pick a quote.|

### Attributes
|Name|Type|Default|Purpose|
|-|-|-|-|
|Quote|String|QUOTE OF THE DAY|Stores the randomly generated quote.|

### Events
#### Handled
|Name|Event|Action|
|-|-|-|
|init|--|doInit|