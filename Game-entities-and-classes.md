The game has the following classes:   
Persistence manager: loads data from save file nad populates the intersted entities with the relevant information, for example: level manager gets a list of finished levels (battles and events), party manager gets a list of warriors and inventory, and also saves those back to the save file.   
Level Manager: handles what happens when the player selects a level by creating a battle ground and battle manager if it is a battle level or playing the desired sequence if it's an event or just displays the shop.   
Battle manager: decides turn order, victory or loss, what happens after battle, drops and spoils.
Warrior: contains the data for the warrior class and also the logic to do actions.   
Tile.   
 