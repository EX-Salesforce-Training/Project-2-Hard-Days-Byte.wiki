# Create Case
Shows modal to allow for the creation of a new case.

### Controller Methods
|Name|Purpose|
|-|-|
|DoInit|Hands component over to helper to perform HandleInit method.|
|ShowModal|Shows modal to create case.|
|CloseModal|Closes modal to create case; empties the newCase attribute.|
|SaveModal|Hands component over to helper to perform HandleSave method.|

### Helper Methods
|Name|Purpose|
|-|-|
|HandleInit|Retrieves four attributes from Apex controller: userName, productValues, typeValues, reasonValues.|
|HandleSave|Validates the inputs from the CreateCase modal, saves the case to the database through the Apex Controller, and finally closes/empties the modal.|

### Attributes
|Name|Type|Default|Purpose|
|-|-|-|-|
|isOpen|Boolean|False|Determines whether or not the modal is shown.|
|userName|String|CustomerName|Stores the partner's name for the CreateCase modal.|
|productValues|String[]|--|Stores the values of the Product picklist.|
|typeValues|String[]|--|Stores the values of the Type picklist.|
|reasonValues|String[]|--|Stores the values of the Reason picklist.|
|newCase|Case|{Empty Case}|Stores the values of the CreateCase modal form in an attribute.|

### Apex Controller
|Name|Purpose|
|-|-|
|SupportController|Handles the insert of the new case into the database, as well as fetching the init values.|

### Events
#### Registered
|Name|Type|Purpose|
|-|-|-|
|UpdateCases|c:UpdateCaseList|Sends application event to the OpenCases component to update the case lists.|

#### Handled
|Name|Event|Action|
|-|-|-|
|init|--|DoInit|