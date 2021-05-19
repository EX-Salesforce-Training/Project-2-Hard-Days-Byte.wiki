# Open Cases
Shows partner three latest open cases and allows them to see all of their open cases if they so wish.

### Controller Methods
|Name|Purpose|
|-|-|
|DoInit|Hands component over to helper to perform FetchCases and FetchAllCases methods.|
|ShowModal|Shows modal of all open cases.|
|CloseModal|Closes modal of all open cases.|
|UpdateCases|Hands component over to helper to perform FetchCases and FetchAllCases methods after the creation of a new case to update the case lists.|

### Helper Methods
|Name|Purpose|
|-|-|
|FetchCases|Fetches, through the use of the Apex Controller, the list of the partner's last three open cases.|
|FetchAllCases|Fetches, through the use of the Apex Controller, the list of the partner's open cases.|

### Attributes
|Name|Type|Default|Purpose|
|-|-|-|-|
|caseList|Case[]|--|List of partner's last three open cases.|
|allCases|Case[]|--|List of partner's open cases.|
|isOpen|Boolean|False|Determines whether or not the modal is shown.|

### Apex Controller
|Name|Purpose|
|-|-|
|SupportController|Fetches the open cases of the partner, whether the last three or all of them.|

### Events
#### Handled
|Name|Event|Action|
|-|-|-|
|init|--|DoInit|
|--|c:UpdateCaseList|UpdateCases|