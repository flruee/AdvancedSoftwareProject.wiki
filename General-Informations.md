# General Informations

This page contains General informations about the project, e.g. how we did containerisation or used CI.  


## Table of Contents
[FairBNB](https://github.com/flruee/AdvancedSoftwareProject/wiki#FairBNB)  
[Containerisation](https://github.com/flruee/AdvancedSoftwareProject/wiki#Containerisation)  
[Continuous Integration](https://github.com/flruee/AdvancedSoftwareProject/wiki#Continuous%20Integration)  
[Git Process](https://github.com/flruee/AdvancedSoftwareProject/wiki#Git%20Process)  
[Project Architecture](https://github.com/flruee/AdvancedSoftwareProject/wiki#Continuous%20Integration#Project%20Architecture)
## FairBnB

### What is FairBnB

FairBnB is a university project created by Songyi Han, Ben Murphy & Florian Rüegsegger. 
The aim was to produce an application which processes and visualises a dataset. Furthermore, the task was to apply software engineering processes presented in the lecture. 
We had a selection of seven datasets of which we chose the airbnb data (New york) from kaggle.  We felt like it was the most interesting and all the members in the team had some sort of connection with it. We searched for more data to increase our possibilities to provide microservices. We stumbled upon many sites, where local residents of NY are complaining about not being able to afford any apartment in their own city due to high prices. One of the reasons they mention is airbnb. Investors acquire homes and end up listing them on airbnb since tourists are willing to pay a higher rent. This is where our first idea and ultimately the name of the project originates.
We decided to design an application which would filter out "unfair" listings by setting a limit for a host. If the user decides to toggle the "fair filter" a host on airbnb with more than three listings on airbnb would no longer appear in the search results. 
We then continued our research and discovered that the filters on airbnb are focusing on the listing rather than the person booking. Therefore, we implemented a homescreen where the user can input data such as: interests & age and in return would get listings returned closer to his or her desires. These options fit in great with the above mentioned fair filter. Finally, we added the price, rating, location (borough) & amount of guests filters. 
We completed the application by displaying the results on the map where the user can add them to a wishlist. 
Finally, the wishlist is displayed in a last screen where tags are being attached to the listing with the best price/best rating. There the user can simply click on the webbutton which leads him to the airbnb site, where he can book his stay in Newyork. 

So in short:
FairBnB is an AirBnB extension which focuses on returning results catered to the user by applying filters describing the guest rather than the listing. Additionally, if the guest feels inclined to support local residents by not staying at what is essentially a hotel service he can choose to apply the fair filter.
 

## Containerisation

### REST API
The REST API contains two Dockerfiles, one in "rest_api/" for the api and one in "rest_api/db" for the database. To ensure the two containers work with each other we also wrote a docker-compose file.  

### FairBNB
The implementation for the FairBNB containerisation proved difficult because of OS specific X-Server forwarding. While it works with linux (and probably macOS), we couldn't find an user friendly way for Windows and therefore omitted it for this OS.  
For linux the command to run the container is `sudo docker run -it --expose PORT -e DISPLAY=$DISPLAY --user 1000 --network="host"`, where PORT is the port the REST API is running (only if it runs on the same computer). 

## Continuous Integration

The tool we used to ensure our continuous integration pipeline was Travis CI. Furthermore, we used sonarcloud to display our code quality.
We chose Travis CI because it was quick and easy to integrate with our git repository on github.com. It allowed for immediate feedback after building by signalling on github whether or not the build was successful or not. 
When a new commit was made it automatically triggered a new build. 

### The build process on Travis CI
We defined the build process in the .travis.yml file. It consists of the following stages:

- 

### sonarcloud

- 
## Git Process

We split up git into two main branches

* Main
* Development

### Main Branch
This is where our production code is running. A stable version of the current features. Once a new stable version was developed we made a pull request from the Development branch. A stable version is by our definition a successful build on Travis CI.

### Development Branch
This is the branch for pre-production code. From this branch every member of the team created their own local branches for individual features.
We followed a git workflow to ensure merge conflicts were resolved locally while ensuring the new feature would not break the rest of the codebase.
It was as following:
Before starting work:
* pull into local development branch
* git checkout -b <name of feature> (create a new branch, if you have not worked on it before)
Work:
* write code for feature
After finishing work:
* git add . / git commit -m <message>
* git checkout Development
* git pull (Project member might have pushed code in the meantime)
* git checkout <name of feature>
* git merge Development (resolve any merge conflicts)
* test the new codebase locally
* git checkout Development
* git merge <name of feature> (will work automatically since merge conflicts were resolved before)
* push and delete feature branch

 As soon as the feature was completed on the featurebranch, we pulled the remote Development into the local Development branch. Next we merged the development branch into the featurebranch and resolved any merge conflicts that would arise. Finally, after successful local testing it got merged into the local development branch, the feature branch got deleted and the development branch got pushed to the remote development branch. 

## Project Architecture of FairBnB

The FairBnB project hierarchy is built as follows:

* FairBnB
* * frontend
* * * form
* * * map
* * * compare

* rest_api
* * db
* * setupDB
