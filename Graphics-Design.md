#Graphics Design

##Layout
The layout for a Nobel Prize website should be able to show intelligence and elegance. The colors black, white and grey have a sense of intelligence and vintage, and that's why those colors are this website's color scheme. Some pages are dark while others are bright to have a nice contrast when navigating through the website. The navigation bar is probably the most important part of this website not only because of its functionality but it also shows up in every page. Having the navigation bar text in cursive shows formality and inverting the color is also playful. In the information pages, we added a blurry effect on the text box that contains the information to add layering into the website. This makes the text pop as the user reads it.

##Embedded images
Each instance of a model in our website contains a image that is relevant to the instance. We scrape the image using Google image search api. For example, a get call to `https://ajax.googleapis.com/ajax/services/search/images?v=1.0&q=Nobel%20prize` will return a list of images based on the query “Nobel prize.” We simply got the first image from the result set and put it on the website. For prize, we search using the query “nobel prize (year) (category)”. For laureate and country, we search with their name. 

This seems to be an naive implementation, but it performs surprisingly well. For image of prizes, we thought they are going to overlap with their respective laureate. It turns out if the prize has multiple laureates, this system is smart enough to find pictures where all laureates are present most of the time. 

In the future, we hope to embed other kinds of medias like videos or papers written by laureates. It will be marvelous to see all these information in association to the prize using such a simple method.