# Main Menu 
![image](https://user-images.githubusercontent.com/90159688/195718442-878a61c1-e1d3-45a1-9266-f90765401b52.png) 
# View Ingredients 
![image](https://user-images.githubusercontent.com/90159688/195720764-781ed198-5efa-48f4-a45b-63a1ea468b11.png)
* Scrollable list of ingredient, initially empty until user inputs some ingredients. Icon top left of list opens view to select sort options, when closed will reload the desired sorted list. 
* Click on individual ingredient names to open new activity view of ingredient details. 
# View Recipes
![image](https://user-images.githubusercontent.com/90159688/195721888-e967a97c-d013-4b29-a41d-ffc683b2583b.png)
* Scrollable list of existing recipes, top left icon to open view to select sort options. (Suggested change: recipes list only displays recipe name)
* Click on recipe name to open dialog fragment display of recipe details (Suggested change, use new activity instead of dialog fragment.)
# View Meal Plan
![image](https://user-images.githubusercontent.com/90159688/195718931-6e702bf0-3790-45df-8130-18bd506bc12b.png)
* App assumes one existing meal plan at a time, creating new meal plan replaces old one. (Suggested change: go directly to meal plan display, add button instead for user to create new meal plan)
* Ingredient and recipes displays number of servings as multiplier
## Add Ingredient and Add Recipe to Meal Plan
![image](https://user-images.githubusercontent.com/90159688/195719827-bdcce65e-8840-4015-b70e-27c91e5725d0.png)
![image](https://user-images.githubusercontent.com/90159688/195719872-22d02ee4-5eb8-4bff-bd29-90a722a831ef.png)
* Ingredient and reciple selects existing items from user's recipe and ingredient list, if they want to add a new one, reuse the add new recipe and add new ingredient activities. 
* selecting number of servings multiplies the count/unit for ingredients, selecting servings for recipes scales the existing recipe. (Suggested change: servings to quantity for ingredients). 

