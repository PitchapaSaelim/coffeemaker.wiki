| ID | Test case | Description | Expected Result |
|-------|-------|-------|-------|
|1|  testRecipeCanAdded |  Test that the valid recipes can be added. | Recipes have been added. |
|2| testOnlyThreeRecipesCanAdded | Test that only three recipes can be added. | Cannot add more than three recipes. |
|3| testMustHaveUniqueNameInRecipe | Test that the recipe must not have duplicate names. | Cannot add the duplicate name of the recipe. |
|4| testPriceMustBeInteger | Test that the price must be an integer. | String prices cannot be set. |
|5| testRecipesCanDeleted | Test that the recipe can be deleted. | Return the name of the recipe that was deleted. |
|6| testReturnNullWhenRecipesCannotDeleted | Test that the recipe cannot be deleted.| Return null. | 
|7| testRecipeCanEdited | Test that the recipe can be edited. | Return the name of the recipe that was edited. |
|8| testAfterEditedNameCannotBeChanged | Test that after edited the recipe, the name cannot be changed. | The name of the recipe remains the same after editing. |
|9| testAmtCoffeeCanAddedInInventory | Test that the amount of coffee can be added to the inventory. | The amount of coffee has been added. |
|10| testAmtMilkCanAddedInInventory | Test that the amount of milk can be added to the inventory. | The amount of milk has been added. |
|11| testAmtSugarCanAddedInInventory | Test that the amount of sugar can be added to the inventory. | The amount of sugar has been added. |
|12| testAmtChocolateCanAddedInInventory | Test that the amount of chocolate can be added to the inventory. | The amount of chocolate has been added. |
|13| testAmtCanOnlyAddedWithPositiveIntegerInInventory | Test that the amount can be only added with positive integer. | Cannot add the amount with a negative integer.|
|14| testInventoryCanChecked | Test that the amount of the ingredients can be added. | Get the updated details of the inventory. |
|15| testBeverageCanPurchased | Test that the ingredients were reduced to make coffee and money was deducted from the price. | The number of ingredients is reduced properly and receive the correct change.|
|16| testInventoryUpdatedWhenPurchased | Test that the ingredients were reduced and updated inventory when making coffee. | Get the updated details of the inventory. |
