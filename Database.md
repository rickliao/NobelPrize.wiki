#Database

##Database setup

##Initializing
Initializing the database means copying all the data our source restful API has into our database while organizing the data so that they fit our model. We start to discover all the data by looping through all the prize there are from the [nobel prize API](https://nobelprize.readme.io/v1.0) with the call `http://api.nobelprize.org/v1/prize.json`. For each prize, the API also gives the ids of the laureates that won the prize. We then query for information on the laureate with `http://api.nobelprize.org/v1/laureate.json?id=x`, where `x` is an integer that represents the id of the laureate. For each laureate, the API gives information on the country code of the country he or she is from, among other information Using this country code, we query the [country API](https://restcountries.eu/) with the call `https://restcountries.eu/rest/v1/alpha/co`, where `co` is the country code of the country, for more information about the country.

Once we got all three pieces (sometimes more as a prize can have multiple laureates resulting in multiple countries) of the models together, we add country to the database first. Then, we add laureate to the database, linking its `country_code` column to the primary key of a country. Finally we add the prize to the database, linking it to one or multiple laureates' ids. For more information regarding the relationship between prize, laureate, and country and how we link them, please refer to the [models](https://github.com/rickliao/NobelPrize/wiki/Models) page.

##Models
Prize has 

##Relationships
We use the MySQL database, and our database is called nobeldb. We have 4 tables: Prize, Country, Laureate, and a many to many relationship table for the Prize-Laureate relationship. There is a many to one relationship of Laureate-Country, and another many to one relationship of Prize-Country. 
