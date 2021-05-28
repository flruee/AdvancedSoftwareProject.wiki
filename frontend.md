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

***
### Form

#### Filtering


### Map
_airbnbmapview.py_
Inherits from the kivy_garden.mapview Mapview module. It initiates the mapview on the mapscreen of the app. It contains the function `get_airbnb_in_fov`, which as the name states fetches the listings defined by the latitude and longitude in view. The field of view is defined by the corners of the screen. The coordinates are used as arguments for the filter applied to the get call of our RESTapi. Finally, clustermarkers & single markers get applied to the mapview. A special, different marker gets applied to the listing which is being clicked on by the user.

_airbnbmapview.kv_
Markup for customising the mapview to our desires. We changed the default to comply with our needs.

_clustered_marker_layer.py_
flo

_customCluster.py_
We defined our own image source for clusters since the default image was missing.


_airbnbMarker.py_
Image source definition since default was missing plus functionalities when clicked on. 
`on_release()`
when user clicks on marker it turns blue and popup is opened where the details of the listings are displayed.
`reset_marker()`
Once user clicks off the popup the marker returns to it's original state (red marker)


### Compare

