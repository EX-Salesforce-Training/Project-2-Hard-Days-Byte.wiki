### API Name: Crew__c

This object was replaced by a 'Squad' designation on the Crew Members record (Crew_List__c); you could delete it without affecting anything.
|Label|Api Name|Data Type|Notes|
|-----|--------|---------|-----|
|Crew Number |Name |Auto Number |
|Created By |CreatedByID |Lookup(user) |
|Last Modified By |LastModifiedById |Lookup(User) |
|Owner |OwnerID |Lookup(User,Group) |
|Squad |Crew_List__c |Picklist |