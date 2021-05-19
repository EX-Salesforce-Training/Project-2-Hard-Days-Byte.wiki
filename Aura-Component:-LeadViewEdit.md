# LeadViewEdit
Lead Viewing component.

### Controller Methods
|Name|Purpose|
|-|-|
|init|Sets up structure appropriately for lightning data table and then calls getData helper function to process logic accordingly|

### Helper Methods
|Name|Purpose|
|-|-|
|getData|Retrieves necessary data from apex controller to populate datatable accordingly|


### Attributes
|Name|Type|Default|Purpose|
|-|-|-|-|
|mydata|Object||Object Data used to fill lightning data table|
|mycolumns|List||List used to be filled with data to fill lightning data table columns|


### Apex Controller
|Name|Purpose|
|-|-|
|LeadController|Retrieves up to date, within user context, Lead records and returns list of appropriate records|

### Events
#### Handled
|Name|Event|Action|
|-|-|-|
|init||init: initializes datatable with appropriate data values|
||force:refreshView|init: refreshes view of data table|