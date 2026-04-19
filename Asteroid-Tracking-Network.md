The Asteroid Tracking Network comprises professional observatories and amateur astronomers around Kerbin seeking to keep the planet aware of threats from outer space. One day the Kerbal Space Agency may actually be able to do something about them but until then early warning will hopefully allow civilization a better chance at survival than it had after the [impact event](http://www.kerbalspace.agency/?page_id=697&target=history) that nearly destroyed it. The ATN regularly publishes its [catalog](https://docs.google.com/spreadsheets/d/1yxfSakVyXV6DjhCwqhDfXoKxtN6H0D8ezG3p7X2j7w4/edit?usp=sharing) of known asteroids and comets, which is represented in this view of the Kerbol system.

![wikiatn1](https://github.com/user-attachments/assets/6b70d93a-4c8a-4b06-9e00-7e5f529ce721)

Once the [Orbital View](https://github.com/KSAMissionCtrl/OpsTracker/wiki/Orbital-View) is populated it will become interactive and behave similar to other system views. The main exception is due to performance issues the movement of the view will not come to a gradual halt when the mouse is released but instead stop immediately to allow for selections to take place easily.

Because motion at this scale over short periods of time is irrelevant, and to save on performance, the positions of the objects do not update unless the catalog view is reloaded.

The main catalog file is several MB in size and if you switch away from the ATN view before it finishes loading (status is displayed in the lower-right corner) it will finish loading in the background so if you come back it can start populating the figure immediately.

# Display Options

There are a few behavioral differences to the figure display options at the bottom compared to other system orbital views:

* **Show Nodes** - This option will only affect selected orbits, even if all orbits are shown
* **Show Orbits** - This is unchecked by default as it does further degrade performance when enabled. It is on initially, despite slowing the population process, to make it easier to see new objects being added as clutter increases
* **Show Spheres of Influence** - System bodies will still scale down to real size and SOIs will be visible to scale but all position markers will be reduced to just 1px in size. This doesn't have any real effect on improving performance but does allow you to better see the distribution of objects. Although more difficult, object selection can still take place with the mouse

You can reset the display options and the view of the system by left-clicking on the reset icon in the upper-left corner. This will not have an affect on filter selection.

# Body/Object Info

![wikiatninfo](https://github.com/user-attachments/assets/0d0d0fe8-314f-4598-aeeb-ba50a268fa90)

Selecting an object will open up the information dialog with more details about it from the ATN catalog, which can vary depending on the type of object and the nature of its orbit.

Selecting a body will show its information just like in other system views however you will not get the option to visit the body's system or view its orbits as that is not the purpose of this view.

# Filter Options

![wikiatn2](https://github.com/user-attachments/assets/175df311-d7b3-4154-93e8-064cfe2de295)

You can de-clutter the view by using the filter controls at the top of the figure. It will display a count of the asteroids left in the view compared to the total catalog count when any filters are enabled. While most are self-explanatory, here are some additional details:

* **Discovered After** - Only asteroids discovered after this date will be shown. If you try to set it before the first discovered asteroid in the catalog, it will be set to that date. If you try to set it after Discovered Before, it will equal that date
* **Discovered Before** - Only asteroids discovered before this date will be shown. If you try to set it past the current date, it will reset to the last-known discovery date in the catalog. If you try to set it before Discovered After, it will equal that date
* **Only Encounters** - When selected, of any objects currently visible it will remove any that are not known to encounter a body's SOI sometime in the future

All filter options are compiled from available catalog objects, so there aren't any which when active alone will show zero objects. You can right-click the reset icon in the upper-right corner if you want to reset all the filters but not otherwise affect the state of the figure.

## Filter Controls

Left-click item: The item is selected or unselected, all other items are unaffected  
Right-click item: The item becomes the only one selected in the list

You can also click on the "caption", or the first item in the list for additional behaviors.

Left-click: All items in the list are unselected  
Right-click: Selection of items in the list is reversed

# Object Search

The search box under the filter options can be used to find a specific object by its UID, which is the same designation it has in the ATN catalog. The search will select the item if it finds it among the visible objects. It will not find and show the object if it has been filtered out.

Objects that have been given names (like Meeny) will only be searchable by their original UID designation, which is noted with a comment in the catalog.

# CSV Data Export

In the lower-right corner of the figure is an icon you can click to download a file of comma separated values containing the catalog data and orbital properties of all objects currently visible in the figure.
