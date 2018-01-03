When you select an individual vessel or asteroid from the Operations Menu or the Orbital View you will be taken to its details page where you can learn a huge amount of information about the vessel's current state and its history. The details page is broken down into three main sections. The **Info Box** contains a visual look at the vessel (not usually available for asteroids) and detailed information about the background and current state. The **Data Box** contains varying amounts of details about the operational status of the vessel. The **Content Area** can provide additional information depending on the current state of the vessel.

![](https://i.imgur.com/e7ZEOme.png)

Unless otherwise specified, the term "vessel" from hereon out refers both kerbal craft and asteroids.

# Vessel History

It's important to first understand that all vessel data pages comprise of various states they are in throughout the course of their mission, which can be accessed by the dropdown lists at the bottom of the Data Box. The data shown for a vessel when it is first loaded is always the most recent state, unless the URL includes a `&ut` command, which will direct the page to pull data from that time period rather than the present time. Any selections made by the Operations Menu will load to the most recent state.

# The Info Box

![](https://i.imgur.com/CBq1Sp1.png)

The image shown in the Info Box is meant to represent the current state of the vessel, which means it will change to depict changes happening to the vessel, such as staging or damage. Pay attention to the backgrounds of the vessel images as well, as they can not only depict location but time period if bases or buildings are shown in the background.

The state of the vessel is given at the bottom of the Info Box, and clicking for Additional Information will open a dialog box with further details of the vessel, its mission and its current status at the time of this state. The dialog can be moved and will update with any state changes when selecting past or future events. It will always open over the vessel image.

## Parts Display

![](https://i.imgur.com/bRPcbuP.png)

In some states the Info Box will display a series of dots over the vessel when the mouse is on the image. Hovering your cursor over them will bring up detailed information about the part under that dot or pointed to by that dot. The dots will not display when the cursor is off the image, but they should fade out after initial data load to at least let you know they are there.

# The Data Box

There are a total of 16 data fields that can be used to show additional details about the current state of the vessel and not all are currently being used by the Ops Tracker nor will all appear at all times - only if the vessel has that data to display will the field be shown. All image icons that appear in a data field can be hovered over with the mouse cursor for a tooltip with additional information. Text can also contain additional details in tooltips, identified by a dotted underline. The data fields will always appear in the following order:

* **Mission Start Date** - This can refer to various events such as the time a vessel was launched, detached from a carrier, or discovered. The date displayed will contain a tooltip with additional information such as the current Mission Elapsed Time if it is still ongoing, the actual start time if you are viewing the date of a scrubbed launch, or the total elapsed mission time and how it ended if it has been completed or terminated
* **Average Velocity** - For vessels in space this will display the average velocity, in kilometers per second, it travels along its trajectory - which could be an orbit or a hyperbolic escape path. The data field also has a tooltip showing specific speeds at its highest and lowest point along the current trajectory
* **Periapsis** - The lowest point, in kilometers, along its current trajectory. For hyperbolic orbits that could mean simply the altitude at the time of the update if the vessel is already climbing out of the SOI
* **Apoapsis** - The highest point, in kilometers, along its current trajectory. For hyperbolic orbits this does not necessarily mean the point at which it exits an SOI
* **Eccentricity** - A value representing the shape of an orbit, with 0 being perfectly circular and >1 being hyperbolic (although its worth noting values <1 can still exit an SOI that is small enough)
* **Inclination** - The degree to which the vessel's orbit is tilted to the planet's equator
* **Orbital Period** - The amount of time, in seconds, it takes for the vessel to complete one orbit. This value can be unavailable if the orbit is hyperbolic or on an escape trajectory. If it is available, a tooltip will convert the seconds to years, days, hours, minutes and seconds as well as look back through the vessel's orbital history since entering this SOI and calculating how many times it has orbited the body
* **Crew** - An icon will be given for each crew member aboard the vessel with a tooltip that includes their name, the date they boarded and their current elapsed time aboard in years and days. Clicking on the crew icon will take you to their Crew Details page
* **Resources** - All the resources currently aboard the vessel are listed by their icons in this field. Details on the current amount and total capacity for each resource can be found in their tooltips
* **Comms** - Any communications devices are displayed here with either an antenna or dish icon to denote their transmission type. Tooltips are available to give details on signal delay and what Deep Space Network station or other vessel the dishes are currently targeting
* **Last Update** - The time at which this update for the vessel was posted, which means all the data in the Data Box was valid prior to this time (for example new crew members could have come aboard but the orbital information could still be the same as the previous update). Tooltip information will convert this to local time of the user and also include a count of distance traveled in kilometers up to this point

# The Content Box

This area at the bottom of the page can be used differently depending on the current mission state being displayed. All the possibilities are given examples below.

## General Information

![](https://i.imgur.com/mJfowRu.png)

Various images depicting mission states or information such as blueprints can be shown with tooltips on mouse over that will contain more information