# Frontend of FairBnB Documentation

Technologies used: 
Python, Kivy

Why use python?
We as master students of data science are most familiar and comfortable with the language of python. It allows for highly readable and maintainable code. There is great community support online if one should run into problems.

Why use kivy?
Kivy is a multi-platform GUI opensource library designed for python. It is designed to write code which is reusable and deployable. Much can be achieved with few lines of code. Personal interest was a big factor. The project allowed for us to discover a new library to add to our skillsets.

## Quickstart
### Python
* use `pip install -r requirements.txt` for the dependencies
* use `python main.py start` to start the application. or `python main.py test` to execute the test.

### Docker (UNIX only)
* build the application with `docker build -t FairBNB`
* run the application with `sudo docker run -it --expose PORT -e DISPLAY=$DISPLAY --user 1000 --network="host" FairBNB`, where `PORT` is the port where the REST API runs (if the rest api runs on another computer omit it).  
  
Note: The rest api has to run or else the frontend will throw an error.
 

# frontend package

## Subpackages


* [frontend.components package](https://github.com/flruee/AdvancedSoftwareProject/wiki/frontend.components)
* [frontend.mapViewOverride package](https://github.com/flruee/AdvancedSoftwareProject/wiki/frontend.mapViewOverride)

## Submodules

## frontend.airbnbmapview module


### class frontend.airbnbmapview.AirbnbMapView(\*args, \*\*kwargs)
Bases: `kivy_garden.mapview.view.MapView`

This Class holds and displays the Map


#### firstCall( = True)

#### get_airbnb_in_fov(\*args)
query api for listings in fov. Fov defined by 4 corners of screen. places Clustermarkers & Markers wherever
there is a matching listing in our database.


#### listing_id_list( = [])

#### selected_id( = -1)
## frontend.listingDetail module


### class frontend.listingDetail.RoundedCornerLayout()
Bases: `kivymd.uix.boxlayout.MDBoxLayout`

Customised layout for rounded corners on listing-popup when clicking on marker


#### orientation( = 'vertical')
Orientation of the layout.

`orientation` is an `OptionProperty` and
defaults to ‘horizontal’. Can be ‘vertical’ or ‘horizontal’.


### frontend.listingDetail.listing_detail(listing_id, parent)
Fetches listing details when clicking on marker on map. First makes API get request then continues to arrange data
in widgets which is added to the Mapview Screen as popup.


* **Parameters**

    
    * **listing_id** (*int*)


    * **parent** (*widget*)



* **Returns**

    **popup**



* **Return type**

    widget



### frontend.listingDetail.open_link(url)
opens the url in browser


* **Parameters**

    **url** (*str*) – The url defined in the listing, clicked on by user


## frontend.main module

## Module contents

## Components

* Form
* Filtering
* Map
* Compare
***
### Form
#### _form.py_   
**set_neighborhood()**   
When the neighborhood drop-down menu is selected, it will display the value on it and call the borough filter   
   
**set_guest()**   
When the guest text-field is filled in and the input value is valid, it will call the guest filter   
   
**set_error_message()**   
When the guest input is wrong (not an integer between 1 to 16), it will display error message   
   
**set_age()**   
When the age drop-down menu is selected, it will display the value on it and call the age filter   
   
**set_interests()**   
When the interests chips are selected, it will change the color of chips and call the interests_filter   
   
**set_highrating()**   
When the high rating check box is ticked, it will call the rating_filter   
   
**set_superhost()**   
When the super host check box is ticked, it will call the superhost filter   
   
**set_fairfilter()**   
When the fair filter check box is ticked, it will call the fair filter   
   
**set_price()**   
When price is set by either slider of text-field, it will store the value of minimum and maximum price and update them on both slider and text-field   
   
**switch_to_mapscreen()**   
When search button is clicked, it will call the price filter and switch to the map page.   
   

#### _form.ky_
All the widgets seen on the search form are initialized. Once an option is modified, it directly sets the filter for the REST-API get request. The search button is simply to switch the screen to the map.

***


### Map
#### _airbnbmapview.py_
Inherits from the kivy_garden.mapview Mapview module. It initiates the mapview on the mapscreen of the app. It contains the function `get_airbnb_in_fov`, which as the name states fetches the listings defined by the latitude and longitude in view. The field of view is defined by the corners of the screen. The coordinates are used as arguments for the filter applied to the get call of our RESTapi. Finally, clustermarkers & single markers get applied to the mapview. A special, different marker gets applied to the listing which is being clicked on by the user.

#### _airbnbmapview.kv_
Markup for customising the mapview to our desires. We changed the default to comply with our needs.

#### _clustered_marker_layer.py_
Override to define sourcefiles.

#### _customCluster.py_
We defined our own image source for clusters since the default image was missing.


#### _airbnbMarker.py_
Image source definition since default was missing plus functionalities when clicked on. 
`on_release()`
when user clicks on marker it turns blue and popup is opened where the details of the listings are displayed.
`reset_marker()`
Once user clicks off the popup the marker returns to it's original state (red marker)


***


### CompareScreen/Wishlist

#### _load_bookmarked()_
We iterate over the listings of the /bookmarks folder and display them on the comparescreen. 
The widgets we define are:
* image: the image of the listing(via asyncimage, that the screen can load before the images have finished loading)
* roomtype_label: type of listing (whole appartment, room, house etc)
* title_label: the title of the listing, defined by host
* reviews_expansion: the reviews of the listing, if any exist
* guest_text: nr of guests that can stay, min/max nights the listing can be booked
* price_label: price of listing
* superhost_chip: a tag if the host happens to be a superhost (superhost is a principle defined by airbnb.com)
* star_icon, starlabel: rating of listing
* webbutton: button that opens listing page on airbnb.com in browser
* bookmarkbutton: button to remove the listing from wishlist
* loc_button: button that changes screen to mapscreen in order to show where it is located
* best_price_chip: The listing with the best price receives this badge (except if the listing has a price of 0$/night)
* best_rating_chip: The listing with the best rating score receives this badge (requires a minimum of 10 ratings)

#### _remove_wishlish_superboxes()_
is called when hitting the bookmarkbutton. Removes the listing from the wishlist and comparescreen.
