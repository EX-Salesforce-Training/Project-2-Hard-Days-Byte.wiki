### API Name: Inventory__c
|Label |Api Name |Data Type |Notes|
|------|---------|----------|-----|
|Featured | Featured__c | Checkbox | Checked if Asteria has deemed it worthy||
|Inventory Name |Name |Auto Number ||
|InventorySelfLookup |InventorySelfLookup__c |Lookup(Inventory) ||
|Item Price |Item_Price__c |Formula(Currency) |Calculates the Inventory item's price based on the formula: Unit_Price__c * Weight__c.|
|Item Price (Text) |Item_Price_Text__c |Formula (Text) |Displays the value of Item_Price__c as a text field that abbreviates prices based on the following criteria: Under $10,000,000 divides by 1,000 and displays with 'K', $10,000,000 or higher divides by 1,000,000 and displays with 'MM'.|
|Mining Site |Mining_Site_List__c |Picklist |Allows using a picklist to select the Mining Site (an asteroid) where the item was extracted; I preferred this over using the Mining_Site__c lookup.|
|Mining Site |Mining_Site__c |Lookup(Mining Site) ||
|Mothership |Mothership__c |Lookup(Mothership) |The Mothership where the Inventory is being stored; Asteria currently only has one Mothership.|
|Number of Orders |Number_Of_Orders__c |Roll-Up Summary (COUNT Purchase Orders) |Must be '0' in order to create a new Purchase Order for the item|
|Ore Type |Ore_Type__c |Picklist |Determines which of the following items the Inventory records represents: Diamond, Gold, Silver, Platinum, Iridium, Palladium, Rhodium.|
|Product |Product__c |Lookup(Product) |A lookup to the Product record that represents the Ore_Type__c of the Inventory item; this allows Inventory price information to be stored in a Price Book.|
|Rejected |Rejected__c |Checkbox |A custom process sets this field to 'true' if an Inventory record is rejected during the approval process; rejected items cannot be added to a Purchase Order.|
|Status |Status__c |Picklist |A custom process submits new Inventory records for approval, changing their status from 'New' to 'Pending', and then 'Approved' once they are approved (Purchase Order can't be created from an Inventory record until its status is 'Approved').|
|Unit Price |Unit_Price__c |Picklist |The per-unit price for an Inventory item, based on the Ore Type|
|Weight |Weight__c |Number(18, 0) |The weight of the ore in the Inventory record; combines with the unit price to calculate the item price.|
|Weight: Rejected |Weight_Rejected__c |Number(18, 0) |If an Inventory record is rejected during the approval process, a custom process checks the 'Rejected__c' checkbox to true, changes its weight to 0 and moves the value to the 'Weight: Rejected field' (this ensures that rejected items are not included in the summary fields of the Inventory tab's Kanban display).