| ID | Test case                      | Description                                                                   | Requirements ID |   
|----|--------------------------------|-------------------------------------------------------------------------------|-----------------| 
| 1  | testAddARecipe                 | Given a coffee maker with one valid recipe.                                   | UC_2            |   
| 2  | testAddOnlyThreeRecipe         | add four different recipes to coffee maker                                    | UC_2            |   
| 3  | testAddDuplicate               | add duplicate name of recipes                                                 | UC_2            |   
| 4  | testDeleteRecipe               | try to delete a recipe                                                        | UC_3            |   
| 5  | testRemoveDeletedRecipe        | delete a deleted recipe                                                       | UC_3            |   
| 6  | testEditRecipe                 | Edit a recipe                                                                 | UC_4            |  
| 7  | testEditNotInList              | Edit a recipe that not in a list                                              | UC_4            |  
| 8  | testAddInventory               | add inventory with well-formed quantities                                     | UC_5            |
| 9  | testAddInventoryException      | add inventory with malformed quantities                                       | UC_5            |
| 10 | testCheckInventory             | Check item in inventory                                                       | UC_6            |   
| 11 | testMakeCoffee                 | make coffee, selecting the valid recipe and paying more than the coffee costs | UC_7            |  
| 12 | testPurchaseBeverage           | Purchase a coffee with enough maker                                           | UC_7            |   
| 13 | testMakeWithNotEnoughInventory | Make a coffee when not enough inventory to make coffee                        | UC_7            | 
| 14 | testMakeWithNotEnoughMoney     | Make a coffee when user doesn't has enough money to paid a beverage           | UC_7            |