What used to be a twitter-only update feed is now a social-agnostic feed that can update itself locally without having to rely on API calls to any social services. You can choose to follow KSA mission control updates from [X](https://x.com/KSA_MissionCtrl), [Bluesky](https://bsky.app/profile/ksa-missionctrl.bsky.social), [Threads](https://www.threads.com/@ksa_missionctrl) or [Mastodon](https://mastodon.social/@KSA_MissionCtrl) and the same content will be seen in the feed here as well.

![social feed](https://github.com/user-attachments/assets/b831e4eb-99f8-434e-b8f1-2d81745598d7)

The feed will update in realtime, and new updates will be marked with a badge in the upper-right corner that can be cleared by hovering the mouse cursor over it.

The visible demarcation between some updates indicates a change in date.

# Social Platform Preference

Whichever service you prefer most can be selected by right-clicking on the icon. This will be saved between sessions in local storage, otherwise X will always be the default. When you click on the account name for an update, the selected social platform will load in a new tab. You can also load other social profiles by left-clicking on their icons.

The main purpose of choosing a platform preference is so that you can interact with updates on the service you also use. Clicking the timestamp of an update will load that update on the social service you have selected. At least, it will attempt to. Multi-platform updates have only begun with the latest Agency restart and prior to 2022 all updates were made on X, formerly Twitter. So older updates cannot be opened on other platforms and will always open on X regardless of preference.

For this reason as well you may notice updates before 2022 can have likes, retweets and comment indicators. Since the feed no longer polls any API, this data is not available for later updates and it would be too complicated to compile it across platforms anyway.

# Feed Sources

When looking at a [Crew Roster](https://github.com/KSAMissionCtrl/OpsTracker/wiki/Crew-Roster) or [Vessel Details](https://github.com/KSAMissionCtrl/OpsTracker/wiki/Vessel-Details) page you may see two sources for updates. Crew/Mission Feeds display updates solely related to that crew member or mission vehicle. You can swap between the two with the links at the top of the feed.

# Update Interactions

In addition to the account name and timestamp already covered, all links in the update can be clicked to take you to external sites or to the Crew/Vessel pages within the Ops Tracker.

The lower-right corner features an icon that can be clicked to show the update in a larger format via a lightbox, which can be useful for seeing text in images.

The images themselves though can also be opened in a lightbox - a gallery if more than one image is present - and captions can accompany some images as well, which will be displayed.

# View Full Collection

The social feed will only display up to 25 of the most-recent updates to alleviate loading performance. If you'd like to browse through earlier updates you can use the link at the bottom of the feed, which will take you to the KSA website and load the feed to the point at which this one leaves off. Note that some of these collections can be quite large and take several seconds to initially load into the KSA website.