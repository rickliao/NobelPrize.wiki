#Search Capability

##Design Decision
There are tons of libraries offering full-text search in MySQL database with SQLAlchemy. However, we decided not to use any of them and to build our own because most of them only searches the words in the database. We do not want to search the database, we wanted to search the whole website for pages that contains the queried words. For example, if a webpage in our website contains "Name: Satoshi Omura," then according to our html template, only "Satoshi Omura" exists in the database. "Name" is statically placed in the html template. A query of "name" will not return this particular webpage if we only search for matching result in the database. 

##Search Implementation
