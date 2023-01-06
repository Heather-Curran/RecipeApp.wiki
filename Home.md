#Welcome to the Recipe-App wiki!

## Instructions on use
The app is simple to use.
You open at the homepage and are greeted with your nav bar and a welcome banner.
You have a choice of three options on the nav bar and a search bar off to the right side(WIP)

### Home
This will return you to the home page of the application

### Recipes
This takes you to the main page of the application. Here you will find a pulled display of recipes from the MongoDB database that has been set to dynamically change based on screen size inside of react bootstrap cards and containers.
You are given the option to edit a recipe or delete a recipe.

_**Edit:**_ This will take you to an edit page that allows the user to edit the data of an entry in the database. It uses the id of the dataset to find it with the Get request and populates the fields with the data. An event is called if any data is changed and then if submitted, this data is sent back to the server to edit the database with the newly passed in data.

_**Delete:**_ This takes the id of the dataset and removes it from the database

### Create
This is a copy of the edit page but with empty fields. Data in the background and events are managed differently so this contains a lot of repeat code. Allows the user to fill in all fields and then submit these to the database to add a new entry. All fields are text based due to the complexity of ingredients(different measurements of quantity, language used for the recipe and decimal or fraction based units) and no data validation is performed on the inputs

## Search bar
This aspect of the site is a work in progress, the get method on the server had been created but some issues with text validation of the query. The request when tested on the server still returns the same string as when calling all data.