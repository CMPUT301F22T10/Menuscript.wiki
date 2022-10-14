Link to the [full image](https://raw.githubusercontent.com/CMPUT301F22T10/Menuscript/master/doc/ui_mockup_draft2.jpg)

# Main Menu 
![image](https://user-images.githubusercontent.com/90159688/195718442-878a61c1-e1d3-45a1-9266-f90765401b52.png) 

# View Ingredients 
![image](https://user-images.githubusercontent.com/90159688/195720764-781ed198-5efa-48f4-a45b-63a1ea468b11.png)
* Scrollable list of ingredient, initially empty until user inputs some ingredients. Icon top left of list opens view to select sort options, when closed will reload the desired sorted list. 
* Click on individual ingredient names to open new activity view of ingredient details. Count indicates the amount of units they have in storage (0 = none).(Suggested change: slide ingredient to left to delete instead of delete button on ingredient details page.
### User Story Points Covered 
US 01.01.01
As a meal planner, I want to add an ingredient, with a brief description, best before date, location, amount, unit, and ingredient category.

US 01.02.01
As a meal planner, I want to view an ingredient and its details.

US 01.03.01

As a meal planner, I want to edit the details of an ingredient.

US 01.04.01
As a meal planner, I want to delete an ingredient.

US 01.05.01
As a meal planner, I want to see a list of my ingredients.

US 01.06.01
As a meal planner, I want to sort the list of ingredients by description, best before date, location, and ingredient category.

# View Recipes
![image](https://user-images.githubusercontent.com/90159688/195721888-e967a97c-d013-4b29-a41d-ffc683b2583b.png)
* Scrollable list of existing recipes, top left icon to open view to select sort options. (Suggested change: recipes list only displays recipe name)
* Click and drag recipe name to the right to open delete recipe option. 
* Click on recipe name to open dialog fragment display of recipe details (Suggested change: use new activity instead of dialog fragment.)
### User Story Points Covered
US 02.04.01
As a meal planner, I want to view a recipe and its details.

US 02.05.01
As a meal planner, I want to edit the details of a recipe, including the ingredients.

US 02.06.01
As a meal planner, I want to delete a recipe.

US 02.07.01
As a meal planner, I want to see a list of my recipes.

US 02.08.01
As a meal planner, I want to sort the list of recipes by title, preparation time, number of servings, or recipe category.
# View Meal Plan

## Add/Edit Recipe
![image](https://user-images.githubusercontent.com/90159688/195723054-30ba3106-80fa-4a27-af52-0808af9b64e4.png)
* selecting plus button goes to View Ingredients list, where user can select an existing ingredient to add or create a new ingredient (and then add to recipe)
* clicking on any of the details (photo, recipe name, prep time etc) allows user to input a new one (displays edittext view, or prompt to select an image file)
### User Story Points Covered
US 02.01.01
As a meal planner, I want to add a recipe, with title, preparation time, number of servings, recipe category, comments, photograph, and list of ingredients.

US 02.02.01
As a meal planner, I want to add an ingredient to a recipe, with a brief description, amount, unit, and ingredient category.

US 02.03.01
As a meal planner, I want to delete an ingredient from a recipe.

![image](https://user-images.githubusercontent.com/90159688/195718931-6e702bf0-3790-45df-8130-18bd506bc12b.png)
* App assumes one existing meal plan at a time, creating new meal plan replaces old one. (Suggested change: go directly to meal plan display, add button instead for user to create new meal plan)
* Ingredient and recipes displays number of servings as multiplier
### User Story Points Covered
US 03.01.01
As a meal planner, I want to make a meal plan, for several upcoming days of meals, based on choosing from my recipes or individually from my ingredient storage.


## Add Ingredient and Add Recipe to Meal Plan
![image](https://user-images.githubusercontent.com/90159688/195724501-060b29bb-21f6-47e7-9791-cc77e4820adf.png)
![image](https://user-images.githubusercontent.com/90159688/195719872-22d02ee4-5eb8-4bff-bd29-90a722a831ef.png)
* Ingredient and reciple selects existing items from user's recipe and ingredient list, if they want to add a new one, reuse the add new recipe and add new ingredient activities. 
* selecting quantity multiplies the existing unit for ingredients whether that be lbs, tbsp, mg, ect (Unit stays consistent for the same ingredients unless user for example enters in two ingredients called sugar, one measured in grams, one measured in cups). Selecting servings for recipes scales the existing recipe's ingredients (eg. Selected recipe asks for 4 cups of flour to make two servings of cake, user selects 1 serving in meal plan, that means two cups of flour is added to shopping list if user has 0/cups in ingredient list).

### User Story Points Covered
US 03.02.01
As a meal planner, I want to scale my recipes to adjust the number of servings for the meal plan.

# Shopping List
![image](https://user-images.githubusercontent.com/90159688/195726093-befe64eb-c2a0-412c-9639-ccb6d49a6e5d.png)
* Displays an ingredient list generated from count/unit from what they have in storage (User edits this through View Ingredients) and what they need for their meal plan. Click on ingredient names to view details. 
* Top left icon opens option to view desired sorted list. 
* User checks off boxes of the ingredients they have aquired, then clicks confirm to add quantities to their storage (the count for existing ingredients are updated). When they return to their shopping list after selecting confirm, the shopping list should be updated to have included those ingredients, in other words if they aquired the needed amount the ingredient should no longer appear.
### User Story Points Covered
US 04.01.01
As a meal planner, I want to view a shopping list of ingredients that I need to buy, based on my ingredient storage and meal plan.

US 04.02.01
As a meal planner, I want each ingredient on the shopping list to show its description, amount, unit, and ingredient category.

US 04.03.01
As a meal planner, I want to sort the shopping list of ingredients by description or  category.

US 04.04.01
As a meal planner, I want to note that I have picked up an ingredient on the shopping list.

US 04.05.01
As a meal planner, I want to add ingredients I have picked up to my ingredient storage, reminding me to complete details like location, actual amount, and unit.

 

