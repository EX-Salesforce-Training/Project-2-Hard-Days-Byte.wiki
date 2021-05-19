# LeadCreate
Lead Creation component.

### Controller Methods
|Name|Purpose|
|-|-|
|create|calls helper function to save leads|

### Helper Methods
|Name|Purpose|
|-|-|
|save|Captures information from input text and calls apex to insert information and alert user of success, then fires event to update view component|


### Attributes
|Name|Type|Default|Purpose|
|-|-|-|-|
|LeadInsert|sObject|empty sObject|Used as object filled with appropriate information, or empty if nothing inserted, to create new Lead record|


### Apex Controller
|Name|Purpose|
|-|-|
|LeadController|Inserts Lead record and returns record id|

### Events
#### Handled
|Name|Event|Action|
|-|-|-|