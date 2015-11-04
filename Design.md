#Design
##The Restful API
###Design Decisions

We built the our restful API to be as simple and as useful as possible. We have three models: prize, laureate, and countries. We believe that users should be able get information on all models. However, users should not post more instances of the models. The reason behind this is because the data concerning a particular Nobel Prize is set is stone, and there is almost no way for it to be changed. The user should not post arbitrary Nobel Prizes to the database, or it will defeat the purpose of this website. 

What about countries? How come one cannot post information about a country if a country can exist without producing a Nobel Prize winner? We decided the convention that if the country does not exist in our database, then that country has not produced a Nobel Prize winner. After all, this is a Nobel Prize API, if one wants information about countries, there are a ton of countries restful API out there that will provide even more complete information. 

###Functionality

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

For prize, the API also allows users to give in a parameter of a year, and the API will return all the Nobel Prizes given in that year. Similarly, the users can give a parameter of one of the six categories in Nobel Prize, and the API will return all the prizes given that are in that category. The syntax of the calls are as follows:

    nobleprize.me/api/prize/year/{year}
    nobleprize.me/api/prize/category/{category}

where {year} denotes the year in integer interested, and {category} denotes one of the six categories (peace, literature, physics, economics, chemistry, and medicine) in Noble Prize.

We decided not to offer get request on a single prize, i.e. request based on a particular year and category, because it seems redundant. A request on a year will only return six prizes, and the users can simply choose whichever one that is useful to them. 

For laureate, the API also allows users to give a country code, and the API will return all the laureates that came from the country associated with the country code. This is useful to find all the laureates from a country, and one can use this information in many ways, including doing interesting statistics between number of Noble Prizes and countries. The syntax of the call is as follows:

    nobleprize.me/api/laureate/country/{country code}

where {country code} is the code for the country in interest.

###Future Implmentation
Currently, our restful API does not support a lot of get requests based on a country. The only one right now is the get request based on country code. In the future, we want to implement get requests based on the number of laureates a country has or the number of Nobel Prizes the country has. For example, if a user wants to find all the countries that has more than 20 laureates they may call something like

    nobleprize.me/api/country/num_laureate/gt/20