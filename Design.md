#Design
##The Restful API
###Design Decisions

We built the our restful API to be as simple and as useful as possible. We have three models: prize, laureate, and countries. We believe that users should be able get information on all models. However, users should not post more instances of the models. The reason behind this is because the data concerning a particular Nobel Prize is set is stone, and there is almost no way for it to be changed. The user should not post arbitrary Nobel Prizes to the database, or it will defeat the purpose of this website. 

###Functionality

For each model, we provide API to list out all instances of the model. In addition, our API allows users to search a particular instance of the model by referencing the model's id, or in the case of countries the country code. For prize, the API allows users to give in a parameter of a year, and the API will return all the Nobel Prizes given in that year. Similarly, the users can give a parameter of one of the six categories in Nobel Prize, and the API will return all the prizes given that are in that category.

##Database Models