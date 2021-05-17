### API Name: Crew__c

|Label |Api Name |Data Type |Notes|
|------|---------|----------|-----|
|Created By |CreatedByID |Lookup(user) ||
|Last Modified By |LastModifiedById |Lookup(User) ||
|Owner |OwnerID |Lookup(User,Group) ||
|Crew Member ID# |Crew_Member_ID__c |Auto Number ||
|Crew Member Name |Name |Text(80) |Crew Member Name is set by an Apex Class I wrote that: inserts the Crew Members, thereby populating their Crew_Member_Id__c auto number field, then queries the inserted Crew Members and updates their name field to include the ID. The class is called CrewOnboarding: it has separate (but near-identical) methods for inserting Mining or Security Crew Members, and accepts the arguments (NumOfCrew, 'SQUAD').|
|Designation |Designation__c |Picklist |Designates a Crew Member as either Mining or Security detail.|
|DNA Test |DNA_Test__c |Checkbox |Records whether the Crew Member has passed their required weekly DNA Test to detect dangerous, human-mimicking alien lifeforms.|
|Squad |Crew_List__c |Picklist |Assigns a Crew Member to one of 6 squads: ALPHA, BETA, GAMMA, DELTA, EPSILON, ZETA.|
|Rig |Rig__c |Lookup(Rig) |The Rig (located at a Mining Site) where the Crew Member is assigned; Rig assignments are based on Squad.|