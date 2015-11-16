#The Restful API
##Design Decisions

We built the our restful API to be as simple and as useful as possible. We have three models: prize, laureate, and countries. We believe that users should be able get information on all models. However, users should not post more instances of the models. The reason behind this is because the data concerning a particular Nobel Prize is set is stone, and there is almost no way for it to be changed. The user should not post arbitrary Nobel Prizes to the database, or it will defeat the purpose of this website. 

What about countries? How come one cannot post information about a country if a country can exist without producing a Nobel Prize winner? We decided the convention that if the country does not exist in our database, then that country has not produced a Nobel Prize winner. After all, this is a Nobel Prize API, if one wants information about countries, there are a ton of countries restful API out there that will provide even more complete information. 

##Functionality
The [Apiary](http://docs.nobelprize.apiary.io/#) for those who wants to use the API instantly.

###List instances
For each model, we provide API to list out all instances of the model. In addition, our API allows users to search a particular instance of the model by referencing the model's id, or in the case of countries the country code. 

We used a simple naming convention for calling the API. To list out all instance of a model, simply call
    
    nobleprize.me/api/{model name}

where {model name} can be either prize, laureate, or country.

To get an instance of a prize or laureate by id, call:

    nobleprize.me/api/{model name}/{id}

where {model name} is prize or laureate and {id} is the id interested.

To get an instance of a country by country code, call:

    nobleprize.me/api/country/{country code}

where {country code} is the country code of the country interested.

###Querying 
Aside from getting all prizes, laureates and countries, or just one based on id or country code, there are also a number of parameters that can be applied to get more specialized results. Using a query parameter, q, allows one to specify filters and sorting options on the result to get for example all prizes in a given year or all countries with a population greater than a certain value. The parameter q needs to be a json string used in the following way:

    nobleprize.me/api/{model name}?q={json string}

To apply a filter:

    nobleprize.me/api/{model name}?q={"filters":[{"name":<field name>,"op":<operation>,"val":<value>}]}

For example, to filter countries on population greater than 10000000:

    nobleprize.me/api/country?q={"filters":[{"name":"population","op":">","val":10000000}]}

Several filters can be applied at once. For example, physics prizes after 1950: 

    nobleprize.me/api/prize?q={"filters":[{"name":"year","op":">","val":1950},{"name":"category","op":"==","val":"physics"}]}

The "name" field is the name of an attribute of the model. "op" is an operator in the form of a string, like ">", "==", "!=" and so on (find all valid operators [here](https://flask-restless.readthedocs.org/en/latest/searchformat.html#operators)). "val" is the value to filter on. 

There are other options beside filtering, like sorting and grouping. All query options, as defined by the API extension, can be found [here](https://flask-restless.readthedocs.org/en/latest/searchformat.html#query-format).

###Return format
Doing a GET on any of the URIs described above will return data from the database in JSON format. By default, the attributes will be ordered alphabetically. For example:
    
    GET nobleprize.me/api/prize/13

will return:

    {
      "category": "physics",
      "id": 13,
      "laureates": 
      [
        {
          "country_id": "BE",
          "date_of_birth": "1932-11-06",
          "gender": "male",
          "id": 25,
          "name": "François Englert",
          "nr_prizes": 1,
          "url": "/laureates/François_Englert"
        },
        {
          "country_id": "GB",
          "date_of_birth": "1929-05-29",
          "gender": "male",
          "id": 26,
          "name": "Peter W. Higgs",
          "nr_prizes": 1,
          "url": "/laureates/Peter_W._Higgs"
        }
      ],
      "nr_laureates": 2,
      "year": 2013
    }

Because prizes have a relationship with laureates, the full instances of this prize's laureates will also be returned as part of the response. Similarly, doing a GET on countries will return all laureates in the response for that country. It is only applicable one level down, so querying on a prize won't give you a price nested with laureates nested with prices nested with laureates and so on.

##Implementation
The API was implemented using a [Flask Rest-Extension](https://flask-restless.readthedocs.org/en/latest/index.html) designed to work together with models defined using SQLAlchemy. 

In the code an API manager is instantiated using the app and database objects. The manager is then used to create APIs for each of the model objects, which have been defined in SQLAlchemy. The methods, GET only in this case, and the columns to be used are passed in as parameters:

    manager = APIManager(app, flask_sqlalchemy_db=db)
    manager.create_api(Prize, methods=['GET'], include_columns=['id', 'category', 'laureates', 'year', 'nr_laureates']) 

