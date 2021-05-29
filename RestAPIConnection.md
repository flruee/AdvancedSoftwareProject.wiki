# RestAPIConnection

This class was implemented as an easy way to call the REST API and to store all the query parameters in one place. It was implemented in python to allow the frontend code to easily import and use it, but is not dependent on it.  
  

```python
RestAPIConnection(filters=None,base_url="http://localhost:8888")
```
Arguments:  
* `filters`: Dictionary with filters as defined in the DB page. These filters will always be applied. e.g. {'latitude.eq': 10}. 
* `base_url`: url where the rest api resides.
## methods 


```python
set_filters(self, custom_filters)
```
sets the filters according to the custom_filters variable. if custom_filters is `{"price.ge":10}` then the filters will append this information. If custom_filters is `{"price.ge":None}` then the price variable will be removed from the filters
Arguments 
* `custom_filters`: Dictionary with filters as defined in the DB page. 

```python
get_listing_locations(self,res,custom_filters=None,append=True)
```
returns data from `base_url+/listing_location`.  
Arguments 
* `res`: list with a None object in it. This will serve as a pointer.  
* `custom_filters`: Dictionary with filters as defined in the DB page. custom_filters will be merged with self.filters for this call.
* `append`: Boolean signifing if `self.filters` and `custom_filters` should be merged or only `custom_filter` should be used.

```python
get_listing_detail(self,res,custom_filters=None,append=True)
```
returns data from `base_url+/listing_detail`.  

Arguments:  
* `res`:  list with a None object in it. This will serve as a pointer.  
* `custom_filters`: Dictionary with filters as defined in the DB page. custom_filters will be merged with self.filters for this call.
```python
getListingOther(self,res,custom_filters=None,append=True)
```
returns data from `base_url+/listing_other`.  

Arguments 
* `res`:  list with a None object in it. This will serve as a pointer.  
* `custom_filters`: Dictionary with filters as defined in the DB page. custom_filters will be merged with self.filters for this call.
* append: Boolean signifing if `self.filters` and `custom_filters` should be merged or only `custom_filter` should be used.

```python
get_village_category(self,res,custom_filters=None,append=True)
```
returns data from `base_url+/village_category`.  

Arguments:  
* `res`:  list with a None object in it. This will serve as a pointer.  
* `custom_filters`: Dictionary with filters as defined in the DB page. custom_filters will be merged with self.filters for this call.
* `append`: Boolean signifing if `self.filters` and `custom_filters` should be merged or only `custom_filter` should be used.

```python
get_reviews(self,res,custom_filters=None,append=True)
```
returns data from `base_url+/listing_reviews`.  

Arguments:  
* `res`:  list with a None object in it. This will serve as a pointer.  
* `custom_filters`: Dictionary with filters as defined in the DB page. custom_filters will be merged with self.filters for this call.
* `append`: Boolean signifing if `self.filters` and `custom_filters` should be merged or only `custom_filter` should be used.

  
```python
override_filter(self, custom_filters=None)
```
Merges `self.filters` with `custom_filters`.  
Arguments:  
* `custom_filters`: Dictionary with filters as defined in the DB page. 
  
Returns:  
* dictionary with filters.  

```python
_GET(self, res, url, custom_filters, append)
```
"Private" function.  
Executes the GET request to the REST API.  
Arguments:
* `res`:  list with a None object in it. This will serve as a pointer.  
* `url`: string with the url for the specific request.
* `custom_filters`: Dictionary with filters as defined in the DB page. 
* `append`: Boolean signifing if `self.filters` and `custom_filters` should be merged or only `custom_filter` should be used.

## Usage
This example shows how to get detail data for listing 10 in kivy.
```python
from kivy.app import App
...
def kivyFoo():
    custom_dict = {'id.eq': 10}
    listing_data = [None] #list content is mutable -> it can act as a pointer
    app = App.get_running_app() #RestApiConnection was initialised in the 'frontend/main.py' file, access it with this function
    app.api.get_detail_listing(listing_data,custom_dict) # data will be written in listing_data[0]
    #DONT DO THE FOLLOWING LINE
    #listing_data = app.api.getDetailListing(listing_data,custom_dict)

    #use listing_data[0]
    for listing in listing_data[0]:
        #Do stuff
```

This examples shows how to append to the filters.
```python
def set_village(village_name):  
    village_filter = {'village.eq': village_name} #sets village equal to village name
    app = App.get_running_app() # as above
    app.api.set_filters(village_filter)

def reset_village():
    village_filter = {'village.eq': None} # Will reset the village filter
    app = App.get_running_app() # as above
    app.api.set_filters(village_filter)
```