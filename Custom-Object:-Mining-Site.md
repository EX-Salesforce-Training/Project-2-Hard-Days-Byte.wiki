### API Name: Mining_Site__c

The Mining Site is a specific asteroid: here, Rigs are built, Inventory is extracted, and Shuttles transport Inventory and Crew Members to and from the Mothership. Although this object exists, it is not extensively implemented (beyond being part of the Inventory record).
|Label |Api Name |Data Type |Notes|
|------|---------|----------|-----|
|Created By |CreatedByID |Lookup(user) ||
|Last Modified By |LastModifiedById |Lookup(User) ||
|Owner |OwnerId |Lookup(User,Group) ||
|Inventory |Inventory__c |Lookup(Inventory) ||
|Mining Site Name |Name |Text(80) ||
|Mothership |Mothership__c |Lookup(Mothership) ||
|Shuttle |Shuttle__c |Lookup(Shuttle) ||