# Process Centric Service 2 (social):

This is the second centric service for MyHealthyLife application. As for the centric 1 this service has to integrate all the data coming from the 4 primitive services. It performs requests for retrieving goals, the ranking of a user, the recipes and foods inserted by the community and provides the possibility to dedicate an existing sentence (from service02) to a specific user. These are all functions that provide a 'social' interface for the end user. It runs as a RESTful service and as so it uses GET, POST, PUT, DELETE methods following the REST directives.

The main path that forms all the requests described in this document refer at the following link: [https://centric02-social.herokuapp.com/](https://centric02-social.herokuapp.com/).

The WADL file can be found at: [http://centric02-social.herokuapp.com/application.wadl](http://centric02-social.herokuapp.com/application.wadl "")

## API documentation:

The requests provided by the centric 2 service are divided in the following main handlers:
- FoodHandler
- GoalHandler
- RankingHandler
- RecipesHandler
- SentenceHandler

### GoalHandler (/goals path)

- GET /goals?sex&ageFrom&ageTo:
Returns the goals for each measure type for the age range (and sex) requested by the caller. In fact, all the query parameters are required in order to filter the search.

This method return a [GoalList](#goal_list "") object which contains a list of [Parameter](#parameter "") objects.

*Query parameters*:
- **sex**: The sex used to perform the search. It can be either 'M' or 'F'.
- **ageFrom**: The lower limit of the age from which the range starts. The service expects an Integer value.
- **ageTo**: The upper limit of the age on which the range ends. The service expects an Integer value.

***

- GET /goals/ageranges:
Returns all the available age ranges memorized in service03. The ranges are returned as [AgeRangeList](#agerange_list "") object which contains a list of [AgeRange](#agerange "") objects.

*Input parameters*:
No input parameter is required.

***

- POST /goals:
Creates a new goal. The new goal will be provided by the caller and will be memorized in service03 database. It will eventually return the same object if the creation succeeded.

*Body of the request*:
- **Parameter object**: The [Parameter](#parameter "") object contains the goal that needs to be saved. For more details about this object check service03

***

- PUT /goals:
Edits and updates an existing goal in the database. The goal already exists and the updated version will be provided by the caller. The changes will be memorized in service03 database. It will eventually return the same object if the update succeeded.

*Body of the request*:
- **Parameter object**: The [Parameter](#parameter "") object contains the goal that needs to be updated. For more details about this object check service03

***


### FoodHandler (/food path)

- GET /food/{type}?maxCal:
Returns all the foods of that type with that respect the maximum amount of calories provided by the caller

This call return a [FoodList](#food_list "") object which contains a list of [Food](#food "") objects.

*Path parameters*:
- **type**: The type of the food that needs to be retrieved

*Query parameters*:
- **maxCal** (optional): The maximum amount of calories the foods need to have in order to be in the result set. If this parameter is not provided by the caller the food calories will be ignored.

***

- GET /food/all:
Returns all the foods present in the database of service 02.

This call return a [FoodList](#food_list "") object which contains a list of [Food](#food "") objects.

*Input parameters*:
No input parameter is required.

***

- GET /food/foodTypes:
Returns all the food types present in the database of service 02. The list is composed of unique type names.

This method return a [FoodTypes](#foodtypes "") object which contains a list of [FoodType](#foodtype "").

*Input parameters*:
No input parameter is required.

***

- POST /food/:
Provides the possibility to create a food. The created entity will be memorized in the service 04 personal database and can be used in future also to compose new recipes.

*Input parameters*:
- Food: A [Food](#food "") object that the caller wants to save.

***


### RankingHandler (/ranking path)

- GET /ranking/{username}?bot:
Returns the rank of the user by building a ranking with the closest positions of the current user. It provides an object which is composed with all the details of the people which are close to the current user in the final ranking. In both cases the ranking is constructed by considering the goals and the measures of each single user. The closer a measure to a goal, the higher will be points value.

It returns a list of [PersonRank](#person_rank "") objects.

*Path parameters*:
- **username**: The username of the user that wants to retrieve the grade. The ranking will be built around this user.


***

- GET /ranking/bot/{username}:

As in the request above, returns the rank of the user by building a ranking with the closest positions of the current user, but it provides just a lightweight text message which can be easily read by the bot application.

This method return a [Rank](#rank "") object.

*Path parameters*:
- **username**: The username of the user that wants to retrieve the grade. The ranking will be built around this user.



### SentenceHandler (/sentence path)

- POST /sentence/{username1}/{username2}/{sentenceId}:
Dedicates a sentence to send to a specific user. The sentences that can be sent are the ones that are already present in the service 02 database. The dedicated sentence will be memorized in the database of centric 02 service.

*Path parameters*:
- **username1**: The user that wants to dedicate the sentence to another user
- **username2**: The destination user to which the sentence will be sent
- **sentenceId**: The identifier of the existing sentence that will be sent

***

- POST /sentence/{username1}/{username2}/{type}/{motive}:
Dedicates a sentence to send to a specific user. The sentences that can be sent are the ones that are already present in the service 02 database. The chosen sentence is selected by the system by using TYPE and MOTIVE parameters provided by the caller. To choose a sentence the system performs a call to service02 which randomly selects a sentence with that particular type and motive (trend). The dedicated sentence will be memorized in the database of centric 02 service.

*Path parameters*:
- **username1**: The user that wants to dedicate the sentence to another user
- **username2**: The destination user to which the sentence will be sent
- **type**: The type of sentence the user wants to retrieve (the type can be refered to an existing measure type, e.g. 'weight', 'steps')
- **motive**: The trend of a sentence. This accepts two values ('gain', or 'loss') which describe the trend of that particular measure type of that user.

***

- GET /sentence/{username}/{sentenceId}:
Retrieves a specific sentence (specified by sentenceId parameter, which represents the identifier of a sentence) with a particular id from service02 database.

It returns a [Sentence](#sentence "") object.

*Path parameters*:
- **username**: The user that wants to retrieve a particular sentence from service02
- **sentenceId**: The identifier of the sentence the user wants to retrieve

***

- GET /sentence/{username}:
Gets all the dedicated sentences for a specific user. This means that all the sentences the other users dedicated to this user will be returned as a result.

It returns a [DedicatedSentence](#dedicated_sentence "") object.

*Input parameters*:
- **username**: The user that wants to retrieve all the dedicated sentences the other users sent to him

***

- POST /sentence/:
Creates a sentence that will be memorized in the database of service02. This sentence can be then used by the system by dedicating it to a user.

*Body of the request*:
- a [Sentence](#sentence "") which will be saved.

***


### RecipesHandler (/recipe path)

- GET /recipe?maxCal:
Retrieves all the recipes in the database of service04 that have a maximum amount of calories specified by the user in the input parameters

It returns a [RecipeList](#recipe_list "") object which contains a list of [Recipe](#recipe "").

*Query parameters*:
- **maxCal**: The maximum amount of calories a recipe needs to have

***

- GET /recipe/id/{recipeId}:
Retrieves a recipe memorized in this service. The retrieved recipe is the one identified by 'recipeId' parameter.

*Path parameters*:
- **recipeId**: The identifier of the recipe the user wants to retrieve

***

- GET /recipe/name/{recipeName}:
Retrieves a [Recipe](#recipe "") memorized in this service. It performs a search in the local database in order to retrieve all the recipes with a similar name.

*Input parameters*:
- **recipeName**: The name of the recipe the user wants to search for

***

- POST /recipe:
Saves a recipe the user placed in the body of the request. The recipe will be saved in the local database. Once the recipe is saved it will be also returned to the caller.

*Body of the request*:
- **Recipe object**: The [Recipe](#recipe "") object the user wants to save

***

- PUT /recipe:
Updates an existing recipe already present in the database. The recipe with the updated values is provided by the user and needs to be placed in the body of the request. The recipe will be updated in the local database. Once the recipe is saved it will be also returned to the caller.

*Body of the request*:
- **Recipe object**: The [Recipe](#recipe "") object the user wants to update (containing the updated parameters)

***

- DELETE /recipe/{recipeId}:
Delete an existing recipe already present in the database. The user needs to specify the identifier of the recipe in the path parameters. Once the recipe is saved it will be also returned to the caller.

*Path parameters*:
- **recipeId**: The identifier of the recipe the user wants to delete

***

- GET /recipe/suggested/{username}:
Gets suggested recipes for the user. The suggested recipes are retrieved by analysing the measures of the user. If the user, for instance, needs to loose weight the system will set a maximum amount of calories for a recipe and will perform a search using that parameter to filter the results.

It returns a [RecipeList](#recipe_list "") object which contains a list of [Recipe](#recipe ""). 

*Path parameters*:
- **username**: The username of the user that wants the suggested recipes.

***


# Objects description

- <a name="goal_list"></a> **GoalList**

This object contains a list of [Parameter](#paramater "") object and it is defined by the following XML schema:

```xml
<xs:schema xmlns:xs="http://www.w3.org/2001/XMLSchema" xmlns:ns2="http://soap.optimalparamters.myhealtylife/" xmlns:ns1="http://soap.nutritionservice.myhealthylife/" version="1.0">

  <xs:element name="goal_element" type="goalList"/>

  <xs:complexType name="goalList">
    <xs:sequence>
      <xs:element name="goals" type="parameter" nillable="true" minOccurs="0" maxOccurs="unbounded"/>
    </xs:sequence>
  </xs:complexType>

  <xs:element name="parameter" type="parameter"/>
  <xs:complexType name="parameter">
    <xs:sequence>
      <xs:element name="ageRange" type="ageRange" minOccurs="0"/>
      <xs:element name="idParameter" type="xs:long"/>
      <xs:element name="parameterName" type="xs:string" minOccurs="0"/>
      <xs:element name="sex" type="xs:string" minOccurs="0"/>
      <xs:element name="value" type="xs:double" minOccurs="0"/>
    </xs:sequence>
  </xs:complexType>

  <xs:complexType name="ageRange">
    <xs:sequence>
      <xs:element name="fromAge" type="xs:int" minOccurs="0"/>
      <xs:element name="idRange" type="xs:long"/>
      <xs:element name="toAge" type="xs:int" minOccurs="0"/>
    </xs:sequence>
  </xs:complexType>
  <xs:complexType name="ageRangeList">
    <xs:sequence>
      <xs:element name="ageRanges" type="ageRange" nillable="true" minOccurs="0" maxOccurs="unbounded"/>
    </xs:sequence>
  </xs:complexType>

</xs:schema>

```
***

- <a name="parameter"></a>**Parameter**

This object represent an optimal parameter and contains:

- the id of the parameter;
- the name of the parameter;
- the optimal value for that parameter;
- the sex of person which the parameter refers;
- the [AgeRange](#agerange "") of the parameter.

The *Parameters* object is defined by the following XML schema:

```xml
<xs:schema xmlns:tns="http://soap.optimalparamters.myhealtylife/" xmlns:xs="http://www.w3.org/2001/XMLSchema" version="1.0" targetNamespace="http://soap.optimalparamters.myhealtylife/">

  <xs:element name="parameter" type="tns:parameter"/>
  <xs:complexType name="parameter">
    <xs:sequence>
      <xs:element name="ageRange" type="tns:ageRange" minOccurs="0"/>
      <xs:element name="idParameter" type="xs:long"/>
      <xs:element name="parameterName" type="xs:string" minOccurs="0"/>
      <xs:element name="sex" type="xs:string" minOccurs="0"/>
      <xs:element name="value" type="xs:double" minOccurs="0"/>
    </xs:sequence>
  </xs:complexType>
  <xs:complexType name="ageRange">
    <xs:sequence>
      <xs:element name="fromAge" type="xs:int" minOccurs="0"/>
      <xs:element name="idRange" type="xs:long"/>
      <xs:element name="toAge" type="xs:int" minOccurs="0"/>
    </xs:sequence>
  </xs:complexType>
  
</xs:schema>

```

***

- <a name="agerange_list"></a>**AgeRangeList**

This object contains a list of [AgeRange](#agerange "") objects ad it is defined by the following XML schema:

```xml
<xs:schema xmlns:tns="http://soap.optimalparamters.myhealtylife/" xmlns:xs="http://www.w3.org/2001/XMLSchema" version="1.0" targetNamespace="http://soap.optimalparamters.myhealtylife/">
  <xs:element name="AgeRangeList" type="tns:ageRangeList"/>
  
  <xs:complexType name="parameter">
    <xs:sequence>
      <xs:element name="ageRange" type="tns:ageRange" minOccurs="0"/>
      <xs:element name="idParameter" type="xs:long"/>
      <xs:element name="parameterName" type="xs:string" minOccurs="0"/>
      <xs:element name="sex" type="xs:string" minOccurs="0"/>
      <xs:element name="value" type="xs:double" minOccurs="0"/>
    </xs:sequence>
  </xs:complexType>
  <xs:complexType name="ageRange">
    <xs:sequence>
      <xs:element name="fromAge" type="xs:int" minOccurs="0"/>
      <xs:element name="idRange" type="xs:long"/>
      <xs:element name="toAge" type="xs:int" minOccurs="0"/>
    </xs:sequence>
  </xs:complexType>
  <xs:complexType name="ageRangeList">
    <xs:sequence>
      <xs:element name="ageRanges" type="tns:ageRange" nillable="true" minOccurs="0" maxOccurs="unbounded"/>
    </xs:sequence>
  </xs:complexType>
</xs:schema>

```

***

- <a name="agerange"></a>**AgeRange**


This object contain two integer one which indicates the age which the range start for and the age which the rage reach.

The *AgeRange* object is defined by the following XML schema:

```xml
<xs:schema xmlns:tns="http://soap.optimalparamters.myhealtylife/" xmlns:xs="http://www.w3.org/2001/XMLSchema" version="1.0" targetNamespace="http://soap.optimalparamters.myhealtylife/">

  <xs:element name="ageRange" type="tns:ageRange"/>

  <xs:complexType name="ageRange">
    <xs:sequence>
      <xs:element name="fromAge" type="xs:int" minOccurs="0"/>
      <xs:element name="idRange" type="xs:long"/>
      <xs:element name="toAge" type="xs:int" minOccurs="0"/>
    </xs:sequence>
  </xs:complexType>

</xs:schema>

```
***

- <a name="food_list"></a>**FoodList**

This object contains a list of [Food](#food "") objects and it is defined by the following XML schema:

```xml
<xs:schema xmlns:tns="http://soap.nutritionservice.myhealthylife/" xmlns:xs="http://www.w3.org/2001/XMLSchema" version="1.0" targetNamespace="http://soap.nutritionservice.myhealthylife/">
  <xs:element name="food" type="tns:food"/>
  <xs:element name="foodType" type="tns:foodType"/>
  <xs:element name="foods" type="tns:foodList"/>
  <xs:complexType name="food">
    <xs:sequence>
      <xs:element name="idFood" type="xs:long" minOccurs="0"/>
      <xs:element name="name" type="xs:string" minOccurs="0"/>
      <xs:element name="calories" type="xs:int" minOccurs="0"/>
      <xs:element name="foodType" type="tns:foodType" minOccurs="0"/>
    </xs:sequence>
  </xs:complexType>
  <xs:complexType name="foodType">
    <xs:sequence>
      <xs:element name="idFoodType" type="xs:long" minOccurs="0"/>
      <xs:element name="category" type="xs:string" minOccurs="0"/>
    </xs:sequence>
  </xs:complexType>
  <xs:complexType name="foodList">
    <xs:sequence>
      <xs:element name="food" type="tns:food" nillable="true" minOccurs="0" maxOccurs="unbounded"/>
    </xs:sequence>
  </xs:complexType>
</xs:schema>

```

***

- <a name="food"></a>**Food**

This object represent a single food and contains:

- the id (identifier) of the food;
- the name of the food;
- the calories related to that sentence;
- the [FoodType](#foodtype "") reference for the type related to the food;

This object is defined by the following XML schema:

```xml
<xs:schema xmlns:tns="http://soap.nutritionservice.myhealthylife/" xmlns:xs="http://www.w3.org/2001/XMLSchema" version="1.0" targetNamespace="http://soap.nutritionservice.myhealthylife/">
  <xs:element name="food" type="tns:food"/>
  <xs:element name="foodType" type="tns:foodType"/>
  <xs:element name="foods" type="tns:foodList"/>
  <xs:complexType name="food">
    <xs:sequence>
      <xs:element name="idFood" type="xs:long" minOccurs="0"/>
      <xs:element name="name" type="xs:string" minOccurs="0"/>
      <xs:element name="calories" type="xs:int" minOccurs="0"/>
      <xs:element name="foodType" type="tns:foodType" minOccurs="0"/>
    </xs:sequence>
  </xs:complexType>
  <xs:complexType name="foodType">
    <xs:sequence>
      <xs:element name="idFoodType" type="xs:long" minOccurs="0"/>
      <xs:element name="category" type="xs:string" minOccurs="0"/>
    </xs:sequence>
  </xs:complexType>
  <xs:complexType name="foodList">
    <xs:sequence>
      <xs:element name="food" type="tns:food" nillable="true" minOccurs="0" maxOccurs="unbounded"/>
    </xs:sequence>
  </xs:complexType>
</xs:schema>

```
***

-<a name="foodtype"></a> **FoodType**

This object represents the type related to a food and contains:

- the id (identifier) of the type;
- the category of the type;

The *FoodType* is defined by the following XML schema:

```xml
<xs:schema xmlns:tns="http://soap.nutritionservice.myhealthylife/" xmlns:xs="http://www.w3.org/2001/XMLSchema" version="1.0" targetNamespace="http://soap.nutritionservice.myhealthylife/">
  <xs:element name="foodType" type="tns:foodType"/>

  <xs:complexType name="foodType">
    <xs:sequence>
      <xs:element name="idFoodType" type="xs:long" minOccurs="0"/>
      <xs:element name="category" type="xs:string" minOccurs="0"/>
    </xs:sequence>
  </xs:complexType>
  
</xs:schema>

```

***

- <a name="foodtypes"></a> **FoodTypes**

This object contains a list of [FoodType](#foodtype "") objects and it is defined by the following XML schema:

```xml
<xs:schema xmlns:tns="http://soap.nutritionservice.myhealthylife/" xmlns:xs="http://www.w3.org/2001/XMLSchema" version="1.0" targetNamespace="http://soap.nutritionservice.myhealthylife/">
  <xs:element name="foodTypes" type="tns:foodTypeList"/>
  <xs:complexType name="foodTypeList">
    <xs:sequence>
      <xs:element name="foodType" type="tns:foodType" nillable="true" minOccurs="0" maxOccurs="unbounded"/>
    </xs:sequence>
  </xs:complexType>
  <xs:complexType name="foodType">
    <xs:sequence>
      <xs:element name="idFoodType" type="xs:long" minOccurs="0"/>
      <xs:element name="category" type="xs:string" minOccurs="0"/>
    </xs:sequence>
  </xs:complexType>
</xs:schema>

```
***

- <a name="person_rank"></a> **PersonRank**

This object represent the ranking position related to a user and contains:

- the id of the user;
- the username of the user;
- the firstname of the user;
- the lastname of the user;
- the sex of the user (either M or F);
- the most recent steps measure of the user;
- the most recent weight measure of the user;
- the points assigned to the user (calculated by some business logic in the server which uses weight and steps measure to compute the ranking);
- the telegram username related to the user;
- the availability of the telegram username (it can be hidden);

```xml
<xs:schema xmlns:xs="http://www.w3.org/2001/XMLSchema" xmlns:ns2="http://soap.optimalparamters.myhealtylife/" xmlns:ns1="http://soap.nutritionservice.myhealthylife/" version="1.0">

  <xs:element name="personRank" type="personRank"/>
  <xs:element name="personRanks" type="personRanks"/>

  <xs:complexType name="personRank">
    <xs:sequence>
      <xs:element name="firstname" type="xs:string" minOccurs="0"/>
      <xs:element name="idPerson" type="xs:long"/>
      <xs:element name="lastname" type="xs:string" minOccurs="0"/>
      <xs:element name="points" type="xs:double" minOccurs="0"/>
      <xs:element name="sex" type="xs:string" minOccurs="0"/>
      <xs:element name="steps" type="xs:double" minOccurs="0"/>
      <xs:element name="telegramUsername" type="xs:string" minOccurs="0"/>
      <xs:element name="telegramUsernameAvailable" type="xs:boolean" minOccurs="0"/>
      <xs:element name="telegramUsernameVisible" type="xs:boolean" minOccurs="0"/>
      <xs:element name="username" type="xs:string" minOccurs="0"/>
      <xs:element name="weight" type="xs:double" minOccurs="0"/>
    </xs:sequence>
  </xs:complexType>

  <xs:complexType name="personRanks">
    <xs:sequence>
      <xs:element name="personRank" type="personRank" minOccurs="0" maxOccurs="unbounded" />
    </xs:sequence>
  </xs:complexType>

</xs:schema>

```
***

- <a name="rank"></a> **Rank**

This object contains just a string with some compact information about the closest ranking positions near a user, and it is defined by the following XML schema:

```xml
<xs:schema xmlns:xs="http://www.w3.org/2001/XMLSchema" xmlns:ns2="http://soap.optimalparamters.myhealtylife/" xmlns:ns1="http://soap.nutritionservice.myhealthylife/" version="1.0">

  <xs:element name="rank" type="rank"/>

  <xs:complexType name="rank">
    <xs:sequence>
      <xs:element name="compactRanking" type="xs:string" nillable="true" minOccurs="0" maxOccurs="unbounded"/>
    </xs:sequence>
  </xs:complexType>

</xs:schema>

```
***

- <a name="recipe_list"></a> **RecipeList**

This object contains a list of [Recipe](#recipe "") objects and it is defined by the following XML schema:

```xml
<xs:schema xmlns:xs="http://www.w3.org/2001/XMLSchema" xmlns:ns2="http://soap.optimalparamters.myhealtylife/" xmlns:ns1="http://soap.nutritionservice.myhealthylife/" version="1.0">

  <xs:element name="recipe" type="recipe"/>
  <xs:element name="recipes" type="recipeList"/>

  <xs:complexType name="recipe">
    <xs:sequence>
      <xs:element name="calories" type="xs:long"/>
      <xs:element name="description" type="xs:string" minOccurs="0"/>
      <xs:element name="ingredients" type="food" nillable="true" minOccurs="0" maxOccurs="unbounded"/>
      <xs:element name="name" type="xs:string" minOccurs="0"/>
      <xs:element name="recipeId" type="xs:long"/>
    </xs:sequence>
  </xs:complexType>

  <xs:complexType name="recipeList">
    <xs:sequence>
      <xs:element name="recipes" type="recipe" nillable="true" minOccurs="0" maxOccurs="unbounded"/>
    </xs:sequence>
  </xs:complexType>

  <xs:element name="food" type="food"/>
  <xs:element name="foodType" type="foodType"/>
  <xs:complexType name="food">
    <xs:sequence>
      <xs:element name="idFood" type="xs:long" minOccurs="0"/>
      <xs:element name="name" type="xs:string" minOccurs="0"/>
      <xs:element name="calories" type="xs:int" minOccurs="0"/>
      <xs:element name="foodType" type="foodType" minOccurs="0"/>
    </xs:sequence>
  </xs:complexType>
  <xs:complexType name="foodType">
    <xs:sequence>
      <xs:element name="idFoodType" type="xs:long" minOccurs="0"/>
      <xs:element name="category" type="xs:string" minOccurs="0"/>
    </xs:sequence>
  </xs:complexType>

</xs:schema>

```
***

- <a name="recipe"></a> **Recipe**

This object represent a recipe and contains:

- the id of the recipe;
- the name of the recipe;
- the amount of calories;
- the description
- the list of [Food](#food "") object which represent the ingredients of the recipe;

The *Recipe* object is defined by the following XML schema:

```xml
<xs:schema xmlns:xs="http://www.w3.org/2001/XMLSchema" xmlns:ns2="http://soap.optimalparamters.myhealtylife/" xmlns:ns1="http://soap.nutritionservice.myhealthylife/" version="1.0">

  <xs:element name="recipe" type="recipe"/>

  <xs:complexType name="recipe">
    <xs:sequence>
      <xs:element name="calories" type="xs:long"/>
      <xs:element name="description" type="xs:string" minOccurs="0"/>
      <xs:element name="ingredients" type="food" nillable="true" minOccurs="0" maxOccurs="unbounded"/>
      <xs:element name="name" type="xs:string" minOccurs="0"/>
      <xs:element name="recipeId" type="xs:long"/>
    </xs:sequence>
  </xs:complexType>

  <xs:element name="food" type="food"/>
  <xs:element name="foodType" type="foodType"/>
  <xs:complexType name="food">
    <xs:sequence>
      <xs:element name="idFood" type="xs:long" minOccurs="0"/>
      <xs:element name="name" type="xs:string" minOccurs="0"/>
      <xs:element name="calories" type="xs:int" minOccurs="0"/>
      <xs:element name="foodType" type="foodType" minOccurs="0"/>
    </xs:sequence>
  </xs:complexType>
  <xs:complexType name="foodType">
    <xs:sequence>
      <xs:element name="idFoodType" type="xs:long" minOccurs="0"/>
      <xs:element name="category" type="xs:string" minOccurs="0"/>
    </xs:sequence>
  </xs:complexType>

</xs:schema>

```
***

- <a name="dedicated_sentence"></a> **DedicatedSentence**

This object represent a sentence which can be dedicated to other users in the system and contains:

- the id of the dedicated sentence;
- the id of the user that sends the sentence;
- the id of the user that receives the sentence;
- the username of the user that sends the sentence;
- the username of the user that receives the sentence;
- the id of the sentence being sent;
- the text of the sentence being sent;
- the insertion time of the specific moment in which user one dedicates a sentence to user two;

This object is defined by the following XML schema:

```xml
<xs:schema xmlns:xs="http://www.w3.org/2001/XMLSchema" xmlns:ns2="http://soap.optimalparamters.myhealtylife/" xmlns:ns1="http://soap.nutritionservice.myhealthylife/" version="1.0">

  <xs:element name="dedicatedSentence" type="dedicatedSentence"/>

  <xs:complexType name="dedicatedSentence">
    <xs:sequence>
      <xs:element name="idDedicatedSentence" type="xs:long"/>
      <xs:element name="idUserOne" type="xs:long" minOccurs="0"/>
      <xs:element name="idUserTwo" type="xs:long" minOccurs="0"/>
      <xs:element name="usernameOne" type="xs:string" minOccurs="0"/>
      <xs:element name="usernameTwo" type="xs:string" minOccurs="0"/>
      <xs:element name="idSentence" type="xs:long" minOccurs="0"/>
      <xs:element name="sentenceText" type="xs:string" minOccurs="0"/>
      <xs:element name="insertionTime" type="xs:dateTime" minOccurs="0"/>
    </xs:sequence>
  </xs:complexType>

</xs:schema>

```
***

- <a name="sentence"></a> **Sentence**

This object represent a sentence related to service 2 native objects:

- the id of the sentence;
- the text of the sentence;
- the URL of the image related to that sentence;
- the SentenceType object which describes the type;

The SentenceType object contains:

- the id of the type;
- the name of the type;
- the motive (or trend) of the type (can be either TRUE if the trend is positive or FALSE otherwise);
- the boolean value describing if the type is private or not;

This object is defined by the following XML schema:

```xml
<xs:schema xmlns:tns="http://soap.sentencegenerator.myhealthylife/" xmlns:xs="http://www.w3.org/2001/XMLSchema" version="1.0" targetNamespace="http://soap.sentencegenerator.myhealthylife/">
  <xs:element name="sentence" type="tns:sentence"/>
  <xs:element name="sentenceType" type="tns:sentenceType"/>
  <xs:complexType name="sentence">
    <xs:sequence>
      <xs:element name="idSentence" type="xs:long" minOccurs="0"/>
      <xs:element name="text" type="xs:string" minOccurs="0"/>
      <xs:element name="url" type="xs:string" minOccurs="0"/>
      <xs:element name="sentenceType" type="tns:sentenceType" minOccurs="0"/>
    </xs:sequence>
  </xs:complexType>
  <xs:complexType name="sentenceType">
    <xs:sequence>
      <xs:element name="idSentenceType" type="xs:long" minOccurs="0"/>
      <xs:element name="name" type="xs:string" minOccurs="0"/>
      <xs:element name="motive" type="xs:boolean" minOccurs="0"/>
      <xs:element name="privateType" type="xs:boolean"/>
    </xs:sequence>
  </xs:complexType>
</xs:schema>

```