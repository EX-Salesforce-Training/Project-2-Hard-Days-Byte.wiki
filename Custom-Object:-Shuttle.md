### API Name: Shuttle__c

Shuttles transport Crew Members to and from Mining Sites; this object exists but was not extensively implemented.
|Label |Api Name |Data Type |Notes|
|-|-|-|-|
|Created By |CreatedById |Lookup(User) ||
|Mining Site |Mining_Site_List__c |Picklist (Multi-Select) ||
|Last Modified By |LastModifiedById |Lookup(User) ||
|Mining Site |Mining_Site__c |Lookup(Mining Site) ||
|Mothership |Mothership__c |Master-Detail(Mothership) ||
|Shuttle Name |Name |Text(80) ||