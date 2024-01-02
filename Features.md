

# Features List
## Recipes

 - C
	 - Users should be able to Create new recipes
 - R
	 - Users should be able to View all publicly created recipes
 - U
	 - Users should be able to Update recipes that they've created
 - D
	 - Users should be able to Delete recipes that they've created

## Reviews
- C
	- Users should be able to Create new reviews on a recipe
- R
	- Users should be able to View all reviews for a recipe
- U
	- Users should be able to Update their reviews
- D
	- Users should be able to Delete their reviews

## Additional Features (Not Required, Not Ordered)
### Your Recipe Box
- Users should be able to save a recipe and have it automatically added to their 'Recipe Box'
- Users should be able to remove a recipe from their recipe box
- Users should be able to view the recipes in their recipe box

### Share
A recipe should have a share button (react-share, if approved) that pulls up a pop up with various platforms for the user to share to. Clicking one of the buttons should open a blank tab (courtesy of react-share) for the user to login and share the link to

The popup should also have the option to save the link to the clipboard

### User Profiles
Clicking on a Recipe Posters Name should bring you to their page, listing their name, profile pic, description and all of their recipes, 

### OAuth
Allows users to login through things like google... I think

### Folders
When a user clicks 'Save', the recipe is saved to the Recipe Box like normal. However, a modal also pops up with a list of folders created by the user with the ability for the user to add the recipe to those folders

- User can view all recipes saved to a specific folder by navigating to that folder
- User can add recipes to a folder at the time of saving that recipe
- Users can remove recipes from a folder

### Search
- Users should be able to use the search bar,  with auto-complete and thumbnails