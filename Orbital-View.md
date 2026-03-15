When you click on a body (planet or moon) in the [Operations Menu](https://github.com/KSAMissionCtrl/OpsTracker/wiki/Navigation#the-operations-menu) under the Active Vessels section it will load a 3D [Geogebra](https://www.geogebra.org/) figure of the system that body resides in. Only bodies that have active vessels or asteroids in orbit around them will be listed in the menu, but the option to choose the Kerbol System in general is always available from which you can navigate to any body. Any dotted orbital lines represent the trajectory being inside or behind an SOI bubble or atmosphere. It is dependent on your viewpoint and does not always mean the orbit is passing *through* the SOI or atmosphere. Although it may be hard to see at the scales normally depicted, the figure _is_ being updated every second with the motion of all bodies/vessels/asteroids shown.

![](https://i.imgur.com/Sbi6tVs.png)

# Manipulating the 3D Figure

First, in order to affect the 3D figure it must be the active control, which means in some cases (like after changing a check box selection) you will have to click anywhere on it to give it focus. After that, you can do any of the following actions:

* **Zoom** - using the mouse wheel, the figure can be zoomed in and out
* **Pan** - holding Shift while pressing a mouse button and dragging will move the camera around the 3D space
* **Rotate** - clicking and holding a mouse button will allow you to rotate the view about the current center of focus. The rotation will continue if the mouse button is released while the mouse it still in motion. A single click will stop the spin

The figure is enclosed within a draw rectangle, which can be broken out of, with orbits and bodies being clipped from sight due to panning and zooming. If you can't bring them back into view, clicking the icon in the upper-right corner of the figure will reset it back to its initial load state.

# Selecting Objects

Only left-clicking will select objects. Not all objects in the figure can be selected but the following can:

* **Bodies** - any planet or moon can be selected to open the information dialog by clicking on the position sphere that represents the body (_not_ the SOI). This only happens as long as its orbit is shown, which means if orbits are hidden it needs to be clicked twice
* **Vessels/Asteroids** - in the case of vessels/asteroids, clicking on its position sphere will bring you to its Vessel page as long as its orbit is shown, which means if orbits are hidden it needs to be clicked twice
* **Orbits** - selecting an orbit is only possible when visible, and will have a varied interaction depending on the state of the display options and whether the object is currently selected or not. If it is not, clicking on the orbit will select it

Clicking on an empty area of the figure will unselect any object

# Display Options

You can control the information that is shown on the figure using the check boxes at the bottom, which have the following behaviors:

* **Show Names** - When selected, this option will display the name of every body, vessel and asteroid in the figure. When unselected, all names will be hidden except for any currently-selected object.
* **Show Nodes** - When selected, this option will display every Apoapse/Periapse (blue) and Ascending/Descending Node (green) node in the entire figure. When unselected, any visible orbit will have its nodes hidden, and clicking on a visible orbit of a selected object will toggle them on and off. Nodes will never be displayed for any orbits that are hidden, so if Show Orbits is unchecked and and object is not selected its orbit will be hidden
* **Show Orbits** - When selected, this option will display the trajectories of all bodies, vessels and asteroids in the figure. When unselected, trajectories will be hidden, including any that are currently selected. When orbits are hidden, selecting a position sphere will make them visible again. Clicking on the orbit will hide it unless Show Nodes is also unchecked, in which case it will show the nodes. Clicking again will hide the nodes and the orbit.

These options give you the ability to selectively display as many orbits and as much information as you want.
* **Show Reference Line** - This line points along the plane of the system and you can click on it to re-orient your view to a top-down perspective

# Vessel/Asteroid Filters

If there are any vessels or asteroids currently in orbit around bodies in the system they will be loaded after the figure has initialized and in the lower-right corner will appear check boxes to let you declutter the view by showing/hiding only certain types of trajectories. Any types not loaded will be disabled.

# Body Information Dialog

![](https://i.imgur.com/tUhux8E.png)

Unlike vessels and asteroids, planets and moons do not have pages with additional details but instead you can learn more about them through the Body Information Dialog, which will always initially appear in the upper-left corner of the figure but can be moved around after it has been opened. Selecting a new body will update the dialog with new information. If the body has moons, you will be given the option to view its system figure, which gives you access to the system even if no vessels are in orbit there. If the body has Ap/Pe and/or AN/DN nodes you will be given the option to display them or hide them. This display option overrides and is ignored by the global nodes display setting. If the surface of the body has been mapped, you will be given the option to display a [Surface Map](https://github.com/KSAMissionCtrl/OpsTracker/wiki/Surface-Map) view.