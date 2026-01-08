Features and functionality index.

* [Card Layout](#card-layout)
* [Section Content](#section-content)
  * [Player](#player-section)
  * [Pandora Stations](#pandora-stations-section)
  * [Device Presets](#device-presets-section)
  * [Recently Played](#recently-played-section)
  * [User Presets](#user-presets-section)


## Card Layout

Card layout is comprised of a header, content, and footer areas.  

### Header Area

This area is used to display a title that represents the card as a whole (e.g. "SoundTouchPlus Card UI").  When displayed in the player section, the background color is a gradient that will match the cover art displayed; otherwise, it's just the card background color.

The header will not be shown if the [title option](./Configuration-Options#title) is empty or not configured.

#### How It Looks
<img src="images/ui/card_header.png?v01_20240919">   

### Content Area

This area is used to display selected section content.  Please refer to the [Section Content](#section-content) topic below for more details about the different sections.

### Footer Area

This area is used to display section selection icons if multiple sections of the card are enabled.  The footer will not be shown if only one section is selected.  When displayed in the player section, the background color is a gradient that will match the cover art displayed; otherwise, it's just the card background color.

#### How It Looks
<img src="images/ui/card_footer.png?v01_20240919">   


## Section Content

Sections are enabled / disabled via [Card Configuration](./Configuration-Options#sections).  

Multiple sections can be enabled in the card, but only one section is displayed at a time in the content area.  A section is selected for display by clicking on its icon located in the footer area.  In most cases, the section content is not refreshed automatically when you switch to the section; use the section refresh button to refresh the content.

A single section can be enabled in the card, which will only show content for that section.  This configuration allows you to show the different sections next to each other (in a horizontal stack lets say) by adding multiple instances of the card with different sections enabled.

The Player, Device Presets, Recently Played, Sources, and UserPresets sections of the card are enabled by default.

The following are detailed explanations of the individual sections.

  * [Player](#player-section)
  * [Sources](#sources-section)
  * [Device Presets](#device-presets-section)
  * [User Presets](#user-presets-section)
  * [Recently Played](#recently-played-section)
  * [Pandora Stations](#pandora-stations-section)


## Player Section
This section will display information about the media content that is currently playing, as well as the ability to control playback, adjust volume, mute, and more.

[Configuration options](./Configuration-Options#player-section-options) can be changed to hide / display individual controls, as well as set title and sub-title text with nowPlaying information.

#### How It Looks (Masonry Format)
<img src="images/ui/masonry/player_track.png?v01_20250211">   

The Player section is divided into 4 separate parts:  

  - A header area, used to display nowPlaying media information.  

    <img src="images/ui/player_header.png?v01_20250211">  

  - A body area, used to display action / information details.  

    <img src="images/ui/player_body.png?v01_20250211">  

  - A media controls area, used to display transport control buttons.  

    <img src="images/ui/player_controls.png?v01_20250211">  

  - A volume controls area, used to display volume and power control buttons.  

    <img src="images/ui/player_volume.png?v01_20250211">  

#### How It Works
The following controls are available for controlling playback: play / pause, next track, previous track, shuffle, and repeat.  Seek is also available via the progress bar.  The player controls area can be completely hidden, or hide / show individual control buttons as desired.

The following volume related controls are available: mute, and a slider control to adjust volume to any amount between 0 - 100 percent.  The volume controls area can be completely hidden, or hide / show individual control buttons as desired.

A power on / off button is also available to turn the media player on / off as desired.

You can also control the background opacity of the header status area and the controls area.

This section also supports actions / information details for devices that support various configuration options.

#### Actions / Information Details - Tone Controls, ST-300 (Masonry Format)  
<img src="images/ui/masonry/player_tone_controls_st300.png?v01_20250307">   

Note that these options are only available for the ST-300 model.

The SoundTouch ST-300 model supports both audio product tone controls, as well as audio dsp controls.  These allow you to adjust various tone settings for the device.  

#### Actions / Information Details - Tone Controls, ST-10 (Masonry Format)  
<img src="images/ui/masonry/player_tone_controls_st10.png?v01_20250307">   

Note that these options are only available for the ST-10 model.

The SoundTouch ST-10 model supports bass reduction settings.


## Sources Section
This section will display the list of available sources on the SoundTouch device.

#### How It Looks (Masonry Format)
<img src="images/ui/masonry/sources.png?v01_20250211">   

Use the [Sources Card Configuration Editor](./Configuration-Options#sources-section-options) to change the look and feel of the section.

Results are presented to the user in a media browser list format.  You can filter the list (by name) if necessary, as well as refresh the list content.  An animated graph icon is displayed next to the source that is currently selected.

The media browser list supports both icon and list formats based on card configuration settings.  The size of the icons is also responsive, in that they will expand / shrink in size to fill the available space.  The list of results also supports [custom image url's](./Configuration-Options#customimageurls) based on the item title, so that you can manually override the image that is displayed for a list item if you like.

#### How It Works
The source list is retrieved from the SpotifyPlus integration `source_list` attribute.  This contains a list of sources defined to the device, though some may be hidden depending upon SpotifyPlus integration configuration options.

You can activate a desired source by clicking a media list tile image.


## Device Presets Section
This section will display Presets that are stored on the SoundTouch device, as well as store the currently playing source as a preset.

#### How It Looks (Panel Format)
<img src="images/ui/masonry/device_presets.png?v01_20250211">   

Use the [Device Presets Card Configuration Editor](./Configuration-Options#device-preset-section-options) to change the look and feel of the section.

Results are presented to the user in a media browser list format.  You can filter the list (by name) if necessary, as well as refresh the list content.

The media browser list supports both icon and list formats based on card configuration settings.  The size of the icons is also responsive, in that they will expand / shrink in size to fill the available space.  The list of results also supports [custom image url's](./Configuration-Options#customimageurls) based on the item title, so that you can manually override the image that is displayed for a list item if you like.

#### How It Works
Device Presets can be set via the SoundTouch App, or by pressing a physical button on the device (if the model supports it).

Device Presets are retrieved from the SoundTouch device using the SoundTouchPlus [preset_list](https://github.com/thlucas1/homeassistantcomponent_soundtouchplus/wiki/Services-Provided#get-preset-list) service.  The presets are retrieved in real time by the device (not cached), so any preset changes you just made via the SoundTouch App or from the device will show up immediately.  The card will also update if the SoundTouchPlus integration detects a preset list change in real-time (e.g. when a preset is set via the SoundTouch App, or physical button press).

An item may be selected for play immediately by clicking on the item.  The media browser also supports setting a preset to the currently playing content; simply press and hold a preset item for 2 seconds, then release and the preset will be stored.  Note that the currently playing content item must be marked as `isPresetable` in order for it to be stored as a preset.


## User Presets Section
This section will display User Presets that are defined in the card configuration.  Note that these presets are not part of your SoundTouch device, but are part of the SoundTouchPlus Card configuration.  They allow you to define frequently used links to favorite content for quick and easy access.

User-defined presets also support filtering of other section content.  For example, you could configure a user preset to display the recently played section and filter the contents for Spotify sources.

#### How It Looks (Panel Format)
<img src="images/ui/masonry/userpresets.png?v01_20250211">   

Use the [User Presets Card Configuration Editor](./Configuration-Options#user-preset-section-options) to change the look and feel of the section.

Results are presented to the user in a media browser list format.  You can filter the list (by name) if necessary, as well as refresh the list content.

The media browser list supports both icon and list formats based on card configuration settings.  The size of the icons is also responsive, in that they will expand / shrink in size to fill the available space.  The list of results also supports [custom image url's](./Configuration-Options#customimageurls) based on the item title, so that you can manually override the image that is displayed for a list item if you like.

#### How It Works
An item may be selected for play immediately by clicking on the item.  Actions / information details can be displayed by click-holding the selected media list tile image; click the back button to return to the media list.  

User Presets can be defined directly in the card configuration, or defined in a JSON-formatted file that can be shared among cards.

Please refer to the [User Presets Card Configuration Editor](./Configuration-Options#user-preset-section-options) wiki document for examples of how to define user preset content items.

#### Actions / Information Details - User Preset (Masonry Format)
<img src="images/ui/masonry/userpresets_actions.png?v01_20250211">   

There are currently no actions available for this section.

Information details displayed include the following:

- `Name` - Friendly name to display that represents the media item.
- `Source` - ContentItem source value used to reference the item.
- `Source Acccount` - ContentItem source account value used to reference the item.
- `Location` - ContentItem location value used to reference the item.
- `Type` - ContentItem type value used to reference the item.
- `Origin` - Origin location of the content item (e.g. `config`, `<JSON file path>`).


## Recently Played Section
This section will display Recently Played items.

If the device supports websockets, then the recently played cache will be queried (if enabled).  
If the device does not support websockets OR the recently played cache is disabled, then the SoundTouch device will be queried for recently played items.

Note that SoundTouch device recently played items will NOT contain coverart images for played items.  This is because the Bose firmware removes the image links due to copyrights.

#### How It Looks (Panel Format)
<img src="images/ui/masonry/recents.png?v01_20250211">   

Use the [Recently Played Card Configuration Editor](./Configuration-Options#recently-played-section-options) to change the look and feel of the section.

Results are presented to the user in a media browser list format.  You can filter the list (by name) if necessary, as well as refresh the list content.

The media browser list supports both icon and list formats based on card configuration settings.  The size of the icons is also responsive, in that they will expand / shrink in size to fill the available space.  The list of results also supports [custom image url's](./Configuration-Options#customimageurls) based on the item title, so that you can manually override the image that is displayed for a list item if you like.

#### How It Works

If the device supports websockets, then Recently Played items are retrieved from the recently played cache using the [recent_list](https://github.com/thlucas1/homeassistantcomponent_soundtouchplus/wiki/Services-Provided#get-recent-list-cache) service.

If the device does not support websockets, or the recently played cache list is disabled, then Recently Played items are retrieved from the SoundTouch device using the SoundTouchPlus [recent_list](https://github.com/thlucas1/homeassistantcomponent_soundtouchplus/wiki/Services-Provided#get-recent-list) service.  The items are retrieved in real time by the device (not cached).  

The card will also update if the SoundTouchPlus integration detects a recently played list change in real-time.

An item may be selected for play immediately by clicking on the item.


## Pandora Stations Section
This section will display Station favorites from the Pandora music service.

#### How It Looks (Panel Format)
<img src="images/ui/masonry/pandora_stations.png?v01_20250211">   

Use the [Pandora Card Configuration Editor](./Configuration-Options#pandora-section-options) to change the look and feel of the section.

Results are presented to the user in a media browser list format.  You can filter the list (by name) if necessary, as well as refresh the list content.

The media browser list supports both icon and list formats based on card configuration settings.  The size of the icons is also responsive, in that they will expand / shrink in size to fill the available space.  The list of results also supports [custom image url's](./Configuration-Options#customimageurls) based on the item title, so that you can manually override the image that is displayed for a list item if you like.

#### How It Works
You must have the Pandora music service configured on the SoundTouch device in order for the card to access Pandora Stations.  The Pandora music service can be added and configured via the Bose SoundTouch App.  The SoundTouch device limits you to one Pandora music service user account per device, which must match the [Pandora source account configured](./Configuration-Options#pandorasourceaccount-source-account) in the card.

The card accesses the Pandora music service via the SoundTouch device.  There is no direct communication from the card to the Pandora music service; the SoundTouch device makes requests to and receives responses from the Pandora music service.

Pandora Stations are retrieved from the SoundTouch device using the `PANDORA` source.  The stations are retrieved in real time by the device (not cached), so any stations you just added via the Pandora web or mobile player should show up immediately upon the next refresh of the media list in the card.
