| ID | Test case                      | Description                                                                   | Requirements ID |   
|----|--------------------------------|-------------------------------------------------------------------------------|-----------------|
| 1  | testAddInventory               | add inventory with well-formed quantities                                     | UC_5            |
| 2  | testAddInventoryException      | add inventory with malformed quantities                                       | UC_5            |
| 3  | testMakeCoffee                 | make coffee, selecting the valid recipe and paying more than the coffee costs | UC_7            |   
| 4  | testAddARecipe                 | Given a coffee maker with one valid recipe.                                   | UC_2            |   
| 5  | testAddOnlyThreeRecipe         | add four different recipes to coffee maker                                    | UC_2            |   
| 6  | testAddDuplicate               | add duplicate name of recipes                                                 | UC_2            |   
| 7  | testDeleteRecipe               | try to delete a recipe                                                        | UC_3            |   
| 8  | testRemoveDeletedRecipe        | delete a deleted recipe                                                       | UC_3            |   
| 9  | testEditRecipe                 | Edit a recipe                                                                 | UC_4            |  
| 10 | testEditNotInList              | Edit a recipe that not in a list                                              | UC_4            |  
| 11 | testCheckInventory             | Check item in inventory                                                       | UC_6            |   
| 12 | testPurchaseBeverage           | Purchase a coffee with enough maker                                           | UC_7            |   
| 13 | testMakeWithNotEnoughInventory | Make a coffee when not enough inventory to make coffee                        | UC_7            | 
| 14 | testMakeWithNotEnoughMoney     | Make a coffee when user doesn't has enough money to paid a beverage           | UC_7            |