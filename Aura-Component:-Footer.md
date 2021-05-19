# Footer
Displays footer for the partner experience site.

### Controller Methods
|Name|Purpose|
|-|-|
|doInit|Uses the helper to get the copyright year and sets the year attribute.|

### Helper Methods
|Name|Purpose|
|-|-|
|getCopyright|Returns the copyright year; if currently 2021, displays 2021. If past 2021, displays 2021-{CURRENT YEAR}.|

### Attributes
|Name|Type|Default|Purpose|
|-|-|-|-|
|year|String|2021|Determines year to display in copyright.|

### Events
#### Handled
|Name|Event|Action|
|-|-|-|
|init|--|doInit|