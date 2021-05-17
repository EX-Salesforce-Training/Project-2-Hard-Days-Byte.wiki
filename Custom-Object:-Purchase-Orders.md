### API Name: Product_Orders__c
|Label |Api Name |Data Type |Notes|
|-|-|-|-|
|Created By |CreatedByID |Lookup(user) ||
|Last Modified By |LastModifiedById |Lookup(User) ||
|Account |Account__c |Master-Detail(Account) |The Account that is making the purchase.||
|Inventory Type |Inventory_Type__c |Formula (Text) |The Ore_Type__c of the Inventory item being purchased, displayed as a read-only text field.||
|Inventory |Inventory__c |Master-Detail(Inventory) |The record of the Inventory item being purchased.||
|Inventory Weight |Inventory_Weight__c |Formula (Number) |The Weight__c of the Inventory item being purchased.||
|Purchase Order Number |Name |Auto Number ||
|Rejected |Rejected__c |Checkbox |This field is set to 'true' if the Purchase Order is rejected during the final approval process.||
|Status |Status__c |Picklist |Describes whether the Purchase Order is 'New', 'Pending', or 'Approved'.||

|Controlling Field |Dependent Field|
|-|-|
|Rejected |Status|