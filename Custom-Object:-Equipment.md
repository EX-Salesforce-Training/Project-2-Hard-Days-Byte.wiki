### API Name: Equipment__c

Includes various Equipment items such as space suits, mining lasers, tractor beams, hovering minecarts, drills, and laser guns (APEX Laser Rifle stands for 'Anti-Personnel/Extraterrestrial' (lol)); It is the child of Rig, where the Equipment is stored. Although this object exists, it is not extensively implemented.
|Label |Api Name |Data Type |Notes|
|------|---------|----------|-----|
|Created By |CreatedByID |Lookup(user) | |
|Last Modified By |LastModifiedById |Lookup(User) | | 
|Equipment Type |Equipment_Type__c |Picklist | |
|Quantity |Quantity__c |Number(18, 0) | |
|Rig |Rig__c |Master-Detail(Rig) | |
|Equipment # |Name |Auto Number | |