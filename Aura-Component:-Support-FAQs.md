# SupportFAQs
Component that displays an intro and a list of Support FAQs in an accordion.

### Controller Methods
|Name|Purpose|
|-|-|
|FetchFAQList|Hands Component over to the helper to put Support_FAQ__c record list in component attribute.|

### Helper Methods
|Name|Purpose|
|-|-|
|FetchFAQs|Retrieves list of Support_FAQ__c records and sets it in component attribute.|

### Attributes
|Name|Type|Purpose|
|-|-|-|
|faqList|Support_FAQ__c[]|Holds the list of Support_FAQ__c records to be displayed.|

### Apex Controller
|Name|Purpose|
|-|-|
|SupportController|Handles query to database for list of Support_FAQ__c records.|

### Events
#### Registered
#### Handled
|Name|Action|Purpose|
|-|-|-|
|init|FetchFAQList|Fetches the Support_FAQ__c record list on init.|
