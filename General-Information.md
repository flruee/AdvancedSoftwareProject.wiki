# General Informations

This page contains General informations about the project, e.g. how we did containerisation or used CI.  


## Table of Contents
[FairBNB](https://github.com/flruee/AdvancedSoftwareProject/wiki/General-Information#FairBNB)  
[Containerisation](https://github.com/flruee/AdvancedSoftwareProject/wiki/General-Information#Containerisation)  
[Testing and Continuous Integration](https://github.com/flruee/AdvancedSoftwareProject/wiki/General-Information#Testing-and-Continuous-Integration)  
[Git Process](https://github.com/flruee/AdvancedSoftwareProject/wiki/General-Information#Git-Process)  
[Project Organisation](https://github.com/flruee/AdvancedSoftwareProject/wiki/General-Information#Project-Organisation)  
[Documentation](https://github.com/flruee/AdvancedSoftwareProject/wiki/General-Information#Documentation)  
## FairBnB

### What is FairBnB

* ### idea and motivation
FairBnB is a university project created by Songyi Han, Ben Murphy & Florian Rüegsegger. 
The aim was to produce an application which processes and visualises a dataset. Furthermore, the task was to apply software engineering processes presented in the lecture. 
We had a selection of seven datasets of which we chose the airbnb data (New york) from kaggle.  We felt like it was the most interesting and all the members in the team had some sort of connection with it. We searched for more data to increase our possibilities to provide microservices. We stumbled upon many sites, where local residents of NY are complaining about not being able to afford any apartment in their own city due to high prices. One of the reasons they mention is airbnb. Investors acquire homes and end up listing them on airbnb since tourists are willing to pay a higher rent. This is where our first idea and ultimately the name of the project originates.
We decided to design an application which would filter out "unfair" listings by setting a limit for a host. If the user decides to toggle the "fair filter" a host on airbnb with more than three listings on airbnb would no longer appear in the search results. 
We then continued our research and discovered that the filters on airbnb are focusing on the listing rather than the person booking. Therefore, we implemented a homescreen where the user can input data such as: interests & age and in return would get listings returned closer to his or her desires. These options fit in great with the above mentioned fair filter. Finally, we added the price, rating, location (borough) & amount of guests filters. 
We completed the application by displaying the results on the map where the user can add them to a wishlist. 
Finally, the wishlist is displayed in a last screen where tags are being attached to the listing with the best price/best rating. There the user can simply click on the webbutton which leads him to the airbnb site, where he can book his stay in Newyork. 

So in short:
FairBnB is an AirBnB extension which focuses on returning results catered to the user by applying filters describing the guest rather than the listing. Additionally, if the guest feels inclined to support local residents by not staying at what is essentially a hotel service he can choose to apply the fair filter.

* ### Design of the application
Our application is structured by four microservices - RestAPI, form, map and compare. 

## Containerisation

### REST API
The REST API contains two Dockerfiles, one in "rest_api/" for the api and one in "rest_api/db" for the database. To ensure the two containers work with each other we also wrote a docker-compose file.  

### FairBNB
The implementation for the FairBNB containerisation proved difficult because of OS specific X-Server forwarding. While it works with linux (and probably macOS), we couldn't find an user friendly way for Windows and therefore omitted it for this OS.  
For linux the command to run the container is `sudo docker run -it --expose PORT -e DISPLAY=$DISPLAY --user 1000 --network="host"`, where PORT is the port the REST API is running (only if it runs on the same computer). 

## Testing and Continuous Integration
### Testing
For the rest api unittests were written which were automatically executed on the Travis CI servers. On the rest api connection side we perform integration tests. On the frontend we performed code reviews after developing each feature.

### Continuous Integration
The tool we used to ensure our continuous integration pipeline was Travis CI. Furthermore, we used sonarcloud to display our code quality. Sonarcloud enabled us to fix potential bugs and code smells introduced into the codebase. We chose Sonarcloud because integration with Travis CI and consequently github was trivial. We chose Travis CI because it was quick and easy to integrate with our git repository on github.com. It allowed for immediate feedback after building by signalling on github whether or not the build was successful or not. 
When a new commit was made it automatically triggered a new build. 
Towards the end of our project we ran out of free tokens on Travis CI. Therefore, we decided to fork the project and use a secondary Travis CI account to continue our CI pipeline.

### The build process on Travis CI
We defined the build process in the .travis.yml file. It consists of the following stages:

- Build rest api docker image: builds a docker image for the database and the rest api, then pushes those to [dockerhub](https://hub.docker.com/repository/docker/moerfi/fairbnb)
- Build FairBNB docker image: builds a docker image for the frontend application and pushes it to [dockerhub](https://hub.docker.com/repository/docker/moerfi/fairbnb)
- test: builds a dummy database, then executes tests for the rest api and the frontend application. Finally the whole code is analized by [sonarcloud](https://sonarcloud.io/dashboard?id=flruee_AdvancedSoftwareProject).

## Git Process

All source files were committed to a git repository and we split up git into two main branches

* Main
* Development

### Main Branch
This is where our production code is running. A stable version of the current features. Once a new stable version was developed we made a pull request from the Development branch. A stable version is by our definition a successful build on Travis CI.

### Development Branch
This is the branch for pre-production code. From this branch every member of the team created their own local branches for individual features.
As soon as the feature was completed on the featurebranch, we pulled the remote Development into the local Development branch and resolved any merge conflicts that would arise. We performed local tests before finally pushing to the remote Development branch.

### Other Branches
We used temporay branches to implement bigger features, e.g. the first implementation of the rest api. For minor fixes/changes we didn't bother to branch.  
  
Please refer to the git-history.txt (root directory) to see the git branching graph
    
We commit total --- times and merged changes at least a daily basis.     
<img width="567" alt="pull_request" src="https://user-images.githubusercontent.com/40763359/120106902-21ea7700-c15f-11eb-989e-939921cba21f.png">     
    




## Project Organisation
We conducted weekly zoom meetings to discuss the current and future tasks and help each other out. In order to discuss minor tasks we used a WhatsApp group chat. Lastly, Trello was used to display our kanban board. The kanban board was divided into six columns: Backlog, Design, To Do, Doing Code Review and Done.    
    
We split up the time available to us into five sprints:
* `sprint 0 (08.Mar-28.Mar)` *Design the project*    
Choose datasets, Design the prototype, Writing a proposal and Setup Gitlab & CI pipeline
* `sprint 1 (28.Mar-9.Apr)` *Setup Dataset and API*   
Plan: save the user data to json file locally, setup the API   
Test: SonarCloud for API 
Deploy: Dockerize API     
* `sprint 2 (10.Apr-1.May)` *Building filters and mapview  & Setup test automation*         
Plan: Building frontend and backend of home and map page   
Build: Search form, search filters and cluster markers       
Test:         
* `sprint 3 (2.May-15.May)` *Building search form/compare screen*      
Plan: Building frontend and backend of home and wish list page  
build: search filters, bookmark
Test:    
Deploy: Dockerize frontend   
* `sprint 4 (16.May-30.May)` *Final bug fix & Distribution*          
Plan: finalize the app and deploy   
Build:     
Test: general final test    
Deploy: Dockerize
Release:         

    
The individual tasks were marked with a label corresponding to each sprint.    
Additionally, there is a fifth label: `code review` and `documentation`, which we added throughout the project. Feedback was delivered via WhatsApp.    
    
Screenshot of our Kanban Board on Trello    
![image1](https://user-images.githubusercontent.com/55541119/120083329-3f203680-c0c8-11eb-838c-c7ee4a6e1735.PNG)

Screenshots of corresponding Gantt chart
![kanban1](https://user-images.githubusercontent.com/55541119/120100306-67e41280-c140-11eb-9f08-52fc71acd78a.jpeg)
![kanban2](https://user-images.githubusercontent.com/55541119/120100308-687ca900-c140-11eb-9e52-3ac75c1e1b11.jpeg)
![kanban3](https://user-images.githubusercontent.com/55541119/120100310-687ca900-c140-11eb-9440-a1c6934240e2.jpeg)

## Documentation
We used `sphinx` for the documentation of the FairBNB app. We wanted to setup all on a seperate readthedocs page. However since readthedocs tries to build the application and can't (because of X-server issues), we used sphinx to create markdown files,copy pasted and linked them in the wiki.  
The rest-api and restAPIConnection was documented by hand.  
