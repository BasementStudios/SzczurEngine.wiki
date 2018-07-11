[ Equipment ] 

//There are 2 types of equipment items: 

//1. UsableItem - items that don't have specified slot (like armor or weapon) and can be used. 

//2. WearableItem - items that have specified slot e.g. rings, amulets, armor or weapon. They should always have 2 callbacks //on putting them on and taking them off. 

Methods: 

    // Get UsableItem created in JSON file
    // Warning!!! in case of both Usable and Wearable items you can't use the same variable twice or more e.g. if you want 
    // to add 2 UsableItems you need to call getUsableItem for each one 
    > UsableItem* getUsableItem(string nameId);

    // Get WearableItem created in JSON file
    > WearableItem* getWearableItem (string nameId);

    // Add UsableItem (returns false if couldn't add to equipment) 
    > bool addUsableItem(UsableItem* item);

    > void addUsableItem(UsableItem* item);

    // return table of all item's nameIds (Wearable and Usable items)
    >sol::table getItemTable()

    //returns number of free slots for UsableItems
    > int getFreeSlotsAmount()

    // change number of available slots for UsableItems (max 20)
    > void resizeSlots(int newCapacity)

    // returns number of available slots for UsableItems
    > int getSlotsAmount()

    // change limit of selected rings
    > void setSelectedRingsLimit(int newLimit)

    // returns status of item replacing (NOT_REPLACED, REPLACED or WAITING)
    > statusOfEq getLastChangeStatus()

    > void closeEquipment()

    > void openEquipment()

    > bool isEquipmentOpen()

    // removes one item with given nameId
    > bool removeItem(string nameId)

    // removes given amount of items
    > bool removeItem(string nameId, int amount)

    // removes specific item
    > bool removeItem(UsableItem* item)

    // removes all items with given nameId
    > bool removeAllItems(string nameId)

    // checks if we have one item with given nameId
    > bool hasItem(string nameId)

    // checks if we have given amount of items
    > bool hasItem(string nameId, int amount)

    // checks if our chosen amulet have given nameId
    > bool hasChosenAmulet(string nameId)

    // checks if our armor have given nameId
    > bool hasArmor(string nameId)

    // checks if our weapon have given nameId
    > bool hasWeapon(string nameId)

    // uses item with given nameId if successfull returns true
    > bool useItem(string nameId)