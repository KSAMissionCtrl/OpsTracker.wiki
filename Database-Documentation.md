This page holds details on all the fields for all the databases used by the Operations Tracker. All references to UT refer to the time in seconds from 0 epoch (9/13/16)

# dbCatalog

[Crafts recordset](https://github.com/Gaiiden/FlightTracker/wiki/Database-Documentation#crafts-fields) contains data on crafts within certain SOIs.

[Crew recordset](https://github.com/Gaiiden/FlightTracker/wiki/Database-Documentation#crew-fields) contains data on all the kerbals employed by the KSA.

[Distance recordsets](https://github.com/Gaiiden/FlightTracker/wiki/Database-Documentation#distance-fields) contain pre-calculated values that the Flight Tracker uses to calculate solar output and signal delay. These recordsets come in two forms, one for planet-to-planet distances, which never change, and one for craft-to-planet distances, which change with craft orbital changes. A craft-to-planet database is used for when a craft is in orbit around Kerbol and needs to know the distance to Kerbin for signal delay. So it's always called dst[craft id]toKerbin. A craft in orbit around another body will just approximate with that body's distance from Kerbin or Kerbol and use a recordset named dst[body name]toKerbin/Kerbol.

[Moons recordset](https://github.com/Gaiiden/FlightTracker/wiki/Database-Documentation#moons-fields) contains all moons in the Kerbol system, each given a name and assigned a unique ID. Their reference field links them to the planet they orbit. Can include any additional moons, not just stock. This also contains all details needed for calculating orbital plots.

[Parts recordset](https://github.com/Gaiiden/FlightTracker/wiki/Database-Documentation#parts-fields) contains information to be used when displaying part details on craft images.

[Planets recordset](https://github.com/Gaiiden/FlightTracker/wiki/Database-Documentation#planets-fields) contains all planets in the Kerbol system, each given a name and assigned a unique ID. Like moons there can be additional planets besides stock. This also contains all details needed for calculating orbital plots.

## Crafts Fields

`ID` - a unique number, used only for the database record. Can be anything as long as it's unique  
`DB` - the name of the database containing the craft information, minus the "db" prefix  
`Vessel` - the printed name of the vessel to appear in the menu, can contain a single name or multiple names  
`Type` - the name of a vessel description that corresponds to a PNG image file on the server, should match all in-game types (ship, probe, debris, etc)  
`Desc` - a description of the vessel that will appear as pop-up text when the link is hovered over. Text is constrained to within the menu area so description can be verbose, but shorter is better   
`SOI` - a string that tells the Flight Tracker what SOI the craft is in at what time   
`[MissionStartTime]` - the UT when the mission officially began, be that when an object was discovered, released from another vessel, or launched. If left blank the Vessel Details view will will attempt to be derived the launch time from the Launches table while the menu will derive the start time from the last SOI field entry   
`[MissionEnd]` - a string that contains details on the termination of the mission. If it is not included, the menu will sort End mission times by the last SOI field entry   
`[Patches]` - string containing information for 2-3 different patch types that can be displayed to the left of the vessel name in the Vessel Details view
`[Related]` - string containing information for a craft that is related to this vessel, like a rover or lander or delivery vehicle  
`[ImgTags]` - a semicolon delimited list of tag identifiers that would reference this vessel in flickr tag searches  
`[SiteTags]` - a semicolon delimited list of tag identifiers that would reference this vessel in KSA website searches  
`[AddlRes]` - a string containing external link information for the vessel  
`[Timeline]` - a string with information on a twitter timeline that contains tweets specifically for this vessel

**Vessel String:** `UT;Name[|next entry]`

`UT` - the time at which the vessel is to begin being referenced by this name in the menu (name changes for title of page comes from actual vessel DB)   
`Name` - The name of the vessel to show up in the vessel menu  

**SOI String:** `UT;Ref[|next entry]`

`UT` - the time at which the vessel is within this SOI reference   
`Ref` - points to the unique planet or moon ID that identifies the SOI the vessel is within. A value of -1 moves vessel to the Inactive list. A value of -2 removes it from both Active & Inactive listings 

**MissionEnd String:** `UTShow;UTEnd;Text`

`UTShow` - the time at which the end mission details should be made visible to the user
`UTEnd` - the time at which the mission came to an end
`Text` - context for how the mission ended (Mission Terminated, Vessel Destroyed, Mission Successful, etc)

**Patches String:** `ProgramName;PatchURL;PageURL|VesselName;PatchURL;PageURL[|MissionName;PatchURL]`

`ProgramName` - the name of the program. Do not include "Program"  
`PatchURL` - the full link to the patch image  
`PageURL` - the full link to the page holding the program data  
`VesselName` - the name of the vessel
`PatchURL` - the full link to the patch image  
`PageURL` - the full link to the page holding the vessel data  
`[MissionName]` - the name of the mission assigned to this vessel  
`[PatchURL]` - the full link to the patch image

**Related String:** `DB;Name;Desc`

`DB` - the database name of the vessel  
`Name` - the displayed name of the vessel  
`Desc` - the relationship between the two craft

**AddlRes String:** `UT;Desc;Link[|next entry]`

`UT` - the time this resource should be available to the user  
`Desc` - description of the resource that will appear over the icon in a popup  
`Link` - url link to the resource

**Timeline String:** `UT;Link`

`[UT]` - the time at which this timeline is visible to the user. Not including it means it is shown immediately  
`Link` - the url for the twitter collection

## Planets Fields

`ID` - numerical identifier for the body, from 0-49  
`Body` - the name of the body  
`Gm` - the gravitational constant for this body, taken from KSPTOT's bodies.ini file  
`Radius` - the radius of the body, in km, taken from KSPTOT's bodies.ini file  
`SolarDay` - the length daytime for the body, in seconds, taken from the KSP Wiki  
`RotPeriod`- the rotational period of the body, in seconds, taken from KSPTOT's bodies.ini file  
`RotIni` - the amount the body is rotated at epoch 0, in degrees, taken from KSPTOT's bodies.ini file  
`AllowPlot` - checked if this body is supported by KSP.Leaflet (everything except Jool, Kerbol and any custom bodies)  
`SOI` - the radius of the body's Sphere of Influence in meters, taken from KSPTOT's bodies.ini file  
`ObtPeriod` - the orbital period of the body in seconds, taken from KSPTOT's bodies.ini file  
`Desc` - the description of the body, taken from the KSP Wiki  
`Ap` - the apoapsis of the body in meters, taken from the KSP Wiki  
`Pe` - the periapsis of the body in meters, taken from the KSP Wiki  
`Ecc` - the eccentricity of the body, taken from the KSP Wiki  
`Inc` - the inclination of the body in degrees, taken from the KSP Wiki  
`ObtVel` - the range of orbital velocity speed in m/s, taken from the KSP Wiki  
`Mass` - the mass of the body, taken from the KSP Wiki  
`Density` - the density of the body, taken from the KSP Wiki  
`SurfaceG` - the surface gravity of the body, taken from the KSP Wiki  
`EscapeVel` - the speed in m/s needed to escape the body's gravity, taken from the KSP Wiki  
`Image` - the image of the body to show in tooltips  
`Atmo` - whether the body has atmosphere, and if so up to what height, taken from the KSP Wiki  
`AtmoHeight` - the height of the atmosphere in km  
`Moons` - a list of any moons in orbit around the body

## Moons Fields

`ID` - numerical identifier for the body, from 50+  
`Body` - the name of the body  
`Ref` - links them to the planet that they orbit  
`Gm` - the gravitational constant for this body, taken from KSPTOT's bodies.ini file  
`Radius` - the radius of the body, in km, taken from KSPTOT's bodies.ini file  
`SolarDay` - the length daytime for the body, in seconds, taken from the KSP Wiki  
`RotPeriod`- the rotational period of the body, in seconds, taken from KSPTOT's bodies.ini file  
`RotIni` - the amount the body is rotated at epoch 0, in degrees, taken from KSPTOT's bodies.ini file  
`AllowPlot` - checked if this body is supported by KSP.Leaflet (everything except Jool, Kerbol and any custom bodies)  
`SOI` - the radius of the body's Sphere of Influence in meters, taken from KSPTOT's bodies.ini file  
`ObtPeriod` - the orbital period of the body in seconds, taken from KSPTOT's bodies.ini file  
`Desc` - the description of the body, taken from the KSP Wiki  
`Ap` - the apoapsis of the body in meters, taken from the KSP Wiki  
`Pe` - the periapsis of the body in meters, taken from the KSP Wiki  
`Ecc` - the eccentricity of the body, taken from the KSP Wiki  
`Inc` - the inclination of the body in degrees, taken from the KSP Wiki  
`ObtVel` - the range of orbital velocity speed in m/s, taken from the KSP Wiki  
`Mass` - the mass of the body, taken from the KSP Wiki  
`Density` - the density of the body, taken from the KSP Wiki  
`SurfaceG` - the surface gravity of the body, taken from the KSP Wiki  
`EscapeVel` - the speed in m/s needed to escape the body's gravity, taken from the KSP Wiki  
`Image` - the image of the body to show in tooltips  
`Atmo` - whether the body has atmosphere, and if so up to what height, taken from the KSP Wiki  
`AtmoHeight` - the height of the atmosphere in km  
`Moons` - a list of any moons in orbit around the body
`RAAN` - right ascension of the ascending node, taken from KSPTOT's bodies.ini file  
`Arg` - argument of periapsis, taken from KSPTOT's bodies.ini file  
`Mean` - mean anomaly, taken from KSPTOT's bodies.ini file  
`SMA` - semi-major axis, taken from KSPTOT's bodies.ini file  
`Color` - hexadecimal color value (without #) of the orbital plot line to display on the Surface Map

## Crew Fields

`ID` - a unique number, used only for distinguishing records in the database
`Kerbal` - the name of the kerbal's database record (see [db[Kerbal Name]](#dbkerbal-name))

## Distance Fields - dst[craft id]toKerbin

`UT` - the time at which the data in this recordset is valid, in seconds since the start of the game  
`Data` - a string containing the time and distance from the sun in elapsed time from the start of the orbit

**Data String:** `UT;Distance[|next entry]`

`UT` - the time since the beginning of the orbit that this distance is equal to  
`Distance` - the distance in km from the craft to Kerbin at this UT

The `Data` string is exported from KSPTOT graphical analysis tool into a CSV file and can then be converted to the proper string format via [this online CSV converter](http://www.convertcsv.com/csv-to-csv.htm).

## Distance Fields - dst[body name]toKerbin/Kerbol

`UT` - the time since the beginning of the orbit that this distance is equal to  
`Distance` - the distance in km from the craft to Kerbin at this UT

Can be imported straight to Access from a CSV generated by KSPTOT

## Parts Fields

`Part` - a unique identifier for the part
`HTML` - the description and stats for the part that will be inserted into the tooltip

# dbEvents

Launches recordset contains a list of all future launches that will be displayed on the event clock
Maneuvers recordset contains a list of all future maneuvers that will be displayed on the event clock

## Events Fields

`UT` - the time at which the data in this recordset should be displayed, in seconds since the start of the game  
`CraftName` - the name of the craft that will be performing this event  
`CraftLink` - link to the craft page  
`[EventDate]` - date string in VBScript date format (dd-mmm-yyyy hh:mm:ss) for the time of the event (in local time!). If this is omitted the event clock will display a HOLD notification   
`Desc` - text to include in the tooltip that will appear when the craft name is hovered over

# dbMaps

These recordsets contain information that allows for the display of items on a dynamic map of the body being displayed. Recordset names should directly match the name of the planet. Templates are provided to make it easy to remember what fields need to be filled out for each marker type.

## Fields

`UT` - the time at which the data in this recordset should be displayed, in seconds since the start of the game  
`[Flags]` - string of data that contains all flags to be displayed  
`[POI]` - string of data that contains all points of interest to be displayed  
`[Anomalies]` - string of data that contains all anomalies to be displayed  
`[Labels]` - string of data that contains all labels to be displayed  
`[Aerial]` - if checked, the dynamic map will allow the user to see satellite imagery of the body  
`[Satellite]` - if checked, the dynamic map will allow the user to see satellite imagery of the body (this only offers another name for the same type of imagery. If both are checked the map layer will be named Satellite)  
`[Relief]` - if checked, the dynamic map will allow the user to see terrain data of the body, and the elevation data will show in the Info control  
`[Slope]` - if checked, the dynamic map will allow the user to see slope data of the body, and the slope data will show in the Info control  
`[Biome]` - if checked, the dynamic map will allow the user to see biome data of the body, and the current biome will show in the Info control  
`[KSC]`- contains image map data for the KSC flags map, only required for Kerbin's map recordset. ID for the image must be `kscflagsimg` with a style of `z-index: 0; display: none;` and the map name should be `kscmap`

if `Map` is always unchecked in the dbBodies entry, no map layers need to be selected. Otherwise at least one must be.

**Flags String:** `Lat;Lon;Alt;Title;Crew;Plaque;Placed;Link;LinkText[|next item]`

`Lat` - latitude of the flag's position (can be taken from the flag's VESSEL{} in the SFS file)  
`Lng` - longitude (same as above) - if greater than 180 it should be subtracted by 359 before entered into this field  
`Alt` - altitude, in meters (can also be taken from the flag's VESSEL{} in the SFS file)  
`Title` - the name given to the flag (can also be taken from the flag's VESSEL{} in the SFS file)  
`Crew` - who was involved in the mission that planted the flag (or just the kerbal who planted it - can be taken from the flag's VESSEL{} in the SFS file)  
`Plaque` - the inscription on the flag (can also be taken from the flag's VESSEL{} in the SFS file)  
`Placed` - the real world date the flag was placed on  
`Link` - a link to whatever expanded material you have involving the flag's placement (like a mission report)  
`LinkText` - the text that will be hyperlinked  

**POI String:** `Lat;Lon;Alt;Title;Desc[|next item]`

`Lat` - latitude of the POI position  
`Lng` - longitude (same as above) - if greater than 180 it should be subtracted by 359 before entered into this field
Alt - altitude, in meters  
`Title` - the name given to the POI. If a hyperlink is used, be sure to wrap in single quotes  
`[Desc]` - a description of the item being labeled, if left out it should be 'null'  

**Anomalies String:** `Lat;Lon;Alt;Title[|next item]`

`Lat` - latitude of the anomaly position  
`Lng` - longitude (same as above) - if greater than 180 it should be subtracted by 359 before entered into this field
Alt - altitude, in meters  
`[Title]` - the name given to the anomaly, if left out it should be 'null'. If a hyperlink is used, be sure to wrap in single quotes  

**Labels String:** `Lat;Lon;Title[|next item]`

`Lat` - latitude of the label position  
`Lng` - longitude (same as above) - if greater than 180 it should be subtracted by 359 before entered into this field  
`Title` - what is displayed for the label. If a hyperlink is used, be sure to wrap in single quotes  

# db[Craft ID]

[Craft Data recordset](https://github.com/Gaiiden/FlightTracker/wiki/Database-Documentation#craft-data-fields) contains various general information about the vessel that is always displayed with every update.  
[Craft Resources recordset](https://github.com/Gaiiden/FlightTracker/wiki/Database-Documentation#craft-resources-fields) contains information on vessel resources, types and weight.  
[Craft Ports recordset](https://github.com/Gaiiden/FlightTracker/wiki/Database-Documentation#craft-ports-fields) contains information on the status of any docking ports the craft has  
[Flight Data recordset](https://github.com/Gaiiden/FlightTracker/wiki/Database-Documentation#flight-data-fields) contains orbital information for when the craft is in space.  
[Crew Manifest recordset](https://github.com/Gaiiden/FlightTracker/wiki/Database-Documentation#crew-manifest-fields) contains information on any astronauts currently aboard.  
[Craft Comms recordset](https://github.com/Gaiiden/FlightTracker/wiki/Database-Documentation#craft-comms-fields) contains information on any communications equipment aboard.  
[Ascent Data recordset](https://github.com/Gaiiden/FlightTracker/wiki/Database-Documentation#ascent-data-fields) contains telemetry information for vessel ascent to orbit after launch. (usage not required)  
[Flightplan recordset](https://github.com/Gaiiden/FlightTracker/wiki/Database-Documentation#flightplan-fields) contains maneuver node data that can be displayed on the dynamic map if it occurs along the rendered orbit (usage not required)

All recordsets can be updated independently. If you add a record to Craft Data, you do not have to add a corresponding UT record to all the other recordsets

## Craft Data Fields

`ID` - the time in seconds from 0 epoch at which this update occurs (UT)  
`LaunchDateTerm` - The text that will appear before the launch date UTC time (too many characters will cause text wrap)  
`[launchDate]` - the date/time of the launch in VBScript date expression format: dd-mmm-yyyy hh:mm:ss (local time)  
`Scrub` - whether this date will be invalidated by a scrubbed launch (True) or not (False). Consecutive scrubs okay  
`CraftName` - name of the craft to display at the top of the page. Anything placed in () will not be included in the tag name for loading flickr/website content  
`CraftImg` - string of delimited values that points to one or more 525x380 images of the craft showing its current state (configuration, SOI)  
`CraftDescTitle` - a short event description that will appear at the bottom of the craft image, at the top of the rollup text  
`CraftDescContent` - HTML code to fill in the rollup text box that appears when user hovers over the craft image  
`LaunchDateUTC` - the text that will appear for craft launch time, given in UTC with format mm/dd/yy @ hh:mm:ss  
`LastUpdate` - the text that will appear for most recent update, given in UTC with format mm/dd/yy @ hh:mm  
`[MissionReport]` - a string linking to the mission report (will only show if included in record)  
`[NextEventTitle]` - text that appears with the Scheduled Event list option if a future event is scheduled. Only shown if this record is a current event  
`[ImgDataCode]` - either a formatted string that displays a dynamic map or pre-laid out static imagery, or HTML that displays whatever it is programmed to display  
`[DistanceTraveled]` - the total (not change in) distance (in km) the spacecraft has traveled since launch  
`[3DView]` - whether or not this craft at this state has a 3D sketchfab model that can be displayed. Holds the model URL embed reference number  

**CraftImg String:** `ImgNormal~ImgBurn~ImgThrust~ImgMap[|next item]`

`ImgNormal` - the URL of the base image with engine/thrusters off  
`ImgBurn` - the URL of the engine on image overlay or `null`  
`ImgThrust` - the URL of the thrusters on image overlay or `null`  
`ImgMap` - the image map overlay that contains extra information about the craft or `null`

Each image map should have a unique ID like `craftOverlayMap1`, `craftOverlayMap2`, etc. In order to fill in a part from the [Parts recordset](https://github.com/Gaiiden/FlightTracker/wiki/Database-Documentation#parts-fields), the the name of the part in the `title` attribute of the `area` tag must start with a `&`

**MissionReport String:** `Title;URL`

`UT` - the time at which the mission report should be shown  
`Title` - the title of the mission report to display in the link tooltip  
`URL` - the link to the mission report

**ImgDataCode String - Prelaunch/Ascent:** `@Lat|Lng|Text[|Alt]`

`Lat` - the latitude of the launch site  
`Lng` - the longitude of the launch site  
`Text` - the name of the launch site or a position update   
`Alt' - the current altitude of the vessel in km

**ImgDataCode String - Video Ascent:** `~MP4|Webm|Ogg`

`MP4` - the size of the MP4 video, in MB  
`Webm` - the size of the Webm video, in MB  
`Ogg` - the size of the ogg video, in MB

**ImgDataCode String - Orbital, Dynamic Map:** `!Ecliptic|Polar`

`Ecliptic`- URL to the image of the ecliptic (side) view for the orbit  
`Polar` - URL to the image of the polar (top-down) view for the orbit OR caption to use for the first image if only one orbital diagram needed

**ImgDataCode String - Orbital, Static Only:** `!Ecliptic|Polar[Top,Left]`

`Ecliptic`- URL to the image of the ecliptic (side) view for the orbit  
`Polar` - URL to the image of the polar (top-down) view for the orbit  
`Top` - offset in pixels from the top of the content area to show the orbital information box  
`Left` - offset in pixels from the left of the content area to show the orbital information box

## Flight Data Fields

`ID` - the time in seconds from 0 epoch at which this change occurs (UT)  
`[Rendezvous]` - the DB name of the craft that you want to render an orbit for at the same time, will suppress rendering of any `PlannedObt` data in the [Flightplan recordset](https://github.com/Gaiiden/FlightTracker/wiki/Database-Documentation#flightplan-fields) for the same time period   
`Avg Velocity` - the average velocity (calculated from Ap/Pe velocities) of the craft along *current trajectory* (i.e. hyperbolic)  
`VelocityPe` - the speed of the craft at lowest point along current trajectory  
`VelocityAp` - the speed of the craft at highest point along current trajectory  
`Periapsis` - the altitude, in km, of lowest point along current trajectory  
`Apoapsis` - the altitude, in km, of highest point along current trajectory  
`Eccentricity` - eccentricity value of the current trajectory  
`inclination` - inclination value of the current trajectory in degrees  
`Orbital Period` - number of seconds to complete one orbit. If the orbit is hyperbolic, it should contain the UT of when the vessel will exit the current SOI, as a negative value  
`SMA`  - semi-major axis of the current trajectory  
`RAAN` - right ascension of ascending node of the current trajectory  
`Arg` - argument of periapsis of the current trajectory  
`Mean` - mean anomaly of the current trajectory  
`Eph` - UT at which the previous Keplerian properties are valid. Not to be confused with the ID, which is the UT of the update

NOTE: fields can be text, but there should be NO commas included in any of these values. Numbers will be formatted via ASP/JS

## Ascent Data Fields

First record should contain the launch UT and initial values for all fields. DO NOT VARY the interval between logged data records - except when using the CommLost field

`ID` - the time in seconds from 0 epoch at which this change occurs (UT)  
`Heading` - the current heading, in degrees  
`Pitch` - the current pitch, in degrees - also used to calculate TWR  
`Roll` - the current roll, in degrees  
`DstTraveled` - the distance the rocket has traveled along its flight path from the launch point, in m  
`StageFuel` - the amount of fuel remaining in the current stage, in fractional percent  
`TotalFuel` - the amount of fuel remaining in the entire vessel, in fractional percent  
`Q` - the current dynamic pressure of the craft in kilopascals. Used until its value reaches 0  
`Mass` - the mass of the entire vehicle, in tonnes  
`AoA` - the current angle if attack, in degrees  
`Altitude` - the current altitude of the craft above sea level, in m  
`Lat` - current latitude of the vessel, in degrees  
`Lon` - current longitude of the vessel, in degrees  
`Apoapsis` - the current apokee of the craft, in m  
`Periapsis` - current perikee of the craft in m. Not used until the Q value reaches 0  
`Inclination` - the current inclination of the craft, in degrees  
`Velocity` - the current *orbital* velocity of the craft, in m/s  
`Thrust` - the current thrust produced by all engines, in kN  
`Gravity` - the current level of gravity, used to calculate TWR  
`DstDownrange` - the distance the rocket has traveled over land from the launch point, in m  
`Throttle` - the current throttle setting of the craft, in whole percent  
`[AoAWarn]` - text:color combo for stalls, sideslips, etc. If omitted, a default "nominal:green" string is used  
`Video` - True if there is a video feed for this entry, false otherwise  
`[Camera]` - The name of the camera capturing the footage  
`[CommLost]`* - used to show a break in telemetry data  
`Event` - string describing the current status (meco, booster sep, etc). If omitted, no change to text  
`Image` - URL of img to depict current status. If omitted, no change to image  
`[Tweet]` - if present, this text will be tweeted during a *live* launch. Telemetry playbacks will not send tweets  
`[Phase]` - if present, changes the color of the ascent path to represent a new phase of the ascent and labels the line with this text  
`[EventMark]` - if present, drops a marker on the ascent path to signify a notable event happening at that point

*currently not implemented

## Crew Manifest Fields

`ID` - the time in seconds from 0 epoch at which this change occurs (UT)  
`Crew` - string containing information for all crew members aboard at this time

**Crew String:** `Name;Roster;Boarded[|next entry]`

`Name` - the name of the kerbal, like "Jeb" or "Jebediah Kerman" or "Commander Jeb Kerman"  
`Roster` - the database name of the kerbal's Crew Roster  
`Boarded` - the date at which the kerbal boarded the vessel in dd-mmm-yyyy

## Craft Ports Fields

`ID` - the time in seconds from 0 epoch at which this change occurs (UT)  
`Ports` - string containing information on the docking ports for the vessel

**Ports String:** `PortName;DB;CraftName[|next entry]`

`PortName` - the name given to the docking port  
`DB` - the database name of the craft that is docked to it, otherwise 'null'  
`CraftName` - the name of the craft (or other station/base module) that is docked here, otherwise 'null'

## Craft Resources Fields

`ID` - the time in seconds from 0 epoch at which this change occurs (UT)  
`DeltaV` - the total amount of delta-v remaining for the craft, in km/s  
`TotalMass` - the mass of the entire craft, including resources, in tonnes  
`ResourceMass` - the mass of all resources aboard the ship that have it, in tonnes  
`MaxSolarOutput` - allows for dynamic calculation of maximum solar output. Take into consideration fixed panels can't all point towards the sun at the same time  
`Resources` - string containing information of all the resources aboard the craft at this time

**MaxSolarOutput String:** `ECxPanelNum[:next entry]`

`EC` - the max output around kerbin  
`PanelNum` - the number of panels that produce this output

**Resources String:** `Name;Desc[|next entry]`

`Name` - the name of the resource, like "ElectricCharge", which will also correspond to the image file that holds its resource icon  
`Desc` - what will show up in the tooltip for the resource icon image

## Craft Comms Fields

`ID` - the time in seconds from 0 epoch at which this change occurs (UT)  
`Connection` - Whether this craft has a connection to KSC at this time. If so, signal delay will be calculated  
`Comms` - string containing information of all the communications arrays aboard the craft at this time

**Comms String:** `Type;Desc[|next entry]`

`Type` - either "omni" or "dish" to show the appropriate icon  
`Desc` - what will show up in the tooltip for the icon image

## Flightplan Fields

`UT` - the time in seconds from 0 epoch at which this maneuver should be visible on the map  
`ExecuteUT` - the time in seconds from 0 epoch at which this maneuver node occurs  
`EndUT` - the time in seconds from 0 epoch at which this maneuver node ends (actual, not planned)  
`Prograde` - m/s movement along the prograde vector  
`Normal` - m/s movement along the normal vector  
`Radial` - m/s movement along the radial vector  
`Total` - total amount of delta-v required for maneuver  
`Data` - string of delimited data that contains spacecraft telemetry for each second of the maneuver  
`[PlannedObt]` - string of delimited data that contains the planned orbital properties of the completed maneuver. If used, this will not show the orbit when `Rendevous` in the [Flight Data recordset](https://github.com/Gaiiden/FlightTracker/wiki/Database-Documentation#flight-data-fields) has a craft assigned, as that craft's orbital plot will be what the current maneuver is aiming for  
`Thrusters` - whether the thrusters are active for this maneuver  
`Engines` - whether the engines are active for this maneuver

**Data String:** `AvgVel;PeAlt;ApAlt;Ecc;Inc;Period;SMA;RAAN;Arg;Mean;Eph;Lat;Lng;Vel;Alt;Dv;PeSpeed;ApSpeed[|next entry]`

`AvgVel` - average velocity calculated from velocity at Pe and velocity at Ap  
`PeAlt` - altitude, in km, of periapsis  
`ApAlt` - altitude, in km, of apoapsis  
`Ecc` - current eccentricity  
`Inc` - current inclination, in degrees  
`Period` - current orbital period, in seconds  
`SMA` - current semi-major axis, in km  
`RAAN` - current right-angle of the ascending node, in degrees  
`Arg` - current argument of periapsis, in degrees  
`Mean` - current mean anomaly, in degrees  
`Eph` - the epoch this orbital data is valid  
`Lat` - current latitude of the vessel, in degrees  
`Lng` - current longitude of the vessel, in degrees  
`Vel` - current velocity of the vessel, in km/s  
`Alt` - current altitude of the vessel, in km  
`Dv` - amount of Dv remaining in the maneuver, in km/s  
`PeSpeed` - speed of craft at periapsis, in km/s  
`ApSpeed` - speed of craft at apoapsis, in km/s

**PlannedObt String:** `Ecc;Inc;Period;SMA;RAAN;Arg;Mean;Eph`

`Ecc` - current eccentricity  
`Inc` - current inclination, in degrees  
`Period` - current orbital period, in seconds  
`SMA` - current semi-major axis, in km  
`RAAN` - current right-angle of the ascending node, in degrees  
`Arg` - current argument of periapsis, in degrees  
`Mean` - current mean anomaly, in degrees  
`Eph` - the epoch this orbital data is valid

# db[Kerbal Name]

[Background recordset](https://github.com/Gaiiden/FlightTracker/wiki/Database-Documentation#background-fields) contains personal history information for the kerbal  
[Kerbal Stats recordset](https://github.com/Gaiiden/FlightTracker/wiki/Database-Documentation#kerbal-stats-fields) contains information about the kerbal's service history and current assignment  
[Mission recordset](https://github.com/Gaiiden/FlightTracker/wiki/Database-Documentation#missions-fields) contains links to previous missions (that have been written up and posted online)  
[Ribbons recordset](https://github.com/Gaiiden/FlightTracker/wiki/Database-Documentation#ribbons-fields) contains all ribbons awarded via Final Frontier. Ribbons do not have to be awarded upon initial recordset creation

All recordsets can be updated independently.

## Background Fields

`UT` - the time in seconds from 0 epoch at which this change occurs  
`BirthDate` - date on which the kerbal was born, in dd-mmm-yyyy  
`FamName` - the family name of the kerbal (in KSA fiction, all adult kerbals share the same surname as the first global Presider to show unity)  
`Specialty` - a skill that this kerbal is known most for  
`Hobbies` - activities that this kerbal engages in most often  
`Bio` - personal history of the kerbal  
`History` - summary of service record for kerbal

## Kerbal Stats Fields

`UT` - the time in seconds from 0 epoch at which this change occurs  
`Rank` - the rank of the astronaut, which will appear before their name in the Header  
`Name` - the first name of the astronaut, Kerman is automatially appended  
`Image` - the URL to the 360x543 image of the kerbal  
`Activation` - the date at which the kerbal was hired into service, any format acceptable  
`Dockings` - the number of dockings performed by the kerbal as reported by Final Frontier  
`TMD` - Total Mission Days as reported by Final Frontier  
`TMDS` - Total Mission Days in Space, the amount of time spent above Kerbin's atmosphere   
`TEVA` - Total EVA time, as reported by Final Frontier  
`Status` - Plain text label for use in sorting crew in menu  
`Mission` - Plain text label for use in sorting crew in menu  
`[StatusHTML]` - tooltip text that can appear for Status elaboration, can include HTML  
`[MissionHTML]` - tooltip text that can appear for Mission elaboration, can include HTML  
`MissionStart` - the time in dd-mmm-yyyy hh:mm:ss that the mission begins to show a countdown or MET

## Missions Fields

`UT` - the time in seconds from 0 epoch at which this change occurs  
`Link` - URL to the mission report  
`Title` - text to appear in drop-down box  

## Ribbons Fields

`UT` - the time in seconds from 0 epoch at which this change occurs  
`Ribbon` - the name of a ribbon that corresponds to a PNG image file on the server  
`Title` - the text that will appear when the ribbon image is hovered over  
`[Override]` - the UT at which this ribbon is superseded by another, meaning it will no longer be shown after this time