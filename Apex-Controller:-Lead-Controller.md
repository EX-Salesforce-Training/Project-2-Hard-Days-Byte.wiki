# Lead Controller
Handles logic for lead creation and lead viewing

### Controller Methods
|Name|Returns|Purpose|
|-|-|-|
|createLeadRecord|Id|Inserts Lead Information and creates Lead Record, returns id of newly inserted record|
|getLeads|List<Lead>|Retrieves leads specific to the context of the user, returns list of associated leads|


### Associated Components
|Name|Purpose|
|-|-|
|LeadCreate|Lead Creation component|
|LeadViewEdit|Lead Viewing component|