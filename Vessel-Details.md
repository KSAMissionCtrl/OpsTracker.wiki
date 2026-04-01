When you select an individual vessel or asteroid from the [Operations Menu](https://github.com/KSAMissionCtrl/OpsTracker/wiki/Navigation#the-operations-menu) or the [Orbital View](https://github.com/KSAMissionCtrl/OpsTracker/wiki/Orbital-View) you will be taken to its details page where you can learn a huge amount of information about the vessel's current state and history. The details page is broken down into four main sections. The **Header Area** contains patches and title for the vessel. The **Info Box** contains a visual look at the vessel and detailed information about its objective, history and current state. The **Data Box** contains varying amounts of details about the operational status of the vessel. The **Content Area** can provide even more additional information in various formats depending on the current state of the vessel.

![Vessel Details](https://github.com/user-attachments/assets/af8a1d06-1034-4271-8c3d-61a444b35ab7)

Unless otherwise specified, the term "vessel" from hereon out refers both kerbal craft and asteroids that have been assigned names other than their [Asteroid Tracking Network](https://github.com/KSAMissionCtrl/OpsTracker/wiki/Asteroid-Tracking-Network) catalog designation.

# A Note on Vessel Data

It's important to keep in mind that all vessel pages comprise of information taken from various states they are in throughout the course of their mission. The data shown for a vessel when it is first loaded is always the most recent state, unless the URL includes a `ut` command, which will direct the page to pull data from that time period instead. There is no "realtime data stream" populating the page when viewing the most recent state, everything is simply extrapolated forward from the time of that last update to the current time. This means that certain things can sometimes be out of date pending a new status snapshot, like right after entering the atmosphere or completing a maneuver.

# The Vessel Map vs The Surface Map

The surface map shown for vessels is the same exact map shown for bodies, so more information on using the map can be found in the [Surface Map](https://github.com/KSAMissionCtrl/OpsTracker/wiki/Surface-Map) section. However there is one distinct difference in that the map view for vessels is much smaller than that for bodies. This can be changed with a button under the Zoom control that is shown only when viewing vessels. This button with an Up Arrow will increase the size to match that of the map displayed from a body view. The button will switch to a Down Arrow and will allow the map to be downsized again to display the vessel details once more. Additionally switching to the body surface map via the Globe icon will bring into view the vessel and its associated layer.

# Header Area

Here you will see the title of the vessel, which can simply be a name or a lengthy designation to both identify the vehicle (and mission). It will match what is displayed in the Operations Menu.

To the left of the title will be up to three patches you can hover the mouse over to see enlarged in a tooltip. They are (L to R) Program patch, Vessel patch and Mission patch. The patches for Program/Vessel can also link to their associated page/tab on the KSA website for additional information.

# The Info Box

The image shown in the Info Box is meant to represent the current state of the vessel, which means it will depict changes such as staging or damage. Pay attention to the backgrounds of the vessel images as well, as they can not only depict location but time period if bases or buildings are shown in the background.

In states where part information is available there will also be an icon in the upper-left corner that you can click on to see a larger version of the image for greater detail.

## Additional Information

The state of the vessel is given at the bottom of the **Info Box**, and clicking for Additional Information will open a dialog box with further details of the vessel, its mission and its current status at the time of this state. The dialog can be moved and will update with any state changes when selecting past or future events. It will always open over and sized to the vessel image if closed.

## Parts Display

![Parts Display](https://github.com/user-attachments/assets/b4107c52-84d3-4829-8910-dd45edbfe516)

In some states the image will be overlaid with a pattern of dots when the mouse is on the image. Hovering your cursor over them will bring up detailed information about the part under that dot or pointed to by that dot. The dots will not display when the cursor is off the image, but they will appear and fade out after initial page load to at least let you know they are there. If they don't appear and you also don't see an icon in the upper-left corner to enlarge the image, then this state does not have a parts overlay.

# The Data Box

There are a total of 16 available fields in the box that can be used to show additional details about the current state of the vessel and not all are currently being used by the Operations Tracker nor will all appear at all times - only if the vessel has that data to display will the field be shown. All image icons that appear in a data field can be hovered over with the mouse cursor for a tooltip with additional information. Text can also contain additional details in tooltips, identified by a dotted underline. 

## Normal Data Fields

The available data fields for normal vessel display will always appear in the following order:

* **Mission Start Date** - This can refer to various events such as the time a vessel was launched, detached from a carrier, or discovered. The date displayed will contain a tooltip with additional information such as the current Mission Elapsed Time if it is still ongoing, the actual start time if you are viewing the date of a scrubbed launch, or the total elapsed mission time and how it ended if it has been completed or terminated
* **Average Velocity** - For vessels in space this will display the average velocity, in kilometers per second, it travels along its trajectory - which could be an orbit or a hyperbolic escape path. The data field title also has a tooltip showing specific speeds at its highest and lowest point along the current trajectory
* **Periapsis** - The lowest point, in kilometers, along its current trajectory. For hyperbolic orbits that could mean simply the altitude at the time of the update if the vessel is already climbing out of the SOI
* **Apoapsis** - The highest point, in kilometers, along its current trajectory. For hyperbolic orbits this does not necessarily mean the point at which it exits an SOI
* **Eccentricity** - A value representing the shape of an orbit, with 0 being perfectly circular and >1 being hyperbolic (although its worth noting values <1 can still exit an SOI that is small enough)
* **Inclination** - The degree to which the vessel's orbit is tilted to the planet's equator
* **Orbital Period** - The amount of time, in seconds, it takes for the vessel to complete one orbit. This value can be unavailable if the orbit is hyperbolic. If it is available, a tooltip will convert the seconds to years, days, hours, minutes and seconds as well as look back through the vessel's orbital history since entering this SOI and calculating how many times it has orbited the body
* **Crew** - An icon will be given for each crew member aboard the vessel with a tooltip that includes their name, the date they boarded and their current elapsed time aboard in years and days. Clicking on the crew icon will take you to their [Crew Roster](https://github.com/KSAMissionCtrl/OpsTracker/wiki/Crew-Roster) page
* **Ports** - An icon will be given for each docking port on the vessel with a tooltip that will detail the port name and what vessel, if any, is currently attached to that port
* **Resources** - All the resources currently aboard the vessel are listed by their icons in this field. Details on the current amount and total capacity for each resource can be found in their tooltips. Vessels carrying more than 5 resources will have scroll arrows to view them all. The data field title also has a tooltip to see the vessel's available delta-v, total mass and resource mass
* **Comms** - Any communications devices are displayed here with either an antenna or dish icon to denote their transmission type. Tooltips are available to give details on the device and what [Deep Space Network](https://github.com/KSAMissionCtrl/OpsTracker/wiki/Deep-Space-Network) station or other vessel the dishes are currently targeting. If a communications device is switched off it will appear greyed out. If it is on but unable to connect to a ground station due to range or occlusion, it will be crossed out to indicate no signal. The data field title also has a tooltip to see the current communications delay
* **Related Vessel** - Points to another vessel details page with the name displayed and the association detailed in a tooltip. Can be a payload, lifter, etc.
* **Additional Information** - Other data pertaining to the vessel and its mission not available via the Operations Tracker will show up here as icons you can click on to jump to the resource location. These can include videos, flight analysis writeups and detailed telemetry data, among other things
* **Last Update** - The time at which this update for the vessel was posted, which means all the data in the Data Box was valid prior to this time. Tooltip information will convert this to local time of the user and also include a count of distance traveled in kilometers up to this point, if available

## Mission History

At the bottom of the **Data Box** you will find two drop-down lists containing events from before and after the current state, if any exist. Selecting one will take you straight to that event while < and > buttons can also be used to page through events one at a time.

Missions still in progress can have a Scheduled Event in the Next drop-down list which will bring up a dialog with more information on what is planned for the future.

# The Content Box

This area at the bottom of the page can be used differently depending on the current mission state.

## General Information

![General Information](https://github.com/user-attachments/assets/22c27da4-b81d-4c73-b437-cec46e0e1a57)

Various images like those above depicting mission states or information such as blueprints can be shown with tooltips on mouse over that will contain more information. These images are completely freeform and stick to no structure or format and simply apply to the current state of the current mission.

## Launch Location

![Launch Location](https://github.com/user-attachments/assets/991819f1-434d-43bd-a2b4-cbe0c11ce8c8)

Some states early on in the mission can use the dynamic map to show the location from where the vessel is being launched on the surface of Kerbin

## Static Trajectory Tracking

![Static Trajectory Tracking](https://github.com/user-attachments/assets/b806acc8-2931-41cc-a234-b83d3b368892)

A basic extension of the launch location feature has the icon move with each vessel state during a launch ascent to show the progress of the vessel as it travels downrange, up into the air and back down during its sub-orbital flight. This can also be used later in longer orbital missions to show return trajectory updates after entering the atmosphere.

This map is also compatible with the [Ground Stations](https://github.com/KSAMissionCtrl/OpsTracker/wiki/Surface-Map#ground-stations) layer display.

## Dynamic Trajectory Tracking

![Dynamic Trajectory Tracking](https://github.com/user-attachments/assets/fdbcc964-dd72-4935-8237-c97ab20b30b6)

A more complex use of the dynamic map is plotting the path of a vessel on orbit across the surface of the body, which can at times be a lengthy computation. The Operations Tracker will always try to render 3 complete orbits of a vessel, successively colored green, yellow and red. The calculations can be stopped at any time and the results will still be plotted. Once a plot is displayed, a button will appear on the map allowing you to re-run the calculations from the current time to refresh the data. The data will also refresh itself if the vessel marker runs out of path.

If you leave the vessel page while a calculation is running, it will be paused. Returning to the same vessel page will cause the calculations to continue from where they left off. If you switch to viewing another vessel on orbit that can be plotted you will be prompted to toss or continue the paused calculations for the other vessel. Once the calculations are complete, they do not have to be run again when you come back to that vessel page as long as you haven't calculated a plot for another vessel, changed mission state, begun a new session by closing and re-opening the tab or reloading the page in the browser.

Individual orbits can have their visibility toggled via the [Layers Control](https://github.com/KSAMissionCtrl/OpsTracker/wiki/Surface-Map#layers-control), and any markers associated with that orbit will also be shown/hidden. The vessel marker will always remain visible.

### Marker Selection

Clicking on the representative marker for the vessel, which will depend on the vessel type, will open a popup with information on its current position, velocity and altitude above sea level. The marker has the option to Lock On/Off, which tells the map to keep it centered as it moves or not. This will only go into effect while the popup is displayed. The text is the command, not the status of the lock - so "Lock Off" means it is currently locked on and clicking the option will disable the lock.

Ap/Pe markers may appear along the current orbit path to denote when the vessel reaches its furthest and nearest point to the body. You can click on these markers to display more information. Lack of one or both of these markers could be because the vessel is in a perfect circular orbit or the plot calculation was cancelled before it could reach any or both apses. They also are removed when the position marker passes them and placed on the following orbit if there is one.

If the vessel is entering the atmosphere or leaving an SOI, the surface path will terminate in a marker at that time. This marker will contain similar information to Ap/Pe markers to let you know when the event will happen and what type of event it will be. After the event occurs, the popup will update with a generic message to remind you to standby for a data update.

### Path Selection

When hovering your cursor over a surface path, a popup will travel along with it denoting the orbit number, date and time the vessel will reach that position. Clicking on the path will open a popup with additional details about its position at that time. You then have the option to open the position marker popup, which will automatically enable the lock to center it in the view.

## Static Orbit Display

![Static Orbit Display](https://github.com/user-attachments/assets/f65c0180-85c3-4676-8459-e6b170096445)

Surface plotting of vessels on orbit will only be done if the orbital data loaded for that state matches the orbital data loaded for the [Orbital View](https://github.com/KSAMissionCtrl/OpsTracker/wiki/Orbital-View), which is always _current_ orbital data. If you peruse back in the mission history and reach a state where the orbit was different than it is for the current time then you will see a static representation of the orbit from the ecliptic and polar viewpoints to get an idea of its previous shape.

These initial viewpoints of the orbits can be changed because both are independent Orbital View figures and can be manipulated as such. They are labeled in the bottom-left corner to remind you what state they will reset to if you click the refresh icon in the lower-right. Button controls let you spin/tilt the views consistently if you want to keep the two aligned.

### Orbit Stacking

![Orbit Stacking](https://github.com/user-attachments/assets/a939cacf-8cee-473d-9915-1ff6610dd8c6)

Although by default the Orbital Views load the trajectories from the same perspective so you can see changes to the orbit over time as you work through the mission history, some changes can be harder to see if they are not large and after a lot of state changes you may lose track of which direction the orbit changed. Clicking the + in the upper-left corner of the left figure will keep the current orbit (colored white amongst any others) visible through state changes. You can also hide all other stacked orbits by using the eye icon. The trash can will remove all stacked orbits or you can unstack them individually by again clicking the + button.

Stacks will remain for a single central body until they are overwritten by stacking an orbit around a new body. So if you have several stacked trajectories for when the vessel is orbiting Kerbin and it transitions to Mun orbit, the stack will not affect the single orbits rendered for this body and will return once you get back to a Kerbin orbit. But if you stack any orbits around Mun, the Kerbin ones will be tossed. Changing vessels will also dump stacks.

### Dynamic Trajectory Info

This orbital view can also be used for showing current orbital data if the body being orbited has no surface map available. In this instance an information box will appear to the upper-right of the right figure to give current position, velocity and altitude data for the vessel over the surface, along with any next upcoming maneuver/apsis/atmo/SOI.

# Live Launch Ascent

You can see via the [Clock & Event Calendar](https://github.com/KSAMissionCtrl/OpsTracker/wiki/Clock-&-Event-Calendar) when a vessel is nearing launch and use the link to visit the page at anytime during the ascent to see realtime data from the vessel. This is indeed actual data that is not extrapolated, so there are some launches that may experience data gaps during the ascent if any issues arise. If you load the page prior to lift off you will still see a static display until ~20-30s prior to launch after final polling has completed and the GO has been given by the Launch Director to proceed into final count.

![Live Launch Ascent](https://github.com/user-attachments/assets/7e0e0d52-50ae-44b2-ba10-f65c270c4b6c)

While watching a live ascent you will not be able to size the map upwards, and if you are in [Past History Display](https://github.com/KSAMissionCtrl/OpsTracker/wiki/Clock-&-Event-Calendar#past-history-display) mode the time controls will be hidden until the ascent has completed. If you want to able to pause and scrub through a past ascent, see the section below, which also includes the details on what information is presented during ascents.

# Launch Ascent Playback

If the vessel contains a past **Mission History** event that includes "+0:00" this is the one you want to select in order to see the vessel in a state right at launch. Here you will see a field at the bottom of the **Data Box** with a link to load ascent data - if it is available. Due to technical or ascent issues the vessel may not have any launch data to stream and only static ascent updates. The majority of vessels do have launch data however. Clicking the link will load you into playback mode.

![Launch Ascent Playback](https://github.com/user-attachments/assets/9c64282b-8f3f-4703-ab58-b263f5e8946c)

In addition to the normal launch data covered below, an additional data field will be filled with playback controls. While the ascent is paused you can scrub back and forth by 10 or 30 second intervals. "Begin Playback" will become "Pause Playback" while the ascent is running and the timeline status shows how far into the total ascent time you have progressed.

## Ascent Data Info

The info image will update regularly during the ascent to display staging and throttle changes to the vessel and engine(s). None of these images can be enlarged and the Additional Details dialog will not be available. However you can use the **Mission History** to view static ascent updates where the dialog can be shown for extra details on that portion of the ascent.

## Ascent Data Fields

The available data fields for ascent vessel display will always appear in the following order:

* **Mission Elapsed Time** - Will still show Time to Launch prior to L-0. Tracks the overall mission time in minutes and seconds during the ascent
* **Velocity** - The current speed of the vessel measured first in meters per-second (m/s) then kilometers (km/s) as the speed increases. Next to it will be a throttle indicator to show the power setting of the engine(s) currently ignited. A value of 100% will always be shown for solid rocket motors if that is all that is powering the current stage
* **Total Thrust** - The combined thrust of all the engines running on the current stage, measured in kilonewtons (kN). Next to it will be the current Thrust-to-Weight (TWR) ratio of the vessel. Any value less than 1 means the power output is not enough to accelerate the vessel
* **Altitude** - The current height of the vessel above sea level, first in meters (m) and then kilometers (km)
* **Apoapsis** - The highest point of the vessel's trajectory above sea level, first in meters (m) and then kilometers (km). This is the projected height as long as the engines are running and the vessel is still in the atmosphere. It will not equal the Altitude until after engine cutoff, if the vessel is on a sub-orbital path
* **Dynamic Pressure/Periapsis** - This field starts out as Dynamic Pressure, measured first in pascals (Pa) and then kilopascals (kPa). After the vessel exceeds maximum pressure during ascent (Max Q) and the pressure falls all the way to 0 the field changes to Periapsis, measured in km. This will start negative and climb towards positive as the vessel continues to thrust. If it makes it past 70km the vessel will be in a stable orbit
* **Inclination** - The degree to which the vessel's trajectory is angled against the body's equator. This does not always equate to the vessel's heading, as the inclination will be greatly affected by where on the surface the vessel launches from
* **Total Mass** - Measured first in megatons (mt), reducing as needed to kilotons (kt), tonnes (t) and finally kilograms (kg)
* **Stage Fuel** - Indicates and displays the percent of fuel remaining in all tanks being used for the current stage
* **Total Fuel** - Indicates and displays the percent of fuel remaining in all tanks aboard the vessel being used for ascent (so it does not include payload tanks, for example)
* **Distance Downrange** - Shows how far the vessel has traveled, measured along the ground, from the launch site. First displayed in meters, then kilometers
* **Distance Traveled** - Shows how far the vessel has traveled, measured along its flight path, from the launch site. First displayed in meters, then kilometers
* **Angle of Attack** - The angle of the vessel measured against its orientation to the air stream. Larger AoA will increase drag and potentially lead to unstable flight conditions. If the vessel is outside its calculated stability, the text will turn orange to indicate the vessel is not performing as expected, and the message will change as well to indicate this
* **Pitch/Roll/Hdg** - These values are all measured in degrees and give you an idea of the vessel's current orientation while in flight. Most will have expected values calculated during ascent planning and if [these values](https://x.com/ksa_missionctrl/status/1360663530429702154) are exceeded in a +/- way then the numbers will flash the appropriate color

Color flashing can be applied to any data field to indicate an anomalous or hazardous condition for the vessel.

## Ascent Data Content

The map will update the vessel's position during the ascent and automatically track to keep both it and the launch site in view, so you do not need to move the view around yourself. You still have the ability to zoom and pan it around as you wish, but it will not allow you to move the vessel and launch site out of view. You can also still use the [Layers Control](https://github.com/KSAMissionCtrl/OpsTracker/wiki/Surface-Map#layers-control) and make the map fullscreen.

As the ascent continues the color of the surface path will change as the vessel enters new phases of flight, which are dependent on the design and mission of the vessel. Major events during the ascent are also marked along the path as yellow circles. Both the paths and these circles can be hovered over with the mouse for a popup explaining what they are.