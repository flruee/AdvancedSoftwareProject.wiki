# frontend.components package


* [frontend.components.compare package](https://github.com/flruee/AdvancedSoftwareProject/wiki/frontend.components.compare)



* [frontend.components.filtering package](https://github.com/flruee/AdvancedSoftwareProject/wiki/frontend.components.filtering)





* [frontend.components.form package](https://github.com/flruee/AdvancedSoftwareProject/wiki/frontend.components.form)




* [frontend.components.map package](https://github.com/flruee/AdvancedSoftwareProject/wiki/frontend.components.map)


## Submodules

## frontend.components.ListingSaveButton module


### class frontend.components.ListingSaveButton.ListingSaveButton(data, pos_hint=None, opposite_colors=None, icon=None, \*\*kwargs)
Bases: `kivymd.uix.button.MDIconButton`

Customised Button for adding/removing listings to wishlist. Also adjusts icon from heart-outline to heart depending
which state it is in. It is also used on the comparescreen where the icon is displayed as a trash icon and used to
remove listings from the wishlist. The listings are added/removed by saving the listing details to a json file in
the /bookmarks directory.


#### background_color( = [0, 0, 1, 1])

#### bookmark()
stores the assigned data as a file LISTING_ID.json in the folder bookmarks


#### on_press()

#### remove_bookmark(child)
Removes bookmark


* **Returns**

    **child**



* **Return type**

    widget



#### size_hint( = (None, None))
Size hint.

`size_hint` is a `ReferenceListProperty` of
(`size_hint_x`, `size_hint_y`) properties.

See `size_hint_x` for more information.
