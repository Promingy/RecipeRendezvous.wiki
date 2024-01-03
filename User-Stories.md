# User Stories
## Users
### Sign Up
- As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
	- When I'm on the `/signup` page:
 		- I would like to be able to enter my email and preferred password on a clearly laid out form.
		- I would like the website to log me in upon successful completion of the sign-up form.
			- So that I can seamlessly access the site's functionality
	- When I enter invalid data on the signup form:
		- I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
		- So that I can try again without needing to refill forms that I entered valid data into. 

### Login
 - As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
	 - When I'm on the `/login` page:
	 - I would like to be able to enter my email and password on a clearly laid out form.
	 - I would like the website to log me in upon successful completion of the login form.
		 - So that I can seamlessly access the site's functionality
	- When I enter invalid data on the log-up form:
		- I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
		- So that I can try again without needing to refill forms I entered valid data into.

### Demo User
-   As an unregistered and unauthorized user, I would like an easy to find and clear button on both the  `/signup`  and  `/login`  pages to allow me to visit the site as a guest without signing up or logging in.
    -   When I'm on either the  `/signup`  or  `/login`  pages:
        -   I can click on a Demo User button to log me in and allow me access as a normal user.
            -   So that I can test the site's features and functionality without needing to stop and enter credentials.
           
### Log Out
-   As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
    -   While on any page of the site:
        -   I can log out of my account and be redirected to a page displaying recent FauxTweets.
            -   So that I can easily log out to keep my information secure.

## 1. Recipes
### Creating Recipes
 - As a logged in user, I want to be able to creating a new Recipe post
	 - When I'm on the `/new-recipe` page:
		 - I can fill out the form and submit my new recipe
			 - So that I can share my recipes with the world
### Viewing Recipes
 - As a logged in *or* logged out user, I want to be able to view recipes.
	- When I'm on the `/main` page:
		 - I can view recipes, that are broken up by category
	- As a logged in *or* logged out user, I want to be able to view a specific Recipe and it's associated comments/community-notes and ratings.
		- When I'm on the `/recipes/:recipeId` page:
			- I can view the content of the Recipe, as well as the associated comments/community-notes and ratings.
				- So that I can read and interact with the thoughts and memes of my friends/other-users and add my own thoughts to the comments/community-notes
### Updating Recipes
- As a logged in user, I want to be able to edit my Recipes by clicking an Edit button associated with the Recipe anywhere that the recipe appears.
	- When I'm on the `/main`, `/recipes/:recipeId`, or `/users/:id/recipes` pages:
		- I can click 'Edit' to make permanent changes to a Recipe that I have posted.
			- So that I can fix any errors / updates to my Recipes
### Deleting Recipes
- As a logged in user, I want to be able to delete my Recipes by clicking a Delete button associated with the Recipe anywhere that the Recipe appears.
	- When I'm on the `/main`,  `/recipes/:recipeId`, or `/users/id/recipes` pages:
		- I can click "Delete" to permanently delete a Recipe that I have posted.
			- So that when I no longer think a recipe is fitting for the site, I can easily remove it.

## 2. Reviews
### Creating Reviews 
- As a logged in user, I want to be able to post new Review.
	- When I'm on the `/recipes/recipe:id` page:
		- I should be able to click on the 'Submit' button.
		- I should be able to click on the 'Stars' to adjust my rating.
		- I can write and submit a new review on a recipe
			- So that I can share my review about the recipe.
### Viewing Reviews
- As a logged in *or* logged out user, I want to be able to view a selection of the most recent review on a Recipe.
	- When i'm on the `/recipes/recipe:id` page:
		- I can view the 15 most recently posted reviews.
			- so that I can read and interact with the thoughts of others
### Updating Reviews
- As a logged in user, I want to be able to edit my reviews by clicking an Edit button associated with the 'Review'
	- I can click "Edit" to make permanent changes to the reviews that I have posted.
		- So that I can fix any errors I make in my review.
### Deleting Reviews
- As a logged in user, I want to be able to delete my reviews by clicking a Delete button associated with the Review.
	- When I'm on the `/reviews/review:id` page:
	- I can click on "Delete" to permanently delete a Review that I have posted.
		- So that when I realize I shouldn't have publicly said something, I can easily remove it.