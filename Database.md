#Database

##Database setup
We use the MySQL database, and our database is called nobeldb. We have 4 tables: Prize, Country, Laureate, and a many to many relationship table for the Prize-Laureate relationship. To install the database you need to run "sudo yum install mysql-server", "sudo /sbin/service mysqld start", and lastly "sudo /usr/bin/mysql_secure_installation". Right after installing the server you need to start it: "sudo /sbin/service mysqld start". Then you need the flask modules for mysql, and the python modules: "pip3 install MySQL-python", "pip3 install mysql-connector-python". Next we need to import all of our models, that are created in "models.py". We can import our models by running "python3 init_db.py".

##Initializing
Initializing the database means copying all the data our source restful API has into our database while organizing the data so that they fit our model. We start to discover all the data by looping through all the prize there are from the [nobel prize API](https://nobelprize.readme.io/v1.0) with the call `http://api.nobelprize.org/v1/prize.json`. For each prize, the API also gives the ids of the laureates that won the prize. We then query for information on the laureate with `http://api.nobelprize.org/v1/laureate.json?id=x`, where `x` is an integer that represents the id of the laureate. For each laureate, the API gives information on the country code of the country he or she is from, among other information Using this country code, we query the [country API](https://restcountries.eu/) with the call `https://restcountries.eu/rest/v1/alpha/co`, where `co` is the country code of the country, for more information about the country.

Once we got all three pieces (sometimes more as a prize can have multiple laureates resulting in multiple countries) of the models together, we add country to the database first. Then, we add laureate to the database, linking its `country_code` column to the primary key of a country. Finally we add the prize to the database, linking it to one or multiple laureates' ids. For more information regarding the relationship between prize, laureate, and country and how we link them, please refer to the [models](https://github.com/rickliao/NobelPrize/wiki/Models) page.

##Models
Prize has 

##Relationships
We have two many to one relationships, one of which is the Laureate-Country relationship, and another many to one relationship is the Prize-Country relationship. 
