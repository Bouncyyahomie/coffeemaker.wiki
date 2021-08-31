| ID | Test case                      | Description                                                                   | Requirements ID |   
|----|--------------------------------|-------------------------------------------------------------------------------|-----------------| 
| 1  | testAddARecipe                 | Given a coffee maker with one valid recipe.                                   |  UC2            |   
| 2  | testAddOnlyThreeRecipe         | add four different recipes to coffee maker                                    |  UC2            |   
| 3  | testAddDuplicate               | add duplicate name of recipes                                                 |  UC2            |   
| 4  | testDeleteRecipe               | try to delete a recipe                                                        |  UC3            |   
| 5  | testRemoveDeletedRecipe        | delete a deleted recipe                                                       |  UC3            |   
| 6  | testEditRecipe                 | Edit a recipe                                                                 |  UC4            |  
| 7  | testEditNotInList              | Edit a recipe that not in a list                                              |  UC4            |  
| 8  | testAddInventory               | add inventory with well-formed quantities                                     |  UC5            |
| 9  | testAddInventoryException      | add inventory with malformed quantities                                       |  UC5            |
| 10 | testCheckInventory             | Check item in inventory                                                       |  UC6            |   
| 11 | testMakeCoffee                 | make coffee, selecting the valid recipe and paying more than the coffee costs |  UC7            |  
| 12 | testPurchaseBeverage           | Purchase a coffee with enough maker                                           |  UC7            |   
| 13 | testMakeWithNotEnoughInventory | Make a coffee when not enough inventory to make coffee                        |  UC7            | 
| 14 | testMakeWithNotEnoughMoney     | Make a coffee when user doesn't has enough money to paid a beverage           |  UC7            |