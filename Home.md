**The Operations Tracker is under heavy ongoing development!** Please take a moment to also read the [Known Issues](https://github.com/KSAMissionCtrl/OpsTracker?tab=readme-ov-file#important-known-issues) and [report any bugs](https://github.com/KSAMissionCtrl/OpsTracker/issues) that you come across during your usage. If you want to know of any changes or additions made to the Wiki check the [Change Log](https://github.com/KSAMissionCtrl/OpsTracker?tab=readme-ov-file#change-log) in the ReadMe.

# What is the Operations Tracker?

The Operations Tracker gives you the ability to visualize the planets, moons, asteroids, vessels and crew that exist in the [Kerbal Space Agency](http://www.kerbalspace.agency/) universe. Instead of having to be told constantly what is happening at any given time, you can come here and see for yourself! Think of it as live streaming, but _all the time_.

The real-time views of the Operations Tracker work similar to how Kerbal Space Program works. [Keplerian orbital elements](https://en.wikipedia.org/wiki/Orbital_elements#Classical_Keplerian_elements) are saved for the vessel/body/asteroid/etc at a given state and the position, altitude and velocity are all extrapolated based on the current time since that data was stored. There is no server-side KSP game running all the time, you're simply seeing various states projected out to real time. This image will provide an example of how the Operation Tracker's calculations match up to what is happening at that same point in time during the game:

[![](http://i.imgur.com/fTgODPx.png)](http://i.imgur.com/fTgODPx)

In addition to letting you know where a vessel or body is or what a crew member is currently doing, the Operations Tracker also provides additional information to help keep track of missions and generally help you to stay on top of what's going on in the Kerbol System (and beyond?)

For more on how KSA operations work, see our [About page](http://www.kerbalspace.agency/?page_id=697).

# Reference Tags

For every page in the Ops Tracker you will see a black tag icon to the right of the title. This will let you click to load content with the tags associated with the page in the KSA website (left-click) or images on flickr (right-click). Pressing the middle-mouse button will open both. You can use these references to dig even deeper into associated KSA history.

![Tags](https://github.com/user-attachments/assets/ea9aa234-03d5-4e19-8849-b82414a0f94f)

For system [Orbital Views](https://github.com/KSAMissionCtrl/OpsTracker/wiki/Orbital-View), using the tag icon will also look for references to any moons in orbit around the body. If you only want to see things from the central body, use the [Body Information Dialog](https://github.com/KSAMissionCtrl/OpsTracker/wiki/Orbital-View#body-information-dialog).

# Permalink Use

To the right of the footer is a blue link icon you can click to save a permalink to share with others. It is important to use this when sharing links to the website rather than copying what is in the URL address bar as future updates to the site could break these links. Left-clicking will save the URL as-is while right-clicking will ensure that a `ut` parameter is added to the URL with the current time shown on the [Clock](https://github.com/KSAMissionCtrl/OpsTracker/wiki/Clock-&-Event-Calendar).

![permalink icon](https://github.com/user-attachments/assets/d8f0002f-3463-4734-a342-2350cf157e02)

# Touchscreen Devices

If you are on a mobile touchscreen device the Ops Tracker does its best to accommodate by detecting this and altering inputs accordingly. Most things that require a cursor hover can be interacted with via a tap to display and a tap to hide, while clicking and dragging can be emulated with swipes. Some devices support a two-finger tap for a right click.

# Local Storage & Cache

The Ops Tracker no longer uses cookies and instead saves data to [local storage](https://developer.mozilla.org/en-US/docs/Web/API/Web_Storage_API). This data is used to track when you last visited and recall your social platform preference. It also keeps tabs on what vessels/crew you have visited so it can tell whether there is updated data it should notify you about. There is absolutely no personal or sensitive information used by the Ops Tracker at all let alone kept in local storage.

The Ops Tracker allows your system to cache any of the data that is downloaded to display information on vessels/crew/ATN catalog/etc but it does attach a date to each fetch call so at most you will be re-downloading files from the server once per day. This is to ensure you have the latest data updates.