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

- GET /ranking/{username}?bot:
Returns the rank of the user by building a ranking with the closest positions of the current user. It actually provides two types of ranking. The first is provided when 'bot' query parameter is equal to TRUE: in this case provides just a lightweight text message which can be easily read by the bot application. The second is provided when the 'bot' query parameter is equal to FALSE: in this case it provides an entire object which is composed with all the details of the people which are close to the current user in the final ranking. In both cases the ranking is constructed by considering the goals and the measures of each single user. The closer a measure to a goal, the higher will be points value.

*Input parameters*:
- **username**: The username of the user that wants to retrieve the grade. The ranking will be built around this user.
- **bot**: A boolean parameter that specifies if the caller wants the textual ranking (bot readable) or the complete ranking with lots of details regarding each single user.

***


### SentenceHandler (/sentence path)

- POST /sentence/{username1}/{username2}/{sentenceId}:
Dedicates a sentence to send to a specific user. The sentences that can be sent are the ones that are already present in the service 02 database. The dedicated sentence will be memorized in the database of centric 02 service.

*Input parameters*:
- **username1**: The user that wants to dedicate the sentence to another user
- **username2**: The destination user to which the sentence will be sent
- **sentenceId**: The identifier of the existing sentence that will be sent

***

- POST /sentence/{username1}/{username2}/{type}/{motive}:
Dedicates a sentence to send to a specific user. The sentences that can be sent are the ones that are already present in the service 02 database. The chosen sentence is selected by the system by using TYPE and MOTIVE parameters provided by the caller. To choose a sentence the system performs a call to service02 which randomly selects a sentence with that particular type and motive (trend). The dedicated sentence will be memorized in the database of centric 02 service.

*Input parameters*:
- **username1**: The user that wants to dedicate the sentence to another user
- **username2**: The destination user to which the sentence will be sent
- **type**: The type of sentence the user wants to retrieve (the type can be refered to an existing measure type, e.g. 'weight', 'steps')
- **motive**: The trend of a sentence. This accepts two values ('gain', or 'loss') which describe the trend of that particular measure type of that user.

***

- GET /sentence/{sentenceId}:
Retrieves a specific sentence (specified by sentenceId parameter, which represents the identifier of a sentence) with a particular id from service02 database.

*Input parameters*:
- **username**: The user that wants to retrieve a particular sentence from service02
- **sentenceId**: The identifier of the sentence the user wants to retrieve

***

- GET /sentence/{username}:
Gets all the dedicated sentences for a specific user. This means that all the sentences the other users dedicated to this user will be returned as a result.

*Input parameters*:
- **username**: The user that wants to retrieve all the dedicated sentences the other users sent to him

***

- POST /sentence/:
Creates a sentence that will be memorized in the database of service02. This sentence can be then used by the system by dedicating it to a user.

*Input parameters*:
No input parameters are required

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