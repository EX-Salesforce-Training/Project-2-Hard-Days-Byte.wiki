# Suppport Controller
Performs all the server-side methods for the support page components.

### Controller Methods
|Name|Returns|Purpose|
|-|-|-|
|getInitialValues|Map<String,List<String>>|Gets the initial values for the CreateCase component: UserName and Product, Type, and Reason picklists.|
|getCases|List<Case>|Gets the partner's last three open cases from the CRM, after checking security.|
|getAllCases|List<Case>|Gets the partner's open cases from the CRM, after checking security.|
|saveCase|Case|Saves new case to the database with the user's Contact id.|
|getFAQs|List<Support_FAQ__c>|Returns all of the support FAQ question/answers.|
|getChat|List<String>|Returns a list applicaple question/answers to the partner's query and returns a list of splittable strings to the AsteriaChat™ javascript controller.|

### Associated Components
|Name|Purpose|
|-|-|
|CreateCase|Shows modal to allow for the creation of a new case.|
|OpenCases|Shows partner three latest open cases and allows them to see all of their open cases if they so wish.|
|SupportFAQs|Component that displays an intro and a list of Support FAQs in an accordion.|