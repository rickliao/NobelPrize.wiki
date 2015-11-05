#Tests
Currently all of our tests are insides tests.py

##Test setup
To create a new test just append a new function to the tests.py file, or create a new file and append it to the makefile test.

## Running Tests
We have a "make test" in our makefile. Currently if you are tunneled into the server you can run the tests by running "make test". On the about page of our website, anyone can run the tests as by clicking the "Run Tests" button. This will run a "make test" and run all tests and put them into a output file called "TestModels.tmp". This output file is then returned to the user that clicked "Run Tests" in the form of a new webpage.