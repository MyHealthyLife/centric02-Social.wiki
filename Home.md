# Process Centric Service 2 (social):

This is the second centric service for MyHealthyLife application. As for the centric 1 this service has to integrate all the data coming from the 4 primitive services. It performs requests for retrieving goals, the ranking of a user, the recipes and foods inserted by the community and provides the possibility to dedicate an existing sentence (from service02) to a specific user. These are all functions that provide a 'social' interface for the end user. It runs as a RESTful service and as so it uses GET, POST, PUT, DELETE methods following the REST directives.

The main path that forms all the requests described in this document refer at the following link: [https://centric02-social.herokuapp.com/](https://centric02-social.herokuapp.com/).

## API documentation:

The requests provided by the centric 2 service are divided in the following main handlers:
- FoodHandler
- GoalHandler
- RankingHandler
- RecipesHandler
- SentenceHandler

### GoalHandler (/goals path)

- GET /goal?sex&ageTo&ageFrom:
Returns all the goals present in the database.

*Input parameters*:
- **username**:

***


### FoodHandler (/food path)

- GET /food/{type}?maxCal:
Returns all the foods of that type with that respect the maximum amount of calories provided by the caller

*Input parameters*:
- **type**: The type of the food that needs to be retrieved
- **maxCal** (optional): The maximum amount of calories the foods need to have in order to be in the result set. If this parameter is not provided by the caller the food calories will be ignored.

***

- GET /food/all:
Returns all the foods present in the database of service 02.

*Input parameters*:
No input parameter is required.

***

- GET /food/foodTypes:
Returns all the food types present in the database of service 02. The list is composed of unique type names.

*Input parameters*:
No input parameter is required.

***

- POST /food/:
Provides the possibility to create a food. The created entity will be memorized in the service 04 personal database and can be used in future also to compose new recipes.

*Input parameters*:
- Food: A food object that the caller wants to save.

***


### RankingHandler (/ranking path)

- GET /ranking/{username}:
Returns the rank of the user considering the whole user DB

*Input parameters*:
- **username**:

***

- GET /ranking/{username}/{goal}:
Returns the rank of the user considering the whole user DB

*Input parameters*:
- **username**:
- **goal**:

***

- POST /sentence/{username1}/{username2}/{sentence}:
Creates a sentence to send to a specific user

*Input parameters*:
- **username1**:
- **username2**:
- **sentence**:

***

- GET /sentence/{username}:
Creates a sentence to send to a specific user

*Input parameters*:
- **username**:

***

- POST /recipe:
Creates a recipe and saves it in the database

*Input parameters*:
- **recipeName**:

***

- PUT /recipe/{recipeId}:
Updates a recipe already present in the database

*Input parameters*:
- **recipeId**:

***

- GET /recipe/{recipeId}?maxCal:
Gets a specific recipe already present in the database

*Input parameters*:
- **recipeId**:
- **maxCal**:

***


- POST /goals:
Adds a specific goal in the database

*Input parameters*:
- **goal**:

***