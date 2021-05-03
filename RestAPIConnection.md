# RestAPIConnection
```python
RestAPIConnection(filters=None,base_url="http://localhost:8888")
```
Arguments:  
* `filters`: Dictionary with filters as defined in the DB page. These filters will always be applied. e.g. {'latitude.eq': 10}. 
* `base_url`: url where the rest api resides.
## methods 



```python
getListingLocations(self,res,custom_filters=None)
```
returns data from `base_url+/listing_location`.  
Arguments 
* `res`: list with a None object in it. This will serve as a pointer.  
* `custom_filters`: Dictionary with filters as defined in the DB page. custom_filters will be merged with self.filters for this call.

```python
getListingDetail(self,res,custom_filters=None)
```
returns data from `base_url+/listing_detail`.  

Arguments:  
* `res`:  list with a None object in it. This will serve as a pointer.  
* `custom_filters`: Dictionary with filters as defined in the DB page. custom_filters will be merged with self.filters for this call.
```python
getListingOther(self,res,custom_filters=None)
```
returns data from `base_url+/listing_other`.  

Arguments 
* `res`:  list with a None object in it. This will serve as a pointer.  
* `custom_filters`: Dictionary with filters as defined in the DB page. custom_filters will be merged with self.filters for this call.

## Usage

This example shows how to get detail data for listing 10 in kivy.
```python
from kivy.app import App

...
def kivyFoo():
    custom_dict = {'id': 10}
    listing_data = [None] #list content is mutable -> it can act as a pointer
    app = App.get_running_app() #RestApiConnection was initialised in the main file, access it with this function
    app.api.getDetailListing(listing_data,custom_dict) # data will be written in listing_data[0]
    #DONT DO THE FOLLOWING LINE
    #listing_data = app.api.getDetailListing(listing_data,custom_dict)

    #use listing_data[0]
```