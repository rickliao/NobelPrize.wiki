# Overview
The Models we have chosen to represent the Nobel Prize Database are Prize, Laureate, and Country. There is a Many to 1 relationship between Laureates and Country, since one country can have many laureates, but a laureate is only born in one country. There is a many to many relationship between Prizes and Laureates, since a price can have many laureates and there is nothing preventing a laureate from winning several prizes. The reason we chose these 3 models, is because we believe that they will encompass everything required for this project.

The relationships between the models can be seen below: ![](https://github.com/rickliao/NobelPrize/blob/master/static/umlmodel.png).

# Models
The models were created in python using the SQLAlchemy extension of Flask, [Flask-SQLAlchemy](https://pythonhosted.org/Flask-SQLAlchemy/) and can be found [here](https://github.com/rickliao/NobelPrize/blob/master/models.py). 

Each model is represented by a class inheriting db.Model. Db is the database initialized using SQLAlchemy in the app itself (currently not existing). Each model defines class variables corresponding with the attributes for that model. The __init__ function is a constructor that takes in the attributes as arguments. The __repr__ function is used to show (print) a representation of an instance of a model. 

Thinking about the models like tables, each attribute (or class variable) is a column in the table and each instance of the class is a row.
## Prize
###About
The Prize model aims to showcase each Nobel Prize, and links this prize to the Laureate that earned it. 
###Attributes 
**ID:** The ID will be the primary key used to identify unique prizes. It is an integer and cannot be null.

**Category:** Category will let us know which field this prize was in. Possible categories are physics, medicine, chemistry, economics and the peace price. It is a string and cannot be null.

**Year:** Year tells us which year this prize was awarded, from 1901 to 2014. It is an integer and cannot be null.

**Nr of laureates:** The Number of Laureates that the prize was awarded to. In a given year in a single category, several people can be awarded the same prize. Through the link with the Laureate model, Prize also has a list of laureates so it's possible to find out the number of laureates that way too, but the existence of this attribute makes the table sortable by number of laureates. It is an integer and cannot be null.

**Motivation:** Motivation is the reason why this prize was awarded, in other words what this prize was awarded for. It is a string.

**Laureates:** Laureates is a list of the laureates that were awarded this price. Each laureate in this list is an instance of the laureate class. This class variable is a relationship rather than a column that references the Laureate class and the additional relationship table. The backref part of the relationship is to connect back to the Prizes table from Laureate.

###Relationships
**Prize-Laureate:** Prize and Laureate have a many to many relationship. To represent this, there is an extra table (not class) called laureates that maps prize id attributes to laureate id attributes. 

## Laureate
###About
The Laureate model aims to identify, store, and link all of the laureates that have won Nobel Prizes with the Prize they won and the Country they were born in. 
###Attributes 
**ID:** The ID is the primary key for each unique Laureate. It is an integer and cannot be null.

**Name:** The name of the laureate is stored in the name attribute. It is a string and cannot be null.

**Nr of Prizes:** Stores how many prizes in total this person has won. Will very likely be 1 but can in theory be any number larger than 0. It is an integer and cannot be null.

**Date of Birth:** Clearly just stores when that laureate was born. It is a datetime object and cannot be null. 

**Gender:** Gender will obviously store the gender of the individual for comparisons like how many male vs female laureates are there. It is a one character string, "M" or "F". 

**Country Id:** The country code of the country the laureate was born in. It is a relationship rather than a column, linking to the Country table. The foreign key link is the country code. 

###Relationships
**Laureate-Prize:** Laureate and Prize have a many to many reltionship, represented in the additional table laureates. See Prize relationships for further details. 

**Laureate-Country:** Laureate and country have a 1 to many relationship seen in the foreign key attribute of each of the models. In Laureate the foreign key is a country code. 

## Country
###About
The Country model will be used to compare countries on how many Nobel Prizes they have won and how many laureates they have. 
###Attributes
**ID:** The ID is the primary key for each country. 

**Country Code:** The Country Code is the abbreviation of each country's name and will be used for associating the winners with this country. It is the unique primary key and is a two character string. The country code is used as the unique identifier because it 

**Nr of Laureates:** Number of Laureates will show how many Laureates have won from this country, which is a metric we can use to show which country produces the most Laureates. The laureates associated with a country are the laureates who were born there. It is an integer of at least 1 that cannot be null. 

**Nr of Prizes:** Number of Prizes will show the total number of Prizes awarded to that particular country, meaning the number of prizes awarded to people born in this country. This might be different from number of laureates because one prize may be awarded to several laureates. It is an integer of at least 1 that cannot be null.

**Population:** Population will show that country's population and will allow us to provide more statistical analysis upon the data we have collected in respect to number of prizes/laureates per population. It is an integer and cannot be null.

**Laureates:**
Laureates is a list of the laureates that were born in this country. Each laureate in this list is an instance of the laureate class. This class variable is a relationship rather than a column that references the Laureate class by laureate id. The backref part of the relationship is to connect back to the Country table from Laureate.
###Relationships
**Country-Laureate:** Country and Laureate have a 1 to many relationship seen in the foreign key attribute of each of the models. In Country one of the attributes is laureate, which maps to all Laureates with this country's country code. 

# Testing
Unit tests for the models can be found [here](https://github.com/rickliao/NobelPrize/blob/master/tests.py).

The unit tests were created using TestCase from Flask testing and unittest. There are 3 test classes, one for each of the models, and each test class has 3 tests. In each class the database is built, tests are run and then the tables are destroyed. That way, each model is tested independently. Each test class has:

**Create app:** First thing that runs. Creates the app with the database uri flag set to a test database. That way there is no way to affect the data in the actual database used on the website. 

**Set up:** Runs before the tests. Creates all the tables. Creates some instances of the models and puts them in the database. Commits the changes. 

**Tear down:** Runs after the tests. Removes the session and drops all the created tables. 

**Get all:** Query the database and make sure the expected number of instances are there.

**Filter:** Query the database on certain criteria and make sure expected instances are returned.

**Add and delete:** Add another instance to the database. Make sure nr of instances in the database has increased to the right number. Delete some instances. Make sure querying the database reflects the change.