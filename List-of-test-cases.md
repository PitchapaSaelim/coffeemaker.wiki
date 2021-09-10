# Test Cases for CoffeeMaker Class
| Test Case ID | Test case | Description | Expected Result |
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
|17| testMakeCoffeeWhenIngredientsNotEnough | Test that coffee can't make if the ingredients are not enough. | Get the change equal to the money paid. |
|18| testMakeCoffeeWhenRecipeIsNull | Test that the recipe cannot be selected if it does not exist in the system. | Get the change equal to the money paid. |
|19| testPurchasedBeverageWithNotEnoughMoney | Test that can't make coffee with not enough money for the price. | Get the change equal to the money paid. |

# Test Cases for Inventory Class
| Test Case ID | Test case | Description | Expected Result |
|-------|-------|-------|-------|
|20| testSetChocolateWithPositiveInteger | Test that the positive integer can be set to the amount of chocolate. | The amount of chocolate has been set. |
|21| testSetChocolateWithNegativeInteger | Test that the negative integer cannot be set to the amount of chocolate. | Get the default amount of chocolate. |
|22| testCanAddChocolateWithPositiveInteger | Test that the positive integer can be added to the amount of chocolate. | The amount of chocolate has been added. |
|23| testAddChocolateMustBeInteger | Test that the only positive integer can be added to the amount of chocolate. | String amount cannot be set. |
|24| testCannotAddChocolateWithNegativeInteger | Test that the negative integer cannot be added to the amount of chocolate. | Cannot add the amount of chocolate. |
|25| testSetSugarWithPositiveInteger | Test that the positive integer can be set to the amount of sugar. | The amount of sugar has been set. |
|26| testSetSugarWithNegativeInteger | Test that the negative integer cannot be set to the amount of sugar. | Get the default amount of sugar. |
|27| testCanAddSugarWithPositiveInteger | Test that the positive integer can be added to the amount of sugar. | The amount of sugar has been added. |
|28| testAddSugarMustBeInteger | Test that the only positive integer can be added to the amount of sugar. | String amount cannot be set. |
|29| testCannotAddSugarWithNegativeInteger | Test that the negative integer cannot be added to the amount of sugar. | Cannot add the amount of sugar. |
|30| testSetCoffeeWithPositiveInteger | Test that the positive integer can be set to the amount of coffee. | The amount of coffee has been set. |
|31| testSetCoffeeWithNegativeInteger | Test that the negative integer cannot be set to the amount of coffee. | Get the default amount of coffee. |
|32| testCanAddCoffeeWithPositiveInteger | Test that the positive integer can be added to the amount of coffee. | The amount of coffee has been added. |
|33| testAddCoffeeMustBeInteger | Test that the only positive integer can be added to the amount of coffee. | String amount cannot be set. |
|34| testCannotAddCoffeeWithNegativeInteger | Test that the negative integer cannot be added to the amount of coffee. | Cannot add the amount of coffee. |
|35| testSetMilkWithPositiveInteger | Test that the positive integer can be set to the amount of milk. | The amount of milk has been set. |
|36| testSetMilkeWithNegativeInteger | Test that the negative integer cannot be set to the amount of milk. | Get the default amount of milk. |
|37| testCanAddMilkWithPositiveInteger | Test that the positive integer can be added to the amount of milk. | The amount of milk has been added. |
|38| testAddChocolateMustBeInteger | Test that the only positive integer can be added to the amount of milk. | String amount cannot be set. |
|39| testCannotAddMilkWithNegativeInteger | Test that the negative integer cannot be added to the amount of milk. | Cannot add the amount of milk. |
|40| testCoffeeIsNotEnough | Test that the amount of the coffee is not enough to make a coffee. | Cannot make a coffee. |
|41| testSugarIsNotEnough | Test that the amount of sugar is not enough to make a coffee. | Cannot make a coffee. |
|42| testChocolateIsNotEnough | Test that the amount of the chocolate is not enough to make a coffee. | Cannot make a coffee. |
|43| testMilkIsNotEnough | Test that the amount of milk is not enough to make a coffee. | Cannot make a coffee. |

# Test Cases With Mock Object
| Test Case ID | Test case | Description | Expected Result |
|-------|-------|-------|-------|
|44| testBeverageCanPurchasedWithMockObject | Test that the ingredients were reduced to make coffee and money was deducted from the price and getRecipes() is called. | The number of ingredients is reduced properly and receive the correct change and getRecipes() will be invoked at least 1 time. |
|45| testInventoryUpdatedWhenPurchasedWithMockObject | Test that the ingredients were reduced and updated inventory when making coffee and getRecipes() is called. | Get the updated details of the inventory and getRecipes() will be invoked at least 1 time. |
|46| testMakeCoffeeWhenIngredientsNotEnoughWithMockObject | Test that coffee can't make if the ingredients are not enough and getRecipes() is called. |  Get the change equal to the money paid and getRecipes() will be invoked at least 1 time. |
|47| testMakeCoffeeWhenRecipeIsNullWithMockObject | Test that the recipe cannot be selected if it does not exist in the system and getRecipes() is called. | Get the change equal to the money paid and getRecipes() will be invoked at least 1 time. |
|48| testPurchasedBeverageWithNotEnoughMoneyWithMockObject | Test that can't make coffee with not enough money for the price and getRecipes() is called. | Get the change equal to the money paid and getRecipes() will be invoked at least 1 time. |