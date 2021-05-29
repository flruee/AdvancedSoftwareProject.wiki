# Rest api
## Table of Contents
[DB Models](https://github.com/flruee/AdvancedSoftwareProject/wiki/Rest-API#DB%20Models)  
[Operators](https://github.com/flruee/AdvancedSoftwareProject/wiki/Rest-API#Operators)  
[Queries](https://github.com/flruee/AdvancedSoftwareProject/wiki/Rest-API#Queries)  
[Setup](https://github.com/flruee/AdvancedSoftwareProject/wiki/Rest-API#Setup)

## DB Models
*listing_location*   
stores information relevant to location and filtering.  
example  
```
{

    "id": 2539,                       // The id of the listing
    "latitude": "40.647490000000005", // The latitude coordinate
    "longitude": "-73.97237",         // The longitude coordinate
    "price": 149,                     // The price/night
    "borough":"Brooklyn",             //The big neighborhood e.g. Bronx, Brooklyn
    "village": "Kensington",          //small neighborhood e.g. Harlem
    "total_listings_count": 6,        //total listings from the same host
    "is_superhost: false,             //if host is a superhost
    "guests_included":	1,            //maximum number of guests for listing
    "review_score": 98.0              //review score
}
```
  
*listing_detail*  
stores additional information relevant to the consumer.  
example  
```
 {
    "id": 2539,                                                                          // The id of the listing
    "thumbnail_url": null,                                                               // The url to the thumbnail if available
    "medium_url": null,                                                                  // The url to the medium sized picture of the listing if available
    "picture_url": "https://a0.muscache.com/im/pictures/a_picture.jpg?aki_policy=large", // The standard picture url
    "xl_picture_url": null,                                                              // The url to the XL sized picture if available
    "name": "Clean & quiet apt home by the park",                                        // name of the listing as described by the host
    "listing_url": "https://www.airbnb.com/rooms/2539",                                  // url to the listing
    "price": 149,                                                                        // price/night
    "summary": "Renovated apt home in elevator building.",                               // summary tect from the host
    "space": "Spacious, renovated, and clean apt home, one block to F train.",           // description text of the listing space by the host
    "description": "Renovated apt home in elevator building. Spacious,...",              // Further description text
    "neighborhood_overview": "Close to Prospect Park and Historic Ditmas Park",          // neighborhood overview text
    "transit": "Very close to F and G trains and Express bus into NY. ...",              // text describing transit details
    "access": Guests have full access to the kitchen, bathroom and living spaces.",      // text describing if guests have access to which part of the listing have access to
    "host_id": 2787,                                                                     // id of the host, usable in the host table
    "guests_included": 1,                                                                // maximum number of guests allowed in the listing
    "number_of_reviews": 9                                                               // The number of reviews the listing has
 }
```
  
*listing_other*  
stores other information.  
example  
```
{
    "id": 2539,                                 // The id of the listing
    "square_feet": 0,                           // The size of the listing in square feet (Mostly not defined)
    "property_type": "Apartment",               // The type of the listing, e.g. Apartment or Bungalow
    "room_type": "Private room",                // The type of the room e.g. private room or shared room
    "neighbourhood_cleansed": "Kensington",     // The village of the listing e.g. Harlem
    "neighbourhood_group_cleansed": "Brooklyn", // The borough of the listing e.g. Bronx
    "minimum_nights": 1,                        // The minimumnumber of nights one has to stay
    "maximum_nights": 730                       // The maximum number of nights one can stay
}
```
  
*listing_reviews*  
stores review ratings  
example  
```
{
    "id": 2539,                                // The id of the listing 
    "review_scores_rating": "98.0",            // aggregated review score (0-100)
    "review_scores_accuracy": "10.0",          // accuracy score (0-10)
    "review_scores_cleanliness": "10.0",       // cleanliness score (0-10)
    "review_scores_checkin": "10.0",           // checking score (0-10)
    "review_scores_communication": "10.0",     // communication score (0-10)
    "review_scores_location": "10.0",          // location score (0-10)
    "review_scores_value": "10.0"              // value score
}
```
  
*host*  
stores host data  
example
```
{
    "host_id": 2787,
    "host_location": "New York, New York, United States",
    "host_is_superhost": "f",
    "host_neighbourhood": "Gravesend",
    "host_listings_count": 6,
    "host_total_listings_count": 6,
    "host_identity_verified": "t",
    "calculated_host_listings_count": 6,
    "calculated_host_listings_count_entire_homes": 0,
    "calculated_host_listings_count_private_rooms": 5,
    "calculated_host_listings_count_shared_rooms": 1
}
```

*review*  
Data for a specific review  
example
```
{
    "listing_id": 2539, // Foreign Key listing   
    "review_id": 55688172,  
    "date": "2015-12-03T23:00:00.000Z",  
    "reviewer_id": 25160947,  
    "reviewer_name": "Peter",  
    "comments": "Great host "  
}
```
*village_category*  
stores village and activities/age range tuples.  
used to get valid villages based on user preferences, which then will be reused in listing_location
example
```
{
    "village": "Astoria",
    "age": "18-30"
    "interest": "Food"
}

```  
## Queries
### Adding Search Params
To add a search param to a request use ```URL:PORT/TABLENAME?COLUMNNAME.OPERATOR=VALUE```. To chain search parameters use `&` e.g.`http://localhost:8888/listing_location?latitude.le=70&longitude.eq=4`  
`URL:PORT` is the IP and port where the REST API resides.  
`TABLENAME`'s are given in the DB models section.  
`COLUMNNAME` is a columnname as defined in the db models section.  
The following `OPERATOR`'s are available:  
* `eq` for `==`, e.g. `/listing_location?borough.eq=Bronx` -> returns all listings in the Bronx.  
* `ge` for `>=`, e.g. `/listing_location?latitude.le=70.047` -> returns all listings with latitude <=70.047  
* `le` for `<=`, e.g. `/listing_location?longitude.ge=40.567` -> returns all listings with longitude >= 40.567  
* `in[]` for the sql `IN` operator,e.g. `/listing_location?village[]=Harlem&village[]=Astoria` -> returns all listings either in Harlem or Astoria  
  
`VALUE` is the value you want to send, note that if the value is a string you must enclose it in '' e.g. `'a string'`  


### GET
all GET requests can be expanded with `/ID` to get data for a specific id, naturally this query doesn't accept search parameters.   e.g. ```http://localhost:8888/listing_location/2539```  
  
  

**/listing_location**  
returns all location data. Accepts search params.  
Example requests:   
```http://localhost:8888/listing_location```  
```http://localhost:8888/listing_location?longitude.ge=-70&latitude.le=0```  
```http://localhost:8888/listing_location/2539```  
```
[

    {
        "id": 2539,
        "latitude": "40.647490000000005",
        "longitude": "-73.97237",
        "price": 149,
        "borough":"Brooklyn
        "village": "Kensington",          
        "total_listings_count": 6,
        "is_superhost: false,
        "guests_included": 1,
        "review_score": 98.0        
    }
]
```  

**/listing_detail**  
Connects to db with same name.  
Example requests:  
```http://localhost:8888/listing_detail``` NOTE: Try not to use this, since it delivers over 100MB of data  
```http://localhost:8888/listing_detail?&price.le=100&guests_included.ge=2```   
```http://localhost:8888/listing_detail/2539```   
```
[
  {
    "id": 2539,
    "thumbnail_url": null,
    "medium_url": null,
    "picture_url": "https://a0.muscache.com/im/pictures/3949d073-a02e-4ebc-aa9c-ac74f00eaa1f.jpg?aki_policy=large",
    "xl_picture_url": null,
    "name": "Clean & quiet apt home by the park",
    "listing_url": "https://www.airbnb.com/rooms/2539",
    "price": 149,
    "summary": "Renovated apt home in elevator building.",
    "space": "Spacious, renovated, and clean apt home, one block to F train, 25 minutes to lower Manhatten",
    "description": "Renovated apt home in elevator building. Spacious, renovated, and clean apt home, one block to F train, 25 minutes to lower Manhatten Close to Prospect Park and Historic Ditmas Park Very close to F and G trains and Express bus into NY.  The B and Q are closeby also. If this room is unavailable on your desired dates, check out our other rooms, such as:  https://www.airbnb.com/rooms/10267242",
    "neighborhood_overview": "Close to Prospect Park and Historic Ditmas Park",
    "transit": "Very close to F and G trains and Express bus into NY.  The B and Q are closeby also.",
    "access": null,
    "host_id": 2787,
    "guests_included": 1,
    "number_of_reviews": 9
  }
]
```  

**/listing_other**  
Connects to db with same name.   
Example request:  
```http://localhost:8888/listing_other```  
```http://localhost:8888/listing_other?square_feet.ge=100```  
```http://localhost:8888/listing_other/2539```  
```
[
  {
    "id": 2539,
    "square_feet": 0,
    "property_type": "Apartment",
    "room_type": "Private room",
    "neighbourhood_cleansed": "Kensington",
    "neighbourhood_group_cleansed": "Brooklyn",
    "minimum_nights": 1,
    "maximum_nights": 730
  }
]
```  

**/listing_reviews**  
Connects to db with same name.   
```http://localhost:8888/listing_reviews```  
```http://localhost:8888/listing_reviews?review_scores_cleanliness.ge=5```  
```http://localhost:8888/listing_reviews/2539```  
```
[
  {
    "id": 2539,
    "review_scores_rating": "98.0",
    "review_scores_accuracy": "10.0",
    "review_scores_cleanliness": "10.0",
    "review_scores_checkin": "10.0",
    "review_scores_communication": "10.0",
    "review_scores_location": "10.0",
    "review_scores_value": "10.0"
  }
]
```  

**/host**
Connects to db with same name.  
```http://localhost:8888/host```  
```http://localhost:8888/host?host_is_superhost.eq='t'```  
```http://localhost:8888/host/2787```  
```
[
  {
    "host_id": 2787,
    "host_location": "New York, New York, United States",
    "host_is_superhost": "f",
    "host_neighbourhood": "Gravesend",
    "host_listings_count": 6,
    "host_total_listings_count": 6,
    "host_identity_verified": "t",
    "calculated_host_listings_count": 6,
    "calculated_host_listings_count_entire_homes": 0,
    "calculated_host_listings_count_private_rooms": 5,
    "calculated_host_listings_count_shared_rooms": 1
  }
]
```  

**/reviews**  
returns all reviews for listing with _ID_. Accepts search params.  
NOTE: ```http://localhost:8888/reviews?id.eq=2595``` Here id is mapped to listing_id in the rest_api. This was made so that the restAPIConnection can work with it. If you want a specific review with a specific id use ```http://localhost:8888/reviews/ID``` instead.  

Example request:  
```http://localhost:8888/reviews``` NOTE: Too much data don't use this  
```http://localhost:8888/reviews?listing_id.eq=2595```  
```http://localhost:8888/reviews/17857```  
```
[
  {
    "listing_id": 2595,
    "id": 17857,
    "date": "2009-11-20T23:00:00.000Z",
    "reviewer_id": 50679,
    "reviewer_name": "Jean",
    "comments": "\"Notre séjour de trois nuits.\r\nNous avons apprécier L'appartement qui est très bien situé. Agréable, propre et bien soigné. C'est idéal pour une famille de 3 ou 4 personnes.\r\nPetits soucis en arrivant il y avait personne pour nous recevoir, et il manquait le savon pour la douche, le liquide vaisselle, nous les avons reçu de surlendemain. Il y a aussi le bruit du Métro de NY, donc une première nuit difficile si on est pas habitué. Jennifer est correcte le remboursement de la caution était très rapide.  A part ces petits détails notre court séjour c'est bien passé. \r\nSi j'ai la possibilité de revenir sur NY pour les vacances, je reprendrai à \"\"The Midtown Castle\"\"\r\nJean\r\nPossession - Ile de La Réunion\r\n\""
  }
]
```  
  
**/village_category**  
Connects to db with same name.  
example requests:  
```http://localhost:8888/village_category?interest.eq=Food```  
```
[
    {
        "village": "Astoria",
        "age":"18-30"
        "interest": "Food"
    }
]
```  
**/search_address**
returns latitude and longitude for a given location   
Example request:  
```http://localhost:8888/search_address?location=300%20Jay%20St,%20Brooklyn,%20NY%2011201,%20United%20States```  
```
{
  "lat": 40.695511,
  "lng": -73.987128
}
```
## Setup
Since github does not allow large files I splitted the db dump into multiple files.

#### Node

* Install all modules via `npm install`
* Build Database
  * via the setupDB folder
    * Change to the setupDB folder.
    * Create a folder *data*
    * <strike>Download~ the datasets from [here](http://data.insideairbnb.com/united-states/ny/new-york-city/2019-07-08/data/listings.csv.gz)
and [here](http://data.insideairbnb.com/united-states/ny/new-york-city/2019-07-08/data/reviews.csv.gz) and put them into *data*</strike><br/>It seems the website stopped hosting the datasets, so the data is already provided in 'setupDB/data'.
    * run questionairedictionnary.py
    * Modify the top of the setupDB.py file with your postgres credentials
    * run setupDB.py
  * via the db folder
    * Go to the *db* folder
    * Execute assembleDump.py
    * import the resulting file 'pg_dump.sql' into your database
* Create a file '.env' in the rest_api folder as follows:
```
PORT = //The port the rest api will listen to
DB_HOST = //The ip of the host, can also put localhost here
DB_USER = //your db username
DB_PASSWORD = //db username password
DB_NAME = //the db name
DB_PORT= //the port the db listens to (default: 5432)
```
* use `npm start` to start the api or `npm test` to execute all tests in '/test'


#### Docker
* Do everything as listed in the node section until create .env file.
- change your .env file to the following:  
```  
PORT = 8888  
DB_HOST = rest_api_postgres_1  
DB_USER = postgres  
DB_PASSWORD = aseisgreat  
DB_NAME = ase  
DB_PORT= 5432  
```
- go to /db and execute assembleDump.py  
    -> the file pg_dump.sql should appear in this folder  
- Install docker and docker-compose.  
- go to /rest_api and use `docker-compose build` and `docker-compose up`  
    -> rest_api and db should be built and run  
    -> rest_api should now run on localhost:PORT  