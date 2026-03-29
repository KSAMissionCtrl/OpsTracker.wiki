# Realtime Display

In addition to showing the current local time at the Kerbal Space Center, beneath the clock is an event calendar to notify you of the next upcoming launch or maneuver. If any are planned, you will see a link to the vessel as well as the planned date and the time remaining until the event. Hovering over the vessel link will display a tooltip containing information about the event.

![clock and events](https://github.com/user-attachments/assets/6cb0b892-4abd-4f3f-8006-2084bcb10484)

When in realtime, the clock will always sync up to the actual time, regardless of whether the tab was given less time to work in the background. So upon returning the site to focus you may notice that the clock will speed up for a little while to bring events back up to sync with the actual time. If the page sits in the background too long the clock may fall out of sync by more than a few minutes, which would make re-syncing difficult and in this case the page will reload itself even if focus has still not returned to it. This will cause any open dialogs, map markers, activated map layers, etc to reset visibility/selection.

# Past History Display

The Ops Tracker lets you view history of all vessel and crew from the standpoint of the current actual time, but what if you want to go back and actually witness the events unfold as if you were there when they happened? You have the ability to do this for any time in KSA's history using the icon button to the left of the site's footer.

![past history button](https://github.com/user-attachments/assets/fe0cf71f-6d89-41fc-8247-4879f8116bc6)

After clicking this you will end up in one of two situations:

- If you were looking at the historical state of a vessel, the site will set the clock to the time of that vessel's update
- In any other situation the clock will remain the current real time

This only affects when in history you initially jump back. In either case you will see new controls appear around the clock:

![past history clock controls](https://github.com/user-attachments/assets/f6cecffd-1283-48aa-b5a1-61604b7d2d0c)

When looking at past history, the clock has no need to stay in sync with real time so when the page is in the background the clock may not update as fast as normal or at all. This is mitigated by using the time controls, which we will cover from left to right. Each have tooltips to remind you of their functions but there are details worth expanding upon.

## Time Refresh/Reload

The reload icon to the left of the clock is a dual-function button. It reloads the page, it does not dynamically shift time, so all elements will be reset back to their original visibility/selectivity.

- **Left Click:** This will set the time back to what the clock was set to on the last page load, either from setting the time directly or using the right click function
- **Right Click:** This will set the time back to the start of the Last Update for whatever vessel history state you are currently looking at. In any other case it will behave the same as a left click

## Set Custom Date/Time

You can click on the clock text to choose things manually, opening a dialog with options to set both date and time. This will pause any ongoing events. If you set an invalid time, the dialog will warn you of this and ignore the change should you press Apply. Trying to set a date/time prior to the KSA's founding will set the time to the very start of KSA history, while trying to set the date/time past the current real time will set the time to the actual current time. Note that the site will still remain in past history mode and the clock will not attempt to stay in sync with realtime.

When setting the date/time take note of the UT vs Local time display under the selections and be sure to match it to whichever format you are looking to set the time to. All times displayed on the site not specified UTC are local

## 1s/1m Time Advance

To the right of the clock is a single arrow button that can be clicked to advance time one second. Rapid-clicking can progress time faster or you can click and hold to advance time at 8x speed, but still at 1sec intervals so you will see smooth rapid animation of page elements.

Further to the right is a double arrow button that can be clicked to advance time one minute. Rapid-clicking can progress time faster or you can click and hold to advance time at 8x speed, but still at 1min intervals so you will see jumpy rapid animation of page elements.

You cannot advance time past the current real time and the clock will flash red and cancel the action if this is attempted.

Another limitation is during the final two minutes of an upcoming launch or maneuver, where you will not be allowed to use the 1 minute advance to ensure that data is properly loaded for ascent/maneuver display. 1 second time advance will still function through this period.

When viewing a live ascent or maneuver, you will not be able to use the time/event advance buttons. If you wish to be able to pause/scrub time during an ascent, you can do this by loading ascent data in realtime mode.

## Auto Event Advance

At the far right end of the controls is a double arrow ending in a pipe. This is a dual-function button for both the initial click and during the Fast-Forward (FF) period.

- **Initial Left Click:** The clock will auto-advance to the next update event that fires
- **Initial Right Click:** The clock will auto-advance to the next update event for the current vessel you are looking at. Any other events will still trigger, and you will see badges appear in the [Operations Menu](https://github.com/KSAMissionCtrl/OpsTracker/wiki/Navigation#the-operations-menu) to indicate other vessels that have received updates

When the auto-FF is in effect, the icon will pulse and hovering over it will show you how much time remains until the event is triggered.

- **FF Left Click:** Cancels the auto-FF and returns the clock to normal time advancement
- **FF Right Click:** Reloads the site to the time of the event -7s to allow things to load and be ready for when the event triggers

Allowing the site to FF to the event rather than reloading can be a less-jarring user experience and keep the condition of various site elements in the same state during the update, but some updates could be many hours or days inbetween.

## Returning to Realtime

While in past history mode, the same icon that triggers it to the left of the footer can be used to restore the site to realtime function. This will attach a `ut` parameter to the URL with the time you came back from. When this parameter is present it will set the clock to that time when triggering past history mode.