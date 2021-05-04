# Health Buff Meal Planning Website - CSCI 152 Spring 2021  
## 1 Introduction
### 1.1 Purpose  
Health Buff is a meal planning website developed with ASP.NET that will help users build and maintain healthy habits. The website has a collection of diets that the user can choose from. This will cater recipe suggestions and search features to the user’s selected diet preferences. Users can create meal plans based on these suggested recipes and track nutrient intake using charts, graphs, and data totaled from consumed meals.
### 1.2 Definitions  
* User - A person who can create an account and use the website features  
* Macros - Macronutrients: 3 categories of calories - carbohydrates, protein, and fats  
* Basal Metabolic Rate (BMR) - estimation of a user’s caloric needs  
* Body Mass Index (BMI) - Used as an indicator of body fat
* Diet - premade groupings of suggested meals that follow a specific health related goal (weight loss, muscle gain, life longevity, etc.)    

## 2 Description

### 2.1 Application Components

The software, using API.NET Core 5.0, utilizes a MVC (Model View Controller) approach to allow the User to interface with the software itself, the remote API, and the Database running MS SQL.

![Architecture Diagram](https://i.imgur.com/EPl4NLs.png)

### 2.1.1 User

The user registers a username, password, and email address with the database to access the web-based application. Recipes are accessed via the Spoonacular Remote API.

### 2.1.2 Spoonacular Remote API

This API allows the web app to remotely pull recipes belonging to various diet plans, including an assortment of nutrition values and terminology.

### 2.1.3 Database

The Database uses SQL to track personal user information, personalized nutrition intake information, premade diet plans and their associated meals and suggested meal planning, and custom recipes.

## 3 Requirements  
### 3.1 UI Requirements Overview
* Registration
* Login
* Remember Me
* User preferences
* Graphs
* Dashboard
* Navigation Bar (visible across all pages of the website)
* Personal nutrition tracker
* Search bar
* Diet selection
* View current diet (diet/meal planning)
* View Nutrition Definitions
* Logout

### 3.2 UI Elements

**Login Screen** --- _ID_: Login
> * Function: Allows the user to login to the app. 
> * Dependencies: None

**Registration Screen** --- _ID_: Register
>> * Function: Allows the user to register an account to use the app. 
>> * Dependencies: Login

**Dashboard** --- _ID_: Dashboard
>> * Function: An overview of information and navigational links the user can use as a hub for their meal planning.
>> * Dependencies: Login, Graphs

**Navigation Bar** --- _ID_: Navigation
>> * Function: A persistent area of the interface that allows the user to traverse various pages and areas of the app. Also includes the Logout feature.
>> * Dependencies: Login

**User Preferences** --- _ID_: Preferences
>>> * Function: Allows the user modify their account details (name, email, password, etc.) 
>>> * Dependencies: Dashboard

**Nutrition Tracker** --- _ID_: Tracker
>>> * Function: Lets the user see their accumulated totals of various nutrition elements, such as fat, carbs, etc. Also displays this information in different methods such as graphs, pie charts, percentage of daily goals, etc.
>>> * Dependencies: Dashboard, Graphs

**Search Bar** --- _ID_: Search
>>> * Function: A search bar the user can type terms into to look up recipes, definitions and terms, and diet types.
>>> * Dependencies: Dashboard

**Diet Selection** --- _ID_: Diet Select
>>> * Function: Displays a list of available diets to choose from.
>>> * Dependencies: Dashboard

**View Current Diet** --- _ID_: Diet View
>>> * Function: Shows the user their currently selected diet, a list of meals it includes, and targeted nutritional goals including daily intake totals and values. 
>>> * Dependencies: Dashboard, Diet Select

**View Nutrition Definitions** --- _ID_: Definitions
>>> * Function: Provides a small wiki of nutritional definitions and terms the user can refer to for clarification on particular diets and their specifics 
>>> * Dependencies: Dashboard

**User Logout** --- _ID_: Logout
>>> * Function: Logs the user out of the web app. 
>>> * Dependencies: Dashboard

### 3.3 Functional Requirements Overview  
* User Registration  
* Login  
* Remember Me  
* Diet Information  
* Recipe Search  
* Meal Planner  
* Macro Graph  
* Member Dashboard  

### 3.4 Functional Requirements  

**User Registration** --- _ID_: FR1  
> * Description: The user will create a new account on the website by entering their email, a password (6<= number of password characters <= 100), height in centimeters, weight in kilograms, birthdate, sex. This updates their data in the UserModel. Users shall log in with email and password. After completion the website shall redirect the user to the Diet Information page.  
> * Dependencies: None  
 
**Login** --- _ID_: FR2
> * Description: Users shall log in with email and password that was set during registration.  
> * Dependencies: FR1

**Remember Me** --- _ID_: FR2.1
> * Description: Users shall be able to auto login when remember me is checked.  
> * Dependencies: FR2

**Diet Information** --- _ID_: FR3
>> * Description: Users must be logged in to view this page. This page allows a new user to view nutritional information about the diets offered by the site. They may choose from the site's list the diet they want by selecting the diet with the "Select Diet" button. Selecting a diet automatically filters recipes in "Search Recipes" based on that diet's constraints. These constraints vary based on each diet and are explained in the Diet Information page. Selecting a diet will set the user's "Diet Preference" on their profile page if it is currently blank, or update it if it is not blank. Users can return to this page at any time to change their diet preference. The diets offered are: Ketogenic, Vegetarian, Lacto Vegetarian, Ovo Vegetarian, Vegan, Pescatarian, Paleo, Primal, Whole30. A user is not required to select a diet to use the rest of the site's functionality.  
>> * Dependencies: FR2, API

* **Recipe Search** --- _ID_: FR4  
>> * Description: Users must be logged in to view this page. If the user selected a diet on the "Diet Information" page, this restriction shall automatically be applied to the search. Else, this shall be left blank. User's shall have the option to filter their search request further by selecting intolerances from a dropdown menu. They may select up to 7 intolerances at once to filter search results by. Users can restrict the search results more by specifying a minimum and maximum number of calories, fats, proteins, and carbs a returned recipe can have. All restrictions imposed on the search (diet restriction, intolerances) can be removed by selecting the "Ignore Personal Preferences." Search results shall display recipe name and image.
>> * Dependencies: API  

* **Meal Planner** --- _ID_: FR5
>> * Description: Users must be logged in to view this page. User selected recipes will be available here. Recipes added will be sorted into different days and displayed as a calendar view. Calorie/macro averages for each day shall be calculated. Recipes for each day are visible by name/image but must be clicked on to view the full recipe.  
>> * Dependencies: API
 
* **Macro Graph** --- _ID_: FR6  
> * Description: Users must be logged in to view this page. The Macro Graph display's the user's total macros in grams for the current day separated by macro type: Protein, Carbohydrates, Fats. The data source for the macros is the user's meal plan. If the user does not have any data in their meal plan for the current day, the macro graph shall be hidden from view.  
> * Dependencies: FR5

* **Member Dashboard** --- _ID_: FR7  
> * Description: User must be logged in to view this page. The Dashboard shall display the user's recipes from their meal planner (FR5) for the current day. If there are no meals the planner shall be blank. The Macro Graph shall also be displayed here when there is data available in the meal planner.
> * Dependencies: FR5, FR6

### 3.5 Non-Functional Requirements

**NFR1** --- _ID_: Performance
* Description: Requesting data from the API or the SQL database shouldn't take more than a few seconds to populate a page with data, such as recipe lists or personally tracked nutrition data.

**NFR2** --- _ID_: Password Recovery
* Description: A user should be given the ability to retrieve or reset a lost or forgotten password.

**NFR3** --- _ID_: Screen Scaling
* Description: The app should scale appropriately depending on what device the user is using to access it. This includes mobile browsers such as iPhone's Safari browser, or various Android browsers.

### 3.6 Security Requirements

## 4 Project Timeline

![Timeline](https://i.imgur.com/wO47Wnd.png)

## 5 Diagrams

### 5.1 Use Case

![UML](https://i.imgur.com/tZA6SYU.png)

### 5.2 Wireframes

![WireFrame](https://i.imgur.com/QnoChEu.png)

![WireFrame2](https://i.imgur.com/GA5dEJo.png)

![WireFrame3](https://i.imgur.com/xKa4Vc3.png)

![Recipe Search](https://user-images.githubusercontent.com/70241021/116947567-f93f9200-ac31-11eb-868d-dbe284e5f737.png)  

![Recipe Search - Single Recipe Page](https://user-images.githubusercontent.com/70241021/116947548-f2188400-ac31-11eb-80fb-3dd6deba4805.png)  

![image](https://user-images.githubusercontent.com/70241021/116950434-d6b17700-ac39-11eb-8886-f50339b0c662.png)  

## 6 HIPs-CURES

### What real-world problem is our website solving?
* Meal Planner lets people find out healthy meals and add to their day plans by looking up from our wide range of recipes. According to the World Health Organization (2016), there are around 2 billion adults overweight, of those 650 million are considered to be affected by obesity (BMI ≥30 kg/m²). That equates to 39% (39% of men and 40% of women) of adults aged 18 or over who were overweight, with 13% obese.
* This is a problem that can be solved by eating healthy and balanced meals. Meal Planner Allows everyone to make an account and look up healthy recipes to improve the diet quality of every individual. The various diet options provided in the meal planning section provide enough information on every kind of diet available so the user can know what they need and which diet will be most suitable for them. Also, if the user is allergic to any ingredient, they can use our advance search function to filter out meals without that ingredient. All in all, registering to our website and eating healthy meals can save the user from obesity and increase their life span. 
