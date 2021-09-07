| ID | Test case                      | Description                                                                   | Requirements ID |   
|----|--------------------------------|-------------------------------------------------------------------------------|-----------------| 
| 1  | testAddARecipe                 | Given a coffee maker with one valid recipe.                                   |  UC2            |   
| 2  | testAddOnlyThreeRecipe         | add four different recipes to coffee maker                                    |  UC2            |   
| 3  | testAddDuplicate               | add duplicate name of recipes                                                 |  UC2            |   
| 4  | testDeleteRecipe               | try to delete a recipe                                                        |  UC3            |   
| 5  | testRemoveDeletedRecipe        | delete a deleted recipe                                                       |  UC3            |  
| 6  | testDeleteNothing              | delete a recipe but don't have any recipe in coffee maker                     |  UC3            |                              
| 7  | testEditRecipe                 | Edit a recipe                                                                 |  UC4            |  
| 8  | testEditNotInList              | Edit a recipe that not in a list                                              |  UC4            |  
| 9  | testAddInventory               | add inventory with well-formed quantities                                     |  UC5            |
| 10 | testAddInventoryException      | add inventory with malformed quantities                                       |  UC5            |
| 11 | testCheckInventory             | Check item in inventory                                                       |  UC6            |   
| 12 | testMakeCoffee                 | make coffee, selecting the valid recipe and paying more than the coffee costs |  UC7            |    
| 13 | testMakeWithNotEnoughChocolate | Make a coffee when not enough not enough chocolate                            |  UC7            |
| 14 | testMakeWithNotEnoughCoffee    | Make a coffee when not enough not enough coffee                               |  UC7            |
| 15 | testMakeWithNotEnoughSugar     | Make a coffee when not enough not enough sugar                                |  UC7            |
| 16 | testMakeWithNotEnoughMilk      | Make a coffee when not enough not enough milk.                                |  UC7            | 
| 17 | testMakeWithNotEnoughMoney     | Make a coffee when user doesn't has enough money to paid a beverage           |  UC7            |
| 18 | testMakeWithNull               | Make a coffee when doesn't have recipe in coffeemaker                         |  UC7            |