#Process
For phase 3 of the project we were asked to create user stories and rate their complexity in terms of points. Each story is a task pertaining to this part of the project that needs to be accomplished and can be assigned to one person. We followed the common agile method of using fibonacci numbers as the point scale. To vote, we used [planitpoker] (http://www.planitpoker.com). Our stories are on planitpoker are [here](http://www.planitpoker.com/board/#/room/5c73378abe8a4a07b024c241d104eb20).

First we came up with the tasks necessary to accomplish this phase. Then we decided if the task should be one story or if it had several parts to it and needed to be broken down into more stories. After explaining the idea behind the task so that everyone had an idea of the complexity involved, we voted.

#Tasks
##Search functionality
One of the major tasks for this phase was to add search functionality to the website so that a user can search for anything in the data from one location. We decided that this was a task complex enough that it needed to be broken down into smaller more manageable pieces.

**Story #1**: Implement search functionality  
**Description**: In code, implement a way to, given a query, return a list of URLs. The URLs are the pages for the laureates, prizes, and countries that match that query.  
**Complexity**: Not trivial. There was some uncertainty as to how to best accomplish this task, like where the URLs should live (ie the association between URL and its page). Votes ranged from 3 to 8, so we settled in the middle.  
**Final Estimation**: 5   
	
**Story #2**: Create the search bar  
**Description**: Create and display an actual search bar on the website. Decide where the search bar should be visible (on what pages and where on the page). Set so that whatever is input here goes to the search functionality code.  
**Complexity**: Trivial. Votes ranged between 1 and 2, but we decided to go with 1 since the implementor indicated he had a good idea of what needed to be done and foresaw no difficulties.  
**Final Estimation**: 1  

**Story #3**: Create the search page  
**Description**: Creating a page to display the search results after the user inputs a query. Linking this page to the action of doing the search from the search bar.  
**Complexity**: Pretty trivial. Votes ranged from 1 to 2, but we settled on 2 after taking layout concerns under consideration and recognizing that another page template would probably have to be built.  
**Final Estimation**: 2 		

**Story #4**: Contextualize the search  
**Description**: Emphasize the search terms from the search text like Google. For example: if "country" is searched from search text, "Country: United States", "<strong>Country</strong>: United States" should be returned.  
**Complexity**: Not trivial. After listening to the description of the problem and implementor's opinion we decided that this would be about as difficult as implementing the search functionality itself.  
**Final Estimation**: 5   

##Using other team's API
The other major task was finding a way to utilize another team's website. The group after ours have implemented a music website with artists, labels and releases called Music Mecca. The task encompasses research, figuring out how their API works, understanding the data, thinking up a way to use the data, scraping the API and create a website to display the data in some way. With that in mind we figured the task was pretty complex and decided to break it down.

**Story #5**: Research way to use Music Mecca website   
**Description**: Look through other website to understand data and come up with some useful was to use it.  
**Complexity**: Not trivial. After having looked trough the other team's website and realizing the limitation in the data set we decided that coming up with a useful and interesting way to use that data would require some work.  
**Final Estimation**: 5  

**Story #6**: Implement getting data from Music Mecca API   
**Description**: Do the actual data scraping of the API to collect the data and return it in some desirable useful way for how it was decided that it should be used.  
**Complexity**: Reasonable. Votes ranged from 2 to 3, but we settled on 3 after discussing that the task involved the uncertainty of using another API that at first didn't seem to work as expected according to the apiary documentation. Otherwise, since we are already doing data scraping for our own website, we figured that it wouldn't be too difficult to implement something similar.   
**Final Estimation**: 3  

**Story #7**: Create Music Mecca page on Website   
**Description**: Creating the page on the website to display something interesting using the data from Music Mecca. Add navigation to get to this page.  
**Complexity**: Not trivial at all. Votes ranged from 5 to 8 and this one was pretty difficult to decide on. At first glance, it would not seem to be an 8, but it was argued that creating the webpage would involve aesthetic design decisions, and none of us feel very confident about those.   
**Final Estimation**: 8	 

##Miscellaneous
Aside from the major tasks for this phase there we're some other requirement and things we want to get done for this phase, like finishing up the report and improving some details on the website.

**Story #8**: Extend technical report    
**Description**: Add the new parts on search, other API and stories to the technical report. Tidy up some of the already written sections in response to comments on the last phase.
**Complexity**: Reasonable. More time consuming than difficult.      
**Final Estimation**: 3  	  

**Story #9**: Create presentation  
**Description**: Consider the flow of the presentation, what should be included and emphasized given the time constraint. Create the slides. Come up with the critique.   
**Complexity**: Pretty trivial. Decided on 2 rather than 1 because this task also involves coming up with the critique on both our and the other website which will require some carful thought.   
**Final Estimation**: 2		  

**Story #10**: Add finishing touches to Website  
**Description**: Make some changes to reflect comments on phase 2. Update the individual statistics.  
**Complexity**: Pretty trivial. Although this task can be as complex as one decides to make it, we wanted to restrict it to pretty minor changes.  
**Final Estimation**: 2	  
