### API Name: Rig__c

The Rig is located on a Mining Site, and Crew Members are assigned to work each Rig based on their Squad; this object exists but was not extensively implemented.
|Label |Api Name |Data Type |Notes|
|-|-|-|-|
|Created By |CreatedById |Lookup(User) ||
|Crew Members |Crew_Members__c |Lookup(Crew Members) ||
|Equipment |Equipment__c |Picklist (Multi-Select) ||
|Last Modified By |LastModifiedById |Lookup(User) ||
|Mining Site |Mining_Site__c |Master-Detail(Mining Site) ||
|Mining Site |Mining_Site_List__c |Picklist ||
|Rig Name |Name |Auto Number ||
|Squad |Squad__c |Picklist ||