# Frontend of FairBnB Documentation

Technologies used: 
Python, Kivy

Why use python?
We as master students of data science are most familiar and comfortable with the language of python. It allows for highly readable and maintainable code. There is great community support online if one should run into problems.

Why use kivy?
Kivy is a multi-platform GUI opensource library designed for python. It is designed to write code which is reusable and deployable. Much can be achieved with few lines of code. Personal interest was a big factor. The project allowed for us to discover a new library to add to our skillsets.



## Components

* Form
* Filtering
* Map
* Compare
***
### Form

#### Filtering

***


### Map
#### _airbnbmapview.py_
Inherits from the kivy_garden.mapview Mapview module. It initiates the mapview on the mapscreen of the app. It contains the function `get_airbnb_in_fov`, which as the name states fetches the listings defined by the latitude and longitude in view. The field of view is defined by the corners of the screen. The coordinates are used as arguments for the filter applied to the get call of our RESTapi. Finally, clustermarkers & single markers get applied to the mapview. A special, different marker gets applied to the listing which is being clicked on by the user.

#### _airbnbmapview.kv_
Markup for customising the mapview to our desires. We changed the default to comply with our needs.

#### _clustered_marker_layer.py_
flo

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
