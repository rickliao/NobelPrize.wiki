# Overview
The Models we have chosen to represent the Nobel Prize Database are Prize, Laureate, and Country. There is a many to 1 relationship between Prizes and Country. There is also another Many to 1 relationship between Laureates and Country. There is a many to many relationship between Prizes and Laureates.
# Models

## Prize
The Prize model aims to showcase each Nobel Prize, and links this prize to the Laureate that earned it, and from which Country that Laureate earned it from. There are 5 attributes to this table: ID, category, year, # of laureates, and motivation. The ID will be the primary key used to identify unique prizes. Category will let us know which field this prize was in. Year tells us which year this prize was awarded. The Number of Laureates that have won this prize. Lastly, Motivation for this prize.

## Laureate
The Laureate model aims to identify, store, and link all of the laureates that have won Nobel Prizes with the Prize they won and the Country they won that prize in. There are 5 main attributes to this table: ID, name, number of prizes, date of birth, and gender. The ID is the primary key for each unique Laureate. The name of the laurate is stored in the name attribute. Number of Prizes won stores how many prizes in total this person has won. Date of Birth clearly just stores when that Laurate was born. Gender will obviously store the gender of the individual for comparisons.

## Country
The Country model will be used to compare countries on how many Nobel Prizes they have won. There are 6 main attributes to this table: ID, Country Code, Name, Number of Laureates, Number of Prizes, and population. The ID is the primary key for each country. The Country Code is the abbreviation of each country's name and will be used for associating the winners with this country. Number of Laureates will show how many Laureates have won from this country, which is a metric we can use to show which country produces the most Laureates. Number of Prizes will show the total number of Prizes awarded to that particular country, which will allow another form of comparison among countries. Population will show that country's population and will allow us to provide more statistical analysis upon the data we have collected in respect to number of prizes/laureates per population. 

# Testing