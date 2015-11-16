#Hosting
##Specification
We used a server from Rackspace to host our website. The server is "general purpose", runs on Ubuntu 14.04 LTS, and has 1 GB of RAM. According to Rackspace, "general purpose" means "Great for web servers, batch processing, network appliances, email database, and most general purpose computing workloads. Storage is high-performance, RAID 10-protected SSD." This kind of server seems to be exactly what we need. Below is more specification on the server:

![](https://github.com/rickliao/NobelPrize/blob/master/static/spec.png)

Needless to say, the server contains all the software and libraries required by our website, including Python3 and the various flask extensions as mentioned throughout the wiki.

##Security
We disabled the ability to log in to the server through passwords, so the only way to log in is through matching public and private key pairs. We also closed all ports on the server except the one that is running the website.

##Running the website
We used [Flask](http://flask.pocoo.org/) in conjunction of Python to run the website. To run the website, simply clone the repository from github and run `python3 app.py`. 