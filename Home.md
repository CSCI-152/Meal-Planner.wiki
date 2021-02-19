# Health Buff Meal Planning Website - CSCI 152 Spring 2021  
## Introduction
### 1.1 Purpose  
Health Buff is a meal planning website developed with ASP.NET that will help users build and maintain healthy habits. The website has a collection of diets that the user can choose from. This will cater recipe suggestions and search features to the user’s selected diet preferences. Users can create meal plans based on these suggested recipes.
### 1.2 Definitions  
* User - A person who can create account and use the website features  
* Macros - Macronutrients: 3 categories of calories - carbohydrates, protein, and fats  
* Basal Metabolic Rate (BMR) - estimation of a user’s caloric needs  
* Body Mass Index (BMI) - Used as an indicator of body fat   

## Requirements  
### 2.1 UI Requirements  
* Registration/Login  
* Navigation Bar  
The navigation bar shall be visible across all pages of the website 
### 2.2 Functional Requirements  
* **User Registration**  
_Description:_ The user shall be able to create a new account on the website by entering a username and password of their choosing. The user shall also complete an assessment during the registration that will get information from them: height, weight, age, sex, activity level. This information shall be used to calculate the user’s BMR.  
* **Diet Information**  
_Description:_ This page shall allow a new user to view information about the diets offered by the site and choose the one they would like by selecting them with a button. Selecting a diet will automatically filter the site’s recipes based on the selected preference. Users shall be able to return to this page at any time to change their diet preference.  
* **Meal Planning Page**  
_Description:_ User selected recipes will be available here. Recipes added will be sorted into different days and displayed as a calendar view. Calorie/macro averages for each day shall be calculated. Recipes for each day are visible by name/image but must be clicked on to view the full recipe. A shopping list of ingredients for the entire week of recipes shall be generated (maybe?), API call.  
* **Recipe Search Page**  
_Description:_ The search page calls the API and returns recipe image, name, and calories. Users shall be able to search recipes by entering keywords and filter results by selecting or deselecting predefined filter options. Users shall add recipes to their meal plan with a quick add button that does not require them to visit the recipe's main page. Recipes shown in search shall conform to the user selected diet plan.   
* **Individual Recipe Page**  
_Description:_ The API will be called to return image, recipe name, calories/macros/nutrients, ingredients list, and recipe directions. Users can add the recipe to their meal plan.  
* **Member Dashboard**  
_Description:_ The member dashboard shall only be visible to logged-in users and displays widgets of that user’s data. The user can navigate to other pages from these widgets by clicking on them.

![UML](https://i.imgur.com/tZA6SYU.png)

![WireFrame](https://i.imgur.com/QnoChEu.png)

![Architecture Diagram](https://i.imgur.com/EPl4NLs.png)