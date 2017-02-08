# Process Centric Service 2 (social):

Description

Look at: []() for the WSDL document.

## API documentation:
- GET /goal?sex&ageTo&ageFrom:
Returns all the goals present in the database.

*Input parameters*:
- **username**:

***

- GET /food/{type}?maxCal:
Returns all the foods of that type with max calories

*Input parameters*:
- **type**:
- **maxCal** (optional):

***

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