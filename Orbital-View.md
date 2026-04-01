When you click on a body (planet or moon) in the [Operations Menu](https://github.com/KSAMissionCtrl/OpsTracker/wiki/Operations-Menu) under the Active Vessels section, or use a link in the **Body Information Dialog** to View System/Body Orbits it will load a 3D figure of the body and anything that orbits it. Although not all bodies are always shown in the menu, the option to choose the Kerbol System in general is always available from which you can navigate to any body by selecting them. Although it may be hard to see at the scales normally depicted, the figure _is_ being updated every second with the motion of all bodies/vessels/asteroids shown (with exception to viewing the [Asteroid Tracking Network](https://github.com/KSAMissionCtrl/OpsTracker/wiki/Asteroid-Tracking-Network) catalog for performance reasons).

![3JS figure](https://github.com/user-attachments/assets/099db52d-c2ed-4bd9-b8ef-f8c4e00742d8)

An important thing to understand about the figure is that while vessel/asteroid position markers remain a fixed size no matter how close/far away they are to the camera, bodies will scale up from their actual sizes the further you zoom out and maintain their relative sizes to one another. Zooming in close enough will reduce their sizes to real scale and allow you to see their atmospheres if they have any. All orbits continue to render at real scales, so some may appear to clip into the central body at larger zoom distances.

The figure will remain locked from interaction for the first few seconds of loading to show off all **Display Options** before de-cluttering and becoming interactive.

# Manipulating the 3D Figure

Keyboard and mouse controls are available to manipulate the view:

* **Zoom** - using the mouse wheel or Ctrl+Up/Down Arrows, the figure can be zoomed in and out
* **Pan** - holding the right mouse button and dragging will move the camera around the 3D space. Using Ctrl+Left/Right Arrows will slide the camera side to side
* **Rotate** - holding the left mouse button and dragging or using the Left/Right Arrow keys will allow you to rotate the view about the current center of focus. The movement will continue and drag to a halt if the mouse button is released while the mouse it still in motion. An exception to this is in the ATN view, which can have poor performance so the view stops moving as soon as the button is released
* **Tilt** - holding the left mouse button and dragging or using the Up/Down Arrow keys will allow you to tilt the view about the current center of focus. Camera movement will behave the same as rotation

If you end up with the camera in a situation that affects your ability to see anything, clicking the icon in the upper-right corner of the figure will reset it back to its initial load state. This will also reset all **Display Options**.

# Selecting Objects

Only left-clicking will select objects. When selected, its label will show if hidden and a green border will appear around it. Not all objects in the figure can be selected but the following can:

* **Bodies** - any planet or moon can be selected to open the **Body Information Dialog** by clicking on the position sphere that represents the body (_not_ the SOI). This only happens as long as its orbit is shown, which means if orbits are hidden it needs to be clicked twice
* **Vessels/Asteroids** - in the case of vessels/asteroids, clicking on its position sphere will bring you to its [Vessel Details](https://github.com/KSAMissionCtrl/OpsTracker/wiki/Vessel-Details) page as long as its orbit is shown, which means if orbits are hidden it needs to be clicked twice. If the asteroid is a transient or unnamed ATN object it will open the information dialog with details unless a [Surface Map](https://github.com/KSAMissionCtrl/OpsTracker/wiki/Surface-Map) is available for the body, in which case the map will show with details in its marker popup
* **Orbits** - selecting an orbit is only possible when visible, and will have a varied interaction depending on the state of the **Display Options** and whether the object is currently selected or not. If it is not, clicking on the orbit will select it

Right-clicking an object will center the view on its position while left-clicking on an empty area of the figure will un-select any object.

# Display Options

You can control the information that is shown on the figure using the check boxes at the bottom, which have the following behaviors:

* **Show Names** - When selected, this option will display the name of every body, vessel and asteroid in the figure. When unselected, all names will be hidden except for any currently-selected object.
* **Show Nodes** - When selected, this option will display every Apoapse/Periapse (blue) and Ascending/Descending (green) node in the entire figure (with the exception of the ATN view, which will only ever show nodes on selected objects for performance reasons). When unselected, any visible orbit will have its nodes hidden, and clicking on a visible orbit of a selected object will toggle them on and off. Nodes will never be displayed for any orbits that are hidden, so if Show Orbits is unchecked and and object is not selected its nodes will be hidden
* **Show Orbits** - When selected, this option will display the trajectories of all bodies, vessels and asteroids in the figure. When unselected, trajectories will be hidden, including any that are currently selected. When orbits are hidden, selecting a position sphere will make them visible again. Clicking on the orbit will hide it unless Show Nodes is also unchecked, in which case it will show the nodes. Clicking again will hide the nodes and the following click will hide the orbit. If the orbit is not purposefully hidden again this way it will remain visible even when the object is unselected
* **Show Reference Line** - This line points along the plane of the system at RAAN 0°/180° and you can click on it to re-orient your view to a top-down perspective without affecting other options or the zoom level
* **Show Spheres of Influence** - Allows you to see the extent of gravitational influence for all the bodies in the system. While checked, this also reduces their position markers to fixed actual scales to better represent the SOI in relation to them and the surrounding space. Asteroids in the ATN view will also reduce to 1px in size to better see the distribution across the system

These options used together give you the ability to selectively display as many orbits and as much information as you want.

# Vessel/Asteroid Filters

If there are any vessels or asteroids currently in orbit around the central body in the system they will be loaded after the figure has initialized and in the lower-right corner will appear check boxes to let you de-clutter the view by showing/hiding only certain types of trajectories. Any types not loaded will have their check boxes disabled. Each type will have its own color matching what is used on the Surface Map.

# Body Information Dialog

![Body Information Dialog](https://github.com/user-attachments/assets/c3f36a4d-09cc-4b9f-8c05-f65fdcb09e03)

Unlike vessels and named asteroids, planets and moons do not have pages with additional details but instead you can learn more about them through the Body Information Dialog, which will always initially appear in the upper-left corner of the figure but can be moved around after it has been opened. Selecting a new body will update the dialog with new information. If the body has moons, you will be given the option to view its system figure, which gives you access to the system even if no vessels are in orbit there. If the body has no moons, you can still view the body alone and anything that is currently orbiting it will be displayed as well. If the surface of the body has been mapped, you will also be given the option to show the Surface Map.

The body image, whether it actually has one or not, can also be used to open additional resources for the body just like [Reference Tags](https://github.com/KSAMissionCtrl/OpsTracker/wiki#reference-tags). This is best used as an easier way to access such data for moons and individual data for central system bodies, which load all moons when using the tag icon next to the title.

This dialog box can also be used to display information on any transient or orbiting non-named ATN asteroids in situations where viewing the surface is not an option

# Lighting Accuracy

The Kerbol System view does not use a central light source and all bodies are flat-shaded for better visibility at the large scales the system requires.

When viewing individual systems or bodies however the light source is calculated to shine on the body according to its position around Kerbol at the current time stated by the [Clock](https://github.com/KSAMissionCtrl/OpsTracker/wiki/Clock-&-Event-Calendar).

# URL Commands

You can attach commands to the end of the URL to perform actions to the figure upon page load. Elements in [] are optional.

* `&obt=Bodyname,VessName,Eph,SMA,Ecc,Inc,RAAN,Arg,TrueAnom[,Type]` - Loads the `Bodyname`, creates the orbit defined by the various parameters, labels it with `VessName` and colors it by `Type` (asteroid, probe, debris, ship, station). Omitting `Type` will just use a default grey color