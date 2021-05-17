### API Name: Mothership__c

The Mothership is the heart of Asteria's operations; Crew Members, Inventory, Equipment, and Shuttles are stored here. Although this object exists and is the Master of some relationships, it is not extensively implemented.
|Label |Api Name |Data Type |Notes|
|-|-|-|-|
|Created By |CreatedByID |Lookup(user) ||
|Last Modified By |LastModifiedById |Lookup(User) ||
|Owner |OwnerID |Lookup(User,Group) ||
|User |User__c |Lookup(User) ||
|Mothership Name |Name |Text(80) ||