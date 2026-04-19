When in the [Orbital View](https://github.com/KSAMissionCtrl/OpsTracker/wiki/Orbital-View) you can select a body and be given the option to view its surface map if such data is available. Clicking this option will hide the Orbital View and load a [Leaflet](http://leafletjs.com/) map you can interact with in various ways. You can return to the Orbital View by clicking the Close button beneath the Zoom & Fullscreen controls, or clicking again on the body in the [Operations Menu](https://github.com/KSAMissionCtrl/OpsTracker/wiki/Operations-Menu).

![surface map](https://github.com/user-attachments/assets/05527838-8180-4b42-b8e1-6d2a7e9a1e7b)

# Map Interaction

The following mouse and keyboard controls can be used to manipulate the map. For keyboard control you may need to click anywhere on the map to give it focus:

* **Zoom** - using the mouse wheel or +/- numpad keys will zoom the map in and out, focused on the current position of the cursor or view
* **Pan** - clicking and holding the left or middle mouse button or using the arrow keys will let you drag or move the view around. 
* **Context Menu** - right-clicking on the map will show a context menu with the option to save the coordinates of the mouse cursor to the clipboard

Clicking on paths and markers can open popups with additional details. Multiple popups can exist on the map at once and some can be closed individually with X markers in the upper-right corner. 

# General Map Controls

In the upper-left corner you will find the Zoom control, which you can click to zoom in and out until the max/min zoom levels are reached, at which point the + or - will become disabled. Beneath the zoom control is the option to take the map into a fullscreen view, which you can exit out of with the Esc key. Additional controls may appear here and are detailed in their related Wiki areas.

In the lower-left you will find the Cursor Information control, which will tell you details about what lies beneath the current cursor position. Above the control is a scale bar for the current view.

In the upper-right corner you will find the **Layers Control**, which you can use to show and hide various elements on the map.

All map controls are hidden when the cursor is not over the map.

# Layers Control

![Layers Control](https://github.com/user-attachments/assets/12cd65af-f32e-4e4a-84fb-3ff6cd6d19d1)

The Layers control will contain any elements that can be added or removed from the map. At the top will be a listing of different Base Layers, which can include aerial/satellite, terrain elevation, slope or biome depending on the data that is available for that body. This will determine the tiles that show for the surface.

Beneath the Base Layers will be optional layers that can include markers and paths. They will appear depending on the existence of data for them:

* **Sun/Terminator** - This layer will show the current position of the sun and the night/day areas of the body. It is updated once every second.
* **Labels** - The names of craters, rivers, lakes, cities, locations, etc will be marked with labels. Hovering over the label marker will show the name of the feature, clicking on it will center and zoom the map in closer on that location
* **Flags** - While not always actual flags planted on the surface, these markers do note mission-specific locations, and you can click on each of them to learn details
* **Points of Interest** - Locations on the surface that one might find interesting are marked with these pins. Clicking on them will reveal what makes this location worth mentioning
* **Anomalies** - Strange signatures picked up by orbiting probes or surface exploration are marked with these pins. Clicking on them will reveal whatever additional information, if any, has been collected about this signature
* **Ground Stations** - Locations of any dish or antenna structures on the surface that provide mission communication support. Clicking on them will reveal additional details. They will also have horizon circles that show how far they can see
* **Airports** - Locations of surface installations that can handle the takeoff/landing of aircraft. Clicking on them will reveal additional details
* **KerBalloon Launches** - Locations where KerBalloons have been released during missions. Clicking on them will reveal additional details
* **Custom Pins** - This layer will include any pins added to the map through the **URL Commands**
* **Orbital Tracks** - This grouping will contain surface paths for orbital vessels, asteroids and moons if they exist at the time
* **Flight Tracks** - This grouping will contain surface paths for recorded atmospheric flight missions

While data is being loaded into the map the **Layers Control** will remain visible and expanded with a loading icon visible even when the cursor is off the map.

# Measurement Control

![Measurement Control](https://github.com/user-attachments/assets/df35b5a7-0258-4fb1-8f78-94474b5d3a4e)

Clicking on the ruler button in the upper-left of the map will allow you to measure distances across the surface of the currently loaded body. Click anywhere on the map to begin drawing a line that will read out distance as it is extended across the map. Clicking again once will place a waypoint and allow the path to move in a new direction. Double-clicking will end the path and display a list of all the points placed. You can then start to draw as many additional paths as you want. Clicking the ruler button will deactivate the measurement tool and erase all the paths - they are not saved. If you want to remove individual paths you can click the X in the end measurement bubble. If multiple paths are laid down, you can click once on the end measurement bubble if you want to re-open the popup containing a list of the waypoint coordinates.

**NOTE** The original plugin was giving results that were off roughly by a factor of 10. This has been corrected but not with much accuracy over long distances. If you are covering more than a few hundred kilometers we recommend using the waypoint coordinates output and copying them into our [online tool](http://kerbalspace.agency/Tracker/distance.htm) for more accurate distance measurement. We will look into a more accurate correction for a later update.

# Surface Paths

## Orbital Tracks

If there are any moons, asteroids or vessels in orbit over the body, their surface paths will be calculated and plotted for display, allowing you to see exactly where and when they pass over areas of the map. Each path is calculated for one full orbit or 24 hours, whichever is less. Orbits that have <1° of inclination will only be calculated from one end of the map to the other, which doesn't always equate to a full orbit. Each object will have a category type that can be shown/hidden via the **Layers Control**, which will also show/hide any popups and markers attached to that layer.

![Orbital Tracks](https://github.com/user-attachments/assets/a8680709-e782-4f9d-8ac7-4caeb5cff781)

### Marker Selection

You can click on a position marker to display a popup that will identify it and provide details on its position. If it is not a body, its surface path will share color with others of its type, so the path will turn a neutral green and allow it to be clearly seen.

If the object is a body, you will have the option to view that body's 3D figure and see any orbits around it. If the object is a vessel/asteroid you will have the option to view the [Vessel Details](https://github.com/KSAMissionCtrl/OpsTracker/wiki/Vessel-Details) page for it. If the object is a transient asteroid, it will just contain extra information from the [Asteroid Tracking Network](https://github.com/KSAMissionCtrl/OpsTracker/wiki/Asteroid-Tracking-Network) catalog about it.

All markers have the option to Lock On/Off, which tells the map to keep it centered as it moves or not. This will only go into effect while the popup is displayed. The text is the command, not the status of the lock - so "Lock Off" means it is currently locked on and clicking the option will disable the lock.

With the position marker selected Ap/Pe markers may appear along the surface path to denote when the object reaches its furthest and nearest point to the body. You can click on these markers to display more information. Lack of one or both of these markers could be because the object is in a perfect circular orbit or the 24 hour max plot was not enough time to reach any or both apses. They also are removed when the position marker passes them.

If the object is entering the atmosphere or leaving an SOI, the surface path will terminate in a marker at that time. This marker will contain similar information to Ap/Pe markers to let you know when the event will happen and what type of event it will be. After the event occurs, the popup will update with a generic message to remind you to standby for a data update.

### Path Selection

When hovering your cursor over a surface path, a popup will travel along with it denoting the date and time the vessel will reach that position. Clicking on the path will open a popup identifying the object the path belongs to and additional details about its position at that time. You then have the option to open the position marker popup, which will automatically enable the lock to center it in the view.

## Flight Tracks

Aircraft in the Inactive Vessels section of the [Operations Menu](https://github.com/KSAMissionCtrl/OpsTracker/wiki/Operations-Menu) can be selected to show their flight history as a surface path on the map of Kerbin. You can add as many aircraft plots to the map as you wish by selecting them from the menu. They will not appear when viewing [Vessel Details](https://github.com/KSAMissionCtrl/OpsTracker/wiki/Vessel-Details) but will be re-loaded when the Surface Map is displayed again. Track colors are assigned in a fixed order that loops and have no meaning other than to distinguish paths from one another. Due to the number of tracks that can be displayed, a group show/hide checkbox is provided.

![Flight Tracks](https://github.com/user-attachments/assets/7c8fb71a-9a97-41d1-9abb-9e9e2b33039f)

You can hover over the surface track for details of that point in the flight. Clicking on the line will create a static popup with the data from that point in the flight along with the following options:

### Timeline Controls

These controls allow you to traverse the mission timeline forwards or backwards. To do so in single-step increments use the < and > buttons. Clicking once on either the << or >> buttons will update the timeline and then continue to automatically update it in the given direction once every second. Click the same button to stop the update or click the other button to reverse the update. If the timeline is auto-updating you can still use the single-step buttons to work the opposite direction or speed up the current direction but this will not stop the auto-update. The popup will stay centered in the map to keep the mouse cursor over the buttons. When you reach the start or end of the mission the appropriate buttons will grey out and become unusable until the timeline is advanced in the opposite direction.

### Mission Info

![Mission Info](https://github.com/user-attachments/assets/0a9ef5b4-a3e5-42b5-8b4a-6b36cb58a649)

This information appears in a dialog box and allows you to see a photo from the flight, details about the mission itself and a link to the mission report. Links within the mission description can be clicked to show pins on the map marking mission-relevant locations. To prevent you from selecting another path, the dialog will not allow other interactions on the map until it is closed.

### Remove Track

While you can show/hide the track using the **Layer Control**, removing it also removes it from the control. You will have to select it in the [Operations Menu](https://github.com/KSAMissionCtrl/OpsTracker/wiki/Operations-Menu) to bring it back into view. Removed paths will also not be re-added to the map when returning from a [Vessel Details](https://github.com/KSAMissionCtrl/OpsTracker/wiki/Vessel-Details) page.

### Show Altitude

Showing the altitude will redraw the path as a heat line with various colors representing various heights above sea level. A key will appear in the lower-right map corner as the values of the colors changes depending on the highest point in the mission. The option will change to Hide Altitude to allow you to return the path to its former solid color.

### Download CSV

You can download all the flight data as a comma separated values file by clicking on this option.

### Animate Flight

This will frame the entire flight within the view and snake the path along the direction of the flight from start to finish so you can see how it was flown.

# Ground Stations

![Ground Stations](https://github.com/user-attachments/assets/387b83f3-c786-4622-9030-c196050464c4)

When the Ground Stations layer is active, position markers will have a horizon circle rendered around them. This depicts how much of the surface they can see from their current position in orbit. The circles around the ground stations depict how far out to the horizon they can see. Whichever marker has the bigger circle, the other marker must be within it for both markers to be visible to one another.

It's important to note that while an object may be able to _see_ a ground station, this does not mean it has an antenna with the range to communicate with it, or that it is even actively communicating with it even if it can. For this you will want to check the [Deep Space Network](https://github.com/KSAMissionCtrl/OpsTracker/wiki/Deep-Space-Network) or the [Vessel Details](https://github.com/KSAMissionCtrl/OpsTracker/wiki/Vessel-Details) page for the object.

# KerBalloon Launches

![KerBalloon Launches](https://github.com/user-attachments/assets/317f7602-5712-44da-abcd-60142e6b4781)

This layer lets you not only see the position of every successful release of a KerBalloon on the body's surface, additional controls will appear in the top left corner to filter them. Each drop-down is self-explanatory and you can track which filters are active by noting a check mark next to the item.

## Filter Controls

Left-click item: The item is selected or unselected, all other items are unaffected  
Right-click item: The item becomes the only one selected in the list

You can also click on the "caption", or the first item in the list for additional behaviors.

Left-click: All items in the list are unselected  
Right-click: Selection of items in the list is reversed

# URL Commands

You can add several commands to the end of the URL to perform actions to the surface map upon page load. Variables enclosed in [] are optional. These commands will only have an effect for bodies with a surface map available. All commands can be used together unless otherwise specified.

* `&loc=lat,lng,[popup text]` - Adds a pin to the map at the given coordinates, with an optional popup. If only one pin is added, it will be focused on and the popup made visible after page load. If multiple pins are added, the map will zoom in as much as possible while still being able to see all the pins. Example showing three pins: `http://ops.kerbalspace.agency/?body=Kerbin-System&loc=12.3658,-2.241587,1st pin&loc=-6.354,25,2nd pin goes <b>BOOM</b>&loc=55,105`
* `&center=lat,lng` - Will zoom in and center the view at this point upon loading the map. Example: http://ops.kerbalspace.agency/?body=Kerbin-System&center=0,-74
* `&layers=layerNames` - Display the given layer(s) upon map load, using their names or in some cases shorthand. Example 1: [http://ops.kerbalspace.agency/?body=Kerbin-System&layer=poi,label](http://ops.kerbalspace.agency/?body=Kerbin-System&layers=poi,label). The comma separator, or any separator, is also not required. Example 2: `http://ops.kerbalspace.agency/?body=Kerbin-System&layers=points of interest flaglabel` will show three layers. Layer names will always include the least possible term, so `anomaly` or `anomalies` will work because it's only looking for `anom`. Custom pins layer will always show on load, so that is not included. This command works with _any_ layer name you see appearing in the Layer control, not just the examples shown in the image above
* `&flt` - the name of a flight database to load to display a surface track. Can be chained
* `&map` - all the previous commands will display the surface map upon page load but if you want to show the map without doing anything else to it, use this command without any variables. Example: http://ops.kerbalspace.agency/?body=Kerbin-System&map. Although this command can be used with others, it's not meant to as that would just be repetitive.