Most of the configuration of the card can be done via the Card Editor UI, though there are a few options that must be configured manually.  The options documented below will indicate how they can be edited (manual or UI); assume UI editing is available unless otherwise specified.

There are a few assumptions to be made when perusing this document:
- You should be familiar with how to edit (and possibly create) an HA dashboard.
- You should be familiar with how to add a new card using the UI card-picker, or how to configure a dashboard card manually via YAML.
- The [SoundTouchPlus Integration](https://github.com/thlucas1/homeassistantcomponent_soundtouchplus/wiki) is installed, configured, and up to date.

Use the following index to get to where you want to be.

* [Pick a Card](#card-picker)

* [General Options](#general-options)
  * [`sections`](#sections)
  * [`entity_id`](#entity_id)
  * [`title`](#title)
  * [`width`](#width)
  * [`height`](#height)
  * [`sectionDefault`](#sectiondefault)
  * [`touchSupportDisabled`](#touchsupportdisabled)
  * [`cardImageThumbnailsReplaceHttpWithHttps`](#cardimagethumbnailsreplacehttpwithhttps)

* [Player Section Options](#player-section-options)

  * [Player Section General Status Options](#player-section-general-status-options)
    * [`playerBackgroundImageSize`](#playerbackgroundimagesize)

  * [Player Section Header Status Options](#player-section-header-status-options)
    * [`playerHeaderTitle`](#playerheadertitle)
    * [`playerHeaderArtistTrack`](#playerheaderartisttrack)
    * [`playerHeaderAlbum`](#playerheaderalbum)
    * [`playerHeaderNoMediaPlayingText`](#playerheadernomediaplayingtext)
    * [`playerHeaderBackgroundColor`](#playerheaderbackgroundcolor)
    * [`playerHeaderHideProgressBar`](#playerheaderhideprogressbar)
    * [`playerHeaderHide`](#playerheaderhide)

  * [Player Section Media Control Options](#player-section-media-control-options)
    * [`playerControlsIconSize`](#playercontrolsiconsize)
    * [`playerControlsHideShuffle`](#playercontrolshideshuffle)
    * [`playerControlsHideTrackPrev`](#playercontrolshidetrackprev)
    * [`playerControlsHidePlayPause`](#playercontrolshideplaypause)
    * [`playerControlsHideTrackNext`](#playercontrolshidetracknext)
    * [`playerControlsHideRepeat`](#playercontrolshiderepeat)
    * [`playerControlsHideRatingControls`](#playercontrolshideratingcontrols)
    * [`playerControlsHide`](#playercontrolshide)

  * [Player Section Volume Control Options](#player-section-volume-control-options)
    * [`playerControlsBackgroundColor`](#playercontrolsbackgroundcolor)
    * [`playerVolumeMaxValue`](#playervolumemaxvalue)
    * [`playerVolumeControlsHideMute`](#playervolumecontrolshidemute)
    * [`playerVolumeControlsHidePower`](#playervolumecontrolshidepower)
    * [`playerVolumeControlsHideSlider`](#playervolumecontrolshideslider)
    * [`playerVolumeControlsHideLevels`](#playervolumecontrolshidelevels)

* [Sources Section Options](#sources-section-options)
  * [`sourceBrowserItemsHideTitle`](#sourcebrowseritemshidetitle)
  * [`sourceBrowserItemsPerRow`](#sourcebrowseritemsperrow)
  * [`sourceBrowserSubTitle`](#sourcebrowsersubtitle)
  * [`sourceBrowserTitle`](#sourcebrowsertitle)
  
* [Device Preset Section Options](#device-preset-section-options)
  * [`presetBrowserItemsHideSubTitle`](#presetbrowseritemshidesubtitle)
  * [`presetBrowserItemsHideTitle`](#presetbrowseritemshidetitle)
  * [`presetBrowserItemsPerRow`](#presetbrowseritemsperrow)
  * [`presetBrowserSubTitle`](#presetbrowsersubtitle)
  * [`presetBrowserTitle`](#presetbrowsertitle)

* [UserPreset Section Options](#userpreset-section-options)
  * [`userPresetBrowserItemsHideSubTitle`](#userpresetbrowseritemshidesubtitle)
  * [`userPresetBrowserItemsHideTitle`](#userpresetbrowseritemshidetitle)
  * [`userPresetBrowserItemsPerRow`](#userpresetbrowseritemsperrow)
  * [`userPresetBrowserSubTitle`](#userpresetbrowsersubtitle)
  * [`userPresetBrowserTitle`](#userpresetbrowsertitle)
  * [`userPresetsFile`](#userpresetsfile)
  * [`userPresets`](#userpresets)
  * [`userPresets` (DLNA URL)](#userpresets-dlna-url)
  * [`userPresets` (Filter Section Media)](#userpresets-filter-section-media)

* [Recently Played Section Options](#recently-played-section-options)
  * [`recentBrowserItemsHideSubTitle`](#recentbrowseritemshidesubtitle)
  * [`recentBrowserItemsHideTitle`](#recentbrowseritemshidetitle)
  * [`recentBrowserItemsPerRow`](#recentbrowseritemsperrow)
  * [`recentBrowserSubTitle`](#recentbrowsersubtitle)
  * [`recentBrowserTitle`](#recentbrowsertitle)

* [Pandora Section Options](#pandora-section-options)
  * [`pandoraBrowserItemsHideTitle`](#pandorabrowseritemshidetitle)
  * [`pandoraBrowserItemsPerRow`](#pandorabrowseritemsperrow)
  * [`pandoraBrowserSubTitle`](#pandorabrowsersubtitle)
  * [`pandoraBrowserTitle`](#pandorabrowsertitle)
  * [`pandoraSourceAccount`](#pandorasourceaccount)

* [Manual Configuration Options](#manual-configuration-options)
  * [`customImageUrls`](#customimageurls)
    * [`default`](#customimageurls---default)
    * [`playerBackground`](#customimageurls---playerbackground)
    * [`playerOffBackground`](#customimageurls---playeroffbackground)

* [Theming Card Configuration Options](#theming-card-configuration-options)

* [Title Formatter Options](#title-formatter-options)

* [Debug Support](#debug-support)


## Card Picker
Use the standard Home Assistant card picker to add the card to the dashboard.  If you are new to HA dashboards, then you will want to check out the HA docs on [How to Create a New Dashboard](https://www.home-assistant.io/dashboards/dashboards/#creating-a-new-dashboard), as well as [How to Edit a New Dashboard](https://www.home-assistant.io/dashboards/dashboards/#editing-a-new-dashboard).

Once the card picker is displayed, click on the "By Card" search option to narrow the list of cards; you can use  `SoundTouch` in the search cards entry field to quickly narrow the choices.

The card picker tile will look like this:  

<img src="images/config/cardpicker.png?v01_20250211">

Click on the `SoundTouchPlus Card` entry to add the card to your dashboard, and enter the configuration editor to start configuring the card.  By default, all card sections will be enabled.  

Start by selecting the [Media Player Entity Id](#entity_id) of the SoundTouchPlus media player that is configured.  If the media player list is empty, then it denotes there is no SoundTouchPlus Media Player(s) configured, OR that none is active / enabled.  Please refer to the [SoundTouchPlus Integration](https://github.com/thlucas1/homeassistantcomponent_soundtouchplus/wiki) wiki for instructions on how to install and configure the SoundTouchPlus media player(s).


## General Options

These options control the overall look and feel of the card.

### How it Looks

<img src="images/config/editor_general.png?v01_20250430a">

### `sections`
Controls which sections of the card will be visible.  Values are case-sensitive.

- type: string array
- required: false
- default: `[player]`

The following values are allowed:
- `player` Media Player controls and information.
- `pandorastations` Pandora Stations section will be displayed.
- `presets` Device Presets section will be displayed.
- `recents` Recently Played section will be displayed.
- `sources` Sources section will be displayed.
- `userpresets` User Presets section will be displayed.

The `player` section will be enabled if no section(s) is specified.

_YAML Example - All Sections_  
This will enable all sections of the card.
```
sections:
  - sources
  - presets
  - userpresets
  - recents
  - pandorastations
  - player
```  

_YAML Example - Media Player Section_  
This will enable only the Media Player section of the card.
```
sections:
  - player
```  

### `entity_id`
SoundTouchPlus media player entity id that will be used to retrieve data from the SoundTouch device.  

- type: string
- required: true
- default: none

This must be a [SoundTouchPlus Integration](https://github.com/thlucas1/homeassistantcomponent_soundtouchplus/wiki) media player, as it knows how to communicate with the SoundTouch device (other media players do not).

The Card Editor Preview area will display a `Start by configuring a media player entity` welcome message until this option is set with a valid value.  No other sections of the card can be configured until this option is set.

_YAML Example_  
```
entity: media_player.bose_st10_1
```  

### `title`
Title that is displayed at the top of the card, above the section area.  

- type: string
- required: false
- default: none

Omit this parameter to hide the display area.  

This value supports [Title Formatter Options](#title-formatter-options).

_YAML Example_  
Display the specified text along with the media player name.  
Renders the following:  `SoundTouchPlus Card "Office Speaker"`
```
title: SoundTouchPlus Card - "{player.name}"
```  

### `width`
Width of the card, as expressed in 'rem' units.  

- type: number | string
- required: false
- default: 35.15

The numeric (rem units) format is good for Masonry dashboard types, where the card must be positioned alongside other cards in the space.

A value of "fill" can also be used to utilize 100% of the available horizontal space.  This is good for Panel dashboard types, where you want the whole space filled up with the card contents.

_YAML Example_  
Renders the card with a width of 40.5rem units.
```
width: 40.5
```  
Renders the card with a width of 100%.
```
width: fill
```  

### `height`
Height of the card, as expressed in 'rem' units.  

- type: number | string
- required: false
- default: 35.15

The numeric (rem units) format is good for Masonry dashboard types, where the card must be positioned alongside other cards in the space.

A value of "fill" can also be used to utilize 100% of the available vertical space.  This is good for Panel dashboard types, where you want the whole space filled up with the card contents.

_YAML Example_  
Renders the card with a height of 40.5rem units.
```
height: 40.5
```  
Renders the card with a height of 100%.
```
height: fill
```  

### `sectionDefault`
Section of the card to display by default; the specified section value must be a valid section identifier name, and the section must be enabled via the `sections` list.

Value is case-sensitive.

- type: string
- required: false
- default: `player`

Refer to the [`sections`](#sections) option for available section values.

The `player` section will be used if no section value is specified.

_YAML Example - User Presets Sections_  
This will display the User Presets section by default.
```
sectionDefault: userpresets
```  

### `touchSupportDisabled`
True to disable touch events for media browser content tile items; othersie, False to enable touch events if touch screen support is detected programatically.

- type: boolean
- required: false
- default: false

This will disable the addition of `@touchstart` and `@touchend` even handlers, even if touchscreen events are supported.  It will force the addition of `@click`, `@mousedown`, and `@mouseup` event handlers to be added instead.  These events are utilized to enable the "click and hold" / "tap and hold" / "long-press" functionality of media browser content tile items.

You should set this option to `true` if you have issues while trying to click on a media browser content tile and nothing happens.

_YAML Example_  
Will disable touch support events for media browser items
```
touchSupportDisabled: true
```  

### `cardImageThumbnailsReplaceHttpWithHttps`
True to force image url thumbnails that utilize `http://` prefixes to use an `https://` prefix instead.

- type: boolean
- required: false
- default: false

If your HA dashboard is loaded over HTTPS but an image is requested from an `http://` URL, the embedded browser may block the image as insecure mixed content.  This happens frequently (by default) for devices that utilize the Android OS.  

_YAML Example_  
```
cardImageThumbnailsReplaceHttpWithHttps: true
```  

## Player Section Options

These options control the look and feel of the Player section of the card.  This section is divided into 4 subsections: general status, header status, media controls, and volume controls.

### Player Section General Status Options

The following document the options for the General Status area of the Player section.  

### How it Looks
<img src="images/config/editor_player_general.png?v01_20250211">

### `playerBackgroundImageSize`
Size of the player background image.

- type: string
- required: false
- default: 100% 100%

This option value can contain any valid value for the CSS `background-size` property.

Suggested values for this option are:
* `100% 100%` - image size is 100%, stretching to fill available space.
* `contain` - image is contained in the boundaries without stretching.
* `cover` - image covers the entire background, stretching to fill available space.

_YAML Example_  
Image covers the entire background, stretching to fill available space.
```
playerBackgroundImageSize: cover
```  

### Player Section Header Status Options

The following document the options for the Header Status area of the Player section.  This area contains the progress bar, the section title text, and 2 lines of sub-title text.  All text fields can be customized using [Title Formatter Options](#title-formatter-options).

### How it Looks
<img src="images/config/editor_player_header.png?v01_20250211">

### `playerHeaderTitle`
Title displayed in the header area of the Player section form.

- type: string
- required: false
- default: none

Omit this parameter to hide the display area.  

This value supports [Title Formatter Options](#title-formatter-options).

_YAML Example_  
Display the specified text along with the name of the media player.  
Renders the following:  `"Bose-ST10-1" Player`
```
playerHeaderTitle: '"{player.name}" Player'
```  

### `playerHeaderArtistTrack`
Artist and Track info displayed in the header area of the Player section form.

- type: string
- required: false
- default: none

Omit this parameter to hide the display area.  

This value supports [Title Formatter Options](#title-formatter-options).

_YAML Example_  
Display the currently playing artist and media track title.  
Renders the following:  `Resurrection Band - Lovespeak`
```
playerHeaderArtistTrack: '{player.media_artist} - {player.media_title}'
```  

### `playerHeaderAlbum`
Album info displayed in the header area of the Player section form.

- type: string
- required: false
- default: none

Omit this parameter to hide the display area.  

This value supports [Title Formatter Options](#title-formatter-options).

_YAML Example_  
Display the currently playing media album name.  
Renders the following:  `Ampendectomy`
```
playerHeaderAlbum: '{player.media_album_name}'
```  

### `playerHeaderNoMediaPlayingText`
Text to display in the header area of the Player section form when no media is currently playing.

- type: string
- required: false
- default: none

Omit this parameter to display the default 'No Media Playing' value.

This value supports [Title Formatter Options](#title-formatter-options).

_YAML Example_  
Display the specified text if no media is currently playing.  
```
playerHeaderNoMediaPlayingText: 'No Media is Currently Playing'
```  

### `playerHeaderBackgroundColor`
Color value for the Player header area background gradient, in #HHRRGGBB format.  
Specify 'transparent' to remove the background gradient effect.  

- type: string
- required: false
- default: '#000000bb'

_YAML Example_  
```
playerHeaderBackgroundColor: transparent
```  

### `playerHeaderHideProgressBar`
Hide progress bar in the header area of the Player section form.

- type: boolean
- required: false
- default: false

_YAML Example_  
```
playerHeaderHideProgressBar: false
```  

### `playerHeaderHide`
Hide header area of the Player section form.

- type: boolean
- required: false
- default: false

_YAML Example_  
```
playerHeaderHide: false
```  


### Player Section Media Control Options

The following document the options for the Media Controls area of the Player section.

### How it Looks
<img src="images/config/editor_player_controls.png?v01_20250211">

### `playerControlsIconSize`
Size of the icons in the Player controls area.  This also includes the volume mute and power on / off icons.

- type: string
- required: false
- default: '1.75rem'

_YAML Example_  
```
playerControlsIconSize: '3.0rem'
```  

### `playerControlsHideShuffle`
Hide shuffle button in the controls area of the Player section form.

- type: boolean
- required: false
- default: false

_YAML Example_  
```
playerControlsHideShuffle: false
```  

### `playerControlsHideTrackPrev`
Hide previous track button in the controls area of the Player section form.

- type: boolean
- required: false
- default: false

_YAML Example_  
```
playerControlsHideTrackPrev: false
```  

### `playerControlsHidePlayPause`
Hide play / pause button in the controls area of the Player section form.

- type: boolean
- required: false
- default: false

_YAML Example_  
```
playerControlsHidePlayPause: false
```  

### `playerControlsHideTrackNext`
Hide next track button in the controls area of the Player section form.

- type: boolean
- required: false
- default: false

_YAML Example_  
```
playerControlsHideTrackNext: false
```  

### `playerControlsHideRatingControls`
Hide thumbs up / down rating buttons in the controls area of the Player section form.
Rating buttons are automatically hidden if the selected SOURCE does not support ratings (e.g. if the `stp_nowplaying_isratingenabled` player attribute is null).

- type: boolean
- required: false
- default: false

_YAML Example_  
```
playerControlsHideRatingControls: false
```  

### `playerControlsHideRepeat`
Hide repeat button in the controls area of the Player section form.

- type: boolean
- required: false
- default: false

_YAML Example_  
```
playerControlsHideRepeat: false
```  

### `playerControlsHide`
Hide media controls area of the Player section form.  This hides all media controls, as well as the volume slider, mute button, and power button.

- type: boolean
- required: false
- default: false

_YAML Example_  
```
playerControlsHide: false
```  

### Player Section Volume Control Options

The following document the options for the Volume Controls area of the Player section.

### How it Looks
<img src="images/config/editor_player_volume.png?v01_20250211">

### `playerControlsBackgroundColor`
Color value for the Player controls area background gradient, in #HHRRGGBB format.  
Specify 'transparent' to hide the background area.  

- type: string
- required: false
- default: '#000000bb'

_YAML Example_  
```
playerControlsBackgroundColor: transparent
```  

### `playerVolumeMaxValue`
Maximum volume value allowed to be set via the card user-interface.  This value does not apply if adjusting the volume via services or other media player UI's.

- type: integer
- required: false
- default: 100
- range: 10 - 100

Limit max volume to 75 percent.
_YAML Example_  
```
playerVolumeMaxValue: 75
```  

### `playerVolumeControlsHideMute`
Hide mute button in the volume controls area of the Player section form.

- type: boolean
- required: false
- default: false

_YAML Example_  
```
playerVolumeControlsHideMute: false
```  

### `playerVolumeControlsHidePower`
Hide power button in the volume controls area of the Player section form.

- type: boolean
- required: false
- default: false

_YAML Example_  
```
playerVolumeControlsHidePower: false
```  

### `playerVolumeControlsHideSlider`
Hide volume slider control in the volume controls area of the Player section form.

- type: boolean
- required: false
- default: false

_YAML Example_  
```
playerVolumeControlsHideSlider: false
```  

### `playerVolumeControlsHideLevels`
Hide volume level numbers and percentages in the volume controls area of the Player section form.  Volume slider control is not affected by this setting.

- type: boolean
- required: false
- default: false

_YAML Example_  
```
playerVolumeControlsHideLevels: false
```  


## Sources Section Options

These options control the look and feel of the Sources section of the card.

### How it Looks
<img src="images/config/editor_sources.png?v01_20250211">

### `sourceBrowserItemsHideTitle`
Hide titles displayed for Sources browser items.

- type: boolean
- required: false
- default: false

If the Title is hidden, then the sub-title is also hidden.

_YAML Example_  
```
sourceBrowserItemsHideTitle: false
```  

### `sourceBrowserItemsPerRow`
Number of items to display in a single row of the Sources browser section form.

- type: integer
- required: false
- default: 3
- range: 1 - 6

Use a value of 1 to display the items as a vertical list.  
Use a value of more than 1 to display the items in a horizontal list.

_YAML Example_  
```
sourceBrowserItemsPerRow: 3
```  

### `sourceBrowserSubTitle`
Sub-Title displayed at the top of the Sources browser section form.

- type: string
- required: false
- default: none

Omit this parameter to hide the display area.  

This value supports [Title Formatter Options](#title-formatter-options).

_YAML Example_  
```
sourceBrowserSubTitle: click an item to select source
```  

### `sourceBrowserTitle`
Title displayed at the top of the Sources browser section form.

- type: string
- required: false
- default: none

Omit this parameter to hide the display area.  

This value supports [Title Formatter Options](#title-formatter-options).

_YAML Example_  
Display the specified text along with the name of the media player.  
Renders the following:  `"Bose-ST10-1" Sources (7 items)`
```
sourceBrowserTitle: '"{player.name}" Sources ({medialist.filteritemcount} items)'
```  


## Device Preset Section Options

These options control the look and feel of the Device Presets section of the card.

### How it Looks
<img src="images/config/editor_device_presets.png?v01_20250211">

### `presetBrowserItemsHideSubTitle`
Hide sub-titles displayed for media browser items.

- type: boolean
- required: false
- default: false

_YAML Example_  
```
presetBrowserItemsHideSubTitle: false
```  

### `presetBrowserItemsHideTitle`
Hide titles displayed for media browser items.

- type: boolean
- required: false
- default: false

If the Title is hidden, then the sub-title is also hidden.

_YAML Example_  
```
presetBrowserItemsHideTitle: false
```  

### `presetBrowserItemsPerRow`
Number of items to display in a single row of the media browser section form.

- type: integer
- required: false
- default: 3
- range: 1 - 6

Use a value of 1 to display the items as a vertical list.  
Use a value of more than 1 to display the items in a horizontal list.

_YAML Example_  
```
presetBrowserItemsPerRow: 3
```  

### `presetBrowserSubTitle`
Sub-Title displayed at the top of the media browser section form.

- type: string
- required: false
- default: none

Omit this parameter to hide the display area.  

This value supports [Title Formatter Options](#title-formatter-options).

_YAML Example_  
```
presetBrowserSubTitle: click an item to select preset; click-hold to store preset
```  

### `presetBrowserTitle`
Title displayed at the top of the media browser section form.

- type: string
- required: false
- default: none

Omit this parameter to hide the display area.  

This value supports [Title Formatter Options](#title-formatter-options).

_YAML Example_  
Display the specified text along with the name of the media player, number of items in the list, and the datetime the list was last refreshed.  
Renders the following:  `"Bose-ST10-1" Presets (6 items, 2/10/2025, 9:10:12 AM)`
```
presetBrowserTitle: '"{player.name}" Presets ({medialist.filteritemcount} items, {medialist.lastupdatedon})'
```  


## UserPreset Section Options

These options control the look and feel of the User Presets section of the card.

### How it Looks
<img src="images/config/editor_userpresets.png?v01_20250211">

### `userPresetBrowserItemsHideSubTitle`
Hide sub-titles displayed for media browser items.

- type: boolean
- required: false
- default: false

_YAML Example_  
```
userPresetBrowserItemsHideSubTitle: false
```  

### `userPresetBrowserItemsHideTitle`
Hide titles displayed for media browser items.

- type: boolean
- required: false
- default: false

If the Title is hidden, then the sub-title is also hidden.

_YAML Example_  
```
userPresetBrowserItemsHideTitle: false
```  

### `userPresetBrowserItemsPerRow`
Number of items to display in a single row of the media browser section form.

- type: integer
- required: false
- default: 3
- range: 1 - 6

Use a value of 1 to display the items as a vertical list.  
Use a value of more than 1 to display the items in a horizontal list.

_YAML Example_  
```
userPresetBrowserItemsPerRow: 3
```  

### `userPresetBrowserSubTitle`
Sub-Title displayed at the top of the media browser section form.

- type: string
- required: false
- default: none

Omit this parameter to hide the display area.  

This value supports [Title Formatter Options](#title-formatter-options).

_YAML Example_  
```
userPresetBrowserSubTitle: click an item to play content; click-hold for actions
```  

### `userPresetBrowserTitle`
Title displayed at the top of the media browser section form.

- type: string
- required: false
- default: none

Omit this parameter to hide the display area.  

This value supports [Title Formatter Options](#title-formatter-options).

_YAML Example_  
Display the specified text along with the number of items in the list, and the datetime the list was last refreshed.  
Renders the following:  `User Presets (24 items, 2/10/2025, 9:10:12 AM)`
```
userPresetBrowserTitle: 'User Presets ({medialist.filteritemcount} items, {medialist.lastupdatedon})'
```  

### `userPresetsFile`
Media content item entries that represent the content to play, stored in a JSON file format.  Use this option if you wish to share your presets among multiple card definitions.

- type: array of ContentItemParent objects in JSON format
- required: false
- default: none

Omit this parameter to not define any user presets in a file.

_YAML Example_  
This will look for the file in your HA configration directory (e.g. where configuration.yaml resides) `www` folder: `/config/www/soundtouchplus/userpresets.json`.
```
userPresetsFile: /local/soundtouchplus/userpresets.json
```
_JSON File Example_  
The following tries to document the various popular sources that are available to play content from.  
This is by no means a complete list.  
Substitute your user-specific information in the various items (e.g. "yourSpotifySourceAccount" with your Spotify user-id value, "yourPandoraUserId" with your Pandora user-id value, etc).
```
[
  {
    "ContentItem": {
      "Name": "K-Love Radio",
      "ContainerArt": "http://cdn-profiles.tunein.com/s33828/images/logog.png?t=637986894890000000",
      "Location": "/v1/playback/station/s33828",
      "Source": "TUNEIN",
      "TypeValue": "stationurl"
    }
  },
  {
    "ContentItem": {
      "Name": "Playlist Daily Mix 1",
      "ContainerArt": "https://dailymix-images.scdn.co/v2/img/ab6761610000e5ebcd3f796bd7ea49ed7615a550/1/en/default",
      "Location": "spotify:playlist:37i9dQZF1E39vTG3GurFPW",
      "Source": "SPOTIFY",
      "SourceAccount": "yourSpotifySourceAccount",
      "TypeValue": "uri"
    }
  },
  {
    "ContentItem": {
      "Name": "Artist Mercy Me",
      "ContainerArt": "https://i.scdn.co/image/ab67616d0000b27316c019c87a927829804caf0b",
      "Location": "spotify:artist:6APm8EjxOHSYM5B4i3vT3q",
      "Source": "SPOTIFY",
      "SourceAccount": "yourSpotifySourceAccount",
      "TypeValue": "uri"
    }
  },
  {
    "ContentItem": {
      "Name": "Album Welcome to the New",
      "ContainerArt": "https://i.scdn.co/image/ab67616d0000b27316c019c87a927829804caf0b",
      "Location": "spotify:album:6vc9OTcyd3hyzabCmsdnwE",
      "Source": "SPOTIFY",
      "SourceAccount": "yourSpotifySourceAccount",
      "TypeValue": "uri"
    }
  },
  {
    "ContentItem": {
      "Name": "Track I Still Believe",
      "ContainerArt": "https://i.scdn.co/image/ab67616d0000b27391efaaa4c9b4b311ddc428b0",
      "Location": "spotify:track:3EtOah8NqZ1FqpQR837v0z",
      "Source": "SPOTIFY",
      "SourceAccount": "yourSpotifySourceAccount",
      "TypeValue": "uri"
    }
  },
  {
    "ContentItem": {
      "Name": "Episode We Can Do Hard Things",
      "ContainerArt": "https://i.scdn.co/image/ab6765630000ba8a31936fcc7887c8a10ba9af9d",
      "Location": "spotify:episode:3tWDribcG7X5Q6KBx8xupp",
      "Source": "SPOTIFY",
      "SourceAccount": "yourSpotifySourceAccount",
      "TypeValue": "uri"
    }
  },
  {
    "ContentItem": {
      "Name": "Podcast K-Love On The Mic",
      "ContainerArt": "https://i.scdn.co/image/206f1a5d5e27e9516a5c0cdb06ee3ae079a78ac9",
      "Location": "spotify:show:39EidgdUzHLZ1Wab01NiGk",
      "Source": "SPOTIFY",
      "SourceAccount": "yourSpotifySourceAccount",
      "TypeValue": "uri"
    }
  },
  {
    "ContentItem": {
      "Name": "Zach Williams Radio",
      "ContainerArt": "https://content-images.p-cdn.com/images/68/88/0d/fb/aed34095a11118d2aa7b02a2/_500W_500H.jpg",
      "Location": "126740707481236361",
      "Source": "PANDORA",
      "SourceAccount": "yourPandoraUserId"
    }
  },
  {
    "ContentItem": {
      "Name": "NAS Album",
      "ContainerArt": "http://192.168.1.1:10243/WMPNSSv4/2050238549/0_N18xMTRlOGRlOS00MDE5.jpg?albumArt=true",
      "Location": "7_11412345",
      "Source": "STORED_MUSIC",
      "SourceAccount": "d09708a1-5953-44bc-a413-123456789012/0"
    }
  },
  {
    "ContentItem": {
      "Name": "DLNA Album",
      "ContainerArt": "http://192.168.1.1:8085/v1/albums/983/image?_=1&amp;w=62",
      "Location": "album:983",
      "Source": "LOCAL_MUSIC",
      "SourceAccount": "3f205110-4a57-4e91-810a-ad949d25abb2",
      "TypeValue": "album"
    }
  },
  {
    "ContentItem": {
      "Name": "Recent Spotify",
      "ContainerArt": "https://t.scdn.co/media/original/genre-images-square-274x274_5e50d72b846a198fcd2ca9b3aef5f0c8_274x274.jpg",
      "Source": ""
    },
    "filter_section": "recents",
    "filter_criteria": "Spotify",
    "type": "filtersection",
  }
]
```

### `userPresets` User Preset Content Items
Media content item entries that represent the content to play.

- type: array of ContentItemParent objects.
- required: false
- default: none

Omit this parameter to not define any user presets.

_YAML Example_  
The following tries to document the various popular sources that are available to play content from.  
This is by no means a complete list.  
Substitute your user-specific information in the various items (e.g. "yourSpotifySourceAccount" with your Spotify user-id value, "yourPandoraUserId" with your Pandora user-id value, etc).
```
userPresets:
  - ContentItem:
      Name: K-Love Radio
      ContainerArt: 'http://cdn-profiles.tunein.com/s33828/images/logog.png?t=637986894890000000'
      Location: '/v1/playback/station/s33828'
      Source: TUNEIN
      TypeValue: stationurl
  - ContentItem:
      Name: Spotify Playlist Daily Mix 1
      ContainerArt: 'https://dailymix-images.scdn.co/v2/img/ab6761610000e5ebcd3f796bd7ea49ed7615a550/1/en/default'
      Location: 'spotify:playlist:37i9dQZF1E39vTG3GurFPW'
      Source: SPOTIFY
      SourceAccount: yourSpotifySourceAccount
      TypeValue: uri
  - ContentItem:
      Name: Spotify Artist Mercy Me
      ContainerArt: 'https://i.scdn.co/image/ab67616d0000b27316c019c87a927829804caf0b'
      Location: 'spotify:artist:6APm8EjxOHSYM5B4i3vT3q'
      Source: SPOTIFY
      SourceAccount: yourSpotifySourceAccount
      TypeValue: uri
  - ContentItem:
      Name: Spotify Album Welcome to the New
      ContainerArt: 'https://i.scdn.co/image/ab67616d0000b27316c019c87a927829804caf0b'
      Location: 'spotify:album:6vc9OTcyd3hyzabCmsdnwE'
      Source: SPOTIFY
      SourceAccount: yourSpotifySourceAccount
      TypeValue: uri
  - ContentItem:
      Name: Track I Still Believe
      ContainerArt: 'https://i.scdn.co/image/ab67616d0000b27391efaaa4c9b4b311ddc428b0'
      Location: 'spotify:track:3EtOah8NqZ1FqpQR837v0z'
      Source: SPOTIFY
      SourceAccount: yourSpotifySourceAccount
      TypeValue: uri
  - ContentItem:
      Name: Spotify Episode We Can Do Hard Things
      ContainerArt: 'https://i.scdn.co/image/ab6765630000ba8a31936fcc7887c8a10ba9af9d'
      Location: 'spotify:episode:3tWDribcG7X5Q6KBx8xupp'
      Source: SPOTIFY
      SourceAccount: yourSpotifySourceAccount
      TypeValue: uri
  - ContentItem:
      Name: Spotify Podcast K-Love On The Mic
      ContainerArt: 'https://i.scdn.co/image/206f1a5d5e27e9516a5c0cdb06ee3ae079a78ac9'
      Location: 'spotify:show:39EidgdUzHLZ1Wab01NiGk'
      Source: SPOTIFY
      SourceAccount: yourSpotifySourceAccount
      TypeValue: uri
  - ContentItem:
      Name: Pandora Zach Williams Radio
      ContainerArt: 'https://content-images.p-cdn.com/images/68/88/0d/fb/aed34095a11118d2aa7b02a2/_500W_500H.jpg'
      Location: '126740707481236361'
      Source: PANDORA
      SourceAccount: yourPandoraUserId
  - ContentItem:
      Name: NAS Album
      ContainerArt: http://192.168.1.1:10243/WMPNSSv4/2050238549/0_N18xMTRlOGRlOS00MDE5.jpg?albumArt=true
      Location: '7_11412345'
      Source: STORED_MUSIC
      SourceAccount: 'd09708a1-5953-44bc-a413-123456789012/0'
  - ContentItem:
      Name: DLNA Album
      ContainerArt: http://192.168.1.1:8085/v1/albums/983/image?_=1&amp;w=62
      Location: 'album:983'
      Source: LOCAL_MUSIC
      SourceAccount: '3f205110-4a57-4e91-810a-ad949d25abb2'
      TypeValue: album
  - ContentItem:
      Name: Recent Spotify
      ContainerArt: https://t.scdn.co/media/original/genre-images-square-274x274_5e50d72b846a198fcd2ca9b3aef5f0c8_274x274.jpg
      Source: ""
    filter_section: recents
    filter_criteria: Spotify
    type: filtersection
```  

#### `userPresets` DLNA URL
This can be used to build presets that play DLNA URL content.

Specify the following parameters to create DLNA URL presets:

* `type` (string)  
  The type of the preset item; must be `dlnaurl`.

* `artist` (string)  
  The message text that will appear in the NowPlaying Artist node for source-specific nowPlaying information; if omitted, default is "Unknown Artist".

* `album` (string)  
  The message text that will appear in the NowPlaying Album node for source-specific nowPlaying information; if omitted, default is "Unknown Album".

* `ContentItem` (ContentItem object)  

  * `Name` (string)  
    Title that will be displayed in the media browser tile (e.g. "70's Radio").  It is also the message text that will appear in the NowPlaying Track node for source-specific nowPlaying information; if omitted, default is "Unknown Track".
  * `ContainerArt` (string)  
    The url of the image to display for the media browser tile.  It is also used as the cover art image that represents the URL for source-specific nowPlaying information; if omitted, default is None.
  * `Location` (string)  
    The url to play; HTTPS URL's are not supported by this service due to DLNA restrictions.

_YAML Example_  
The following documents an example of DLNA URL user presets.
```
userPresets:
  - type: dlnaurl
    artist_name: Greatest Hits Radio
    album_name: "70's Classic Hits"
    ContentItem:
      Name: 70's Radio
      ContainerArt: >-
        https://image-cdn-ak.spotifycdn.com/image/ab67706c0000da849d37dd221d8aa1b35c545057
      Location: http://edge-bauerall-01-gos2.sharp-stream.com/ghr70s.aac
```

_YAML Example - JellyFin Media Server_  
The following documents an example of a DLNA URL user preset that points to a single track hosted by a Jellyfin Media Server.
```
userPresets:
  - type: dlnaurl
    artist_name: Eve 6
    album_name: "Eve 6"
    ContentItem:
      Name: Open Road Song
      ContainerArt: 'http://192.168.1.243:8096/Items/2d643595e001751fe83cd8b89a290d38/Images/Primary/0/e5b0ff798018155311fef6f91ae55134/jpg/480/480/0/0'
      Location: 'http://192.168.1.243:8096/dlna/audio/2d643595-e001-751f-e83c-d8b89a290d38/stream.mp3?MediaSourceId=2d643595e001751fe83cd8b89a290d38'
      Source: UPNP
      SourceAccount: UPnPUserName
      IsPresetable: false
```

#### `userPresets` Filter Section Media
This can be used to quickly display a section with the specified filter criteria.  For example, if you listen to numerous sources with "Radio" in the name you can quickly jump to and filter the Recently Played section for those matching titles.

To invoke the filter section functionality for a preset, specify the following parameters:

* `type` (string)  
  The type of the preset item; must be `filtersection`.

* `filter_section` (string)  
  Must be one of the following (case-sensitive) values:
  - `pandorastations` - Pandora Stations
  - `recents` - Recently Played section
  - `sources` - Sources section
  - `userpresets` - User Presets section

* `filter_criteria` (string)  
  Filter criteria to place in the filter text field of the specified filter section.

* `ContentItem` (ContentItem object)  

  * `Name` (string)  
    Title that will be displayed in the media browser tile (e.g. "Section Filter").
  * `ContainerArt` (string)  
    The url of the image to display for the media browser tile.  

_YAML Example_  
The following documents an example of user presets that utilizes the filter section functionality.
```
userPresets:
  - type: filtersection
    filter_section: pandorastations
    filter_criteria: Radio
    ContentItem:
      Name: Pandora Radio
      ContainerArt: >-
        https://t.scdn.co/media/original/genre-images-square-274x274_5e50d72b846a198fcd2ca9b3aef5f0c8_274x274.jpg
  - type: filtersection
    filter_section: recents
    filter_criteria: Radio
    ContentItem:
      Name: Recent Radio
      ContainerArt: >-
        https://t.scdn.co/media/original/genre-images-square-274x274_5e50d72b846a198fcd2ca9b3aef5f0c8_274x274.jpg
  - type: filtersection
    filter_section: recents,
    filter_criteria: Spotify,
    ContentItem:
      Name: Recent Spotify
      ContainerArt: >-
        https://t.scdn.co/media/original/genre-images-square-274x274_5e50d72b846a198fcd2ca9b3aef5f0c8_274x274.jpg
  - type: filtersection
    filter_section: userpresets
    filter_criteria: Pandora
    ContentItem:
      Name: Pandora UserPresets
      ContainerArt: >-
        https://t.scdn.co/media/original/genre-images-square-274x274_5e50d72b846a198fcd2ca9b3aef5f0c8_274x274.jpg
```


## Recently Played Section Options

These options control the look and feel of the Recently Played section of the card.

### How it Looks
<img src="images/config/editor_recently_played.png?v01_20250211">

### `recentBrowserItemsHideSubTitle`
Hide sub-titles displayed for Recently Played media browser items.

- type: boolean
- required: false
- default: false

_YAML Example_  
```
recentBrowserItemsHideSource: false
```  

### `recentBrowserItemsHideTitle`
Hide titles displayed for Recently Played media browser items.

- type: boolean
- required: false
- default: false

If the Title is hidden, then the sub-title is also hidden.

_YAML Example_  
```
recentBrowserItemsHideTitle: false
```  

### `recentBrowserItemsPerRow`
Number of items to display in a single row of the Recently Played media browser section form.

- type: integer
- required: false
- default: 3
- range: 1 - 6

Use a value of 1 to display the items as a vertical list.  
Use a value of more than 1 to display the items in a horizontal list.

_YAML Example_  
```
recentBrowserItemsPerRow: 3
```  

### `recentBrowserSubTitle`
Sub-Title displayed at the top of the Recently Played media browser section form.

- type: string
- required: false
- default: none

Omit this parameter to hide the display area.  

This value supports [Title Formatter Options](#title-formatter-options).

_YAML Example_  
```
recentBrowserSubTitle: click an item to play the content
```  

### `recentBrowserTitle`
Title displayed at the top of the Recently Played media browser section form.

- type: string
- required: false
- default: none

Omit this parameter to hide the display area.  

This value supports [Title Formatter Options](#title-formatter-options).

_YAML Example_  
Display the specified text along with the name of the media player, number of items in the list, and the datetime the list was last refreshed.  
Renders the following:  `Recently Played (200 items, 2/10/2025, 9:10:12 AM)`
```
recentBrowserTitle: 'Recently Played ({medialist.filteritemcount} items, {medialist.lastupdatedon})'
```  


## Pandora Section Options

These options control the look and feel of the Pandora section of the card.

### How it Looks
<img src="images/config/editor_pandora.png?v01_20250211">

### `pandoraBrowserItemsHideTitle` Media Browser Hide Titles
Hide titles displayed for Pandora media browser items.

- type: boolean
- required: false
- default: false

If the Title is hidden, then the sub-title is also hidden.

_YAML Example_  
```
pandoraBrowserItemsHideTitle: false
```  

### `pandoraBrowserItemsPerRow` Media Browser Items per Row
Number of items to display in a single row of the Pandora media browser section form.

- type: integer
- required: false
- default: 3
- range: 1 - 6

Use a value of 1 to display the items as a vertical list.  
Use a value of more than 1 to display the items in a horizontal list.

_YAML Example_  
```
pandoraBrowserItemsPerRow: 9
```  

### `pandoraBrowserSubTitle` Section Sub-Title
Sub-Title displayed at the top of the Pandora media browser section form.

- type: string
- required: false
- default: none

Omit this parameter to hide the display area.  

This value supports [Title Formatter Options](#title-formatter-options).

_YAML Example_  
```
pandoraBrowserSubTitle: click an item to play the content
```  

### `pandoraBrowserTitle` Section Title
Title displayed at the top of the Pandora media browser section form.

- type: string
- required: false
- default: none

Omit this parameter to hide the display area.  

This value supports [Title Formatter Options](#title-formatter-options).

_YAML Example_  
Display the specified text along with the number of items in the list, and the datetime the list was last refreshed.  
Renders the following:  `Pandora Stations (24 items, 2/10/2025, 9:10:12 AM)`
```
pandoraBrowserTitle: 'Pandora Stations ({medialist.filteritemcount} items, {medialist.lastupdatedon})'
```  

### `pandoraSourceAccount` Source Account
Source account (e.g. Pandora username) used to connect to the Pandora music service.  

- type: string
- required: true
- default: none

This account MUST be defined in the SoundTouch device source list.

When editing this option from the card editor, the Pandora section must be enabled for accounts to be listed in the drop down list of available accounts.

_YAML Example_  
```
pandoraSourceAccount: 'JohnSmith@yahoo.com'
```  


## Manual Configuration Options

These options are configured manually by clicking on the `Show Code Editor` button on the card editor form.

### `customImageUrls`
Collection of custom imageUrl's that can be displayed in various media browser displays.  This allows the user to override the image that is supplied by the media player service, as well as provide imageUrl's for items that do not contain an image. 

- type: array[title: imageurl]
- required: false
- default: none

Some things to keep in mind when adding entries:
- imageUrl titles are CaSe-SeNsItIvE.
- imageUrl titles can contain special characters, but they are removed under the covers for the comparison process.
- you can use "local" references for the imageUrl; any spaces in the filename are replaced with "%20".
- you can use home assistant brands for the imageUrl; "logo.png" reference is replaced with "icon.png".
- the "default" imageUrl title is used to supply an imageUrl for items that do not have an image.
- I would suggest creating a special directory under the HA configuration directory `www` folder for these custom images - e.g. `<configuration directory/www/images/soundtouchplus_card_customimages`.  The images in this location can then be easily referenced using the `/local/images/soundtouchplus_card_customimages/filename.jpg` syntax in the configuration editor.

The value array is comprised of `title:value` sub-items:
- `title` is the media title to match on, or one of the special title values (see below).  Any special characters in the title are removed before comparison.  For example, if the media title is `LiGhT rAiLs *ੈ✩‧₊˚` you would specify `LiGhT rAiLs` for the title value.  

- `imageurl` is the url path to the cover art image.  This can reside in the `config\www\` folder, can be a Home Assistant Brands icon, or a direct url to an image hosted on the web.  For images found in the `/config/www/...`, just use a prefix of `/local/...` (see example below).

_YAML Example_  
Provide custom images for the following media titles:
- "My Private Playlist" - image in the Home Assistant config www folder location (e.g. `/config/www/images/soundtouchplus_card_customimages/my_private_playlist.png`).
- "Daily Mix 1" - uses Home Assistant Brands repository image for SoundTouchPlus (e.g. Bose logo).
- "Daily Mix 2" - uses an external CDN url to the image (e.g. `https://i.scdn.co/image/ab67616d0000b2734bfd0e91bf806bc73d736cfd`).

```
customImageUrls:
  My Private Playlist: /local/images/soundtouchplus_card_customimages/logo_spotify.png
  Daily Mix 1: https://brands.home-assistant.io/soundtouchplus/icon.png
  Daily Mix 2: https://i.scdn.co/image/ab67616d0000b2734bfd0e91bf806bc73d736cfd
```  

The following special `customImageUrls` titles are also available:

- #### `customImageUrls - default`
  Specifies the media browser image to display when no image could be resolved.  This will apply to all sections, including the Player background image if one could not be resolved.  If a default custom image url is not specified, then a blank image is rendered.

  _YAML Example_  
  ```
  customImageUrls:
    default: /local/images/soundtouchplus_card_customimages/default.png
  ```  
  _How it Looks_  
  <img src="images/ui/masonry/medialist_image_default.png?v01_20241025">   

- #### `customImageUrls - playerBackground`
  Specifies the Player section background image to use when the player is powered on.  This will override the entity_picture attribute of the media player; the background image will remain constant, and will not change as track / episodes change.

  _YAML Example_  
  ```
  customImageUrls:
    playerBackground: /local/images/soundtouchplus_card_customimages/playerBackground.jpg
  ```  
  _How it Looks_  
  <img src="images/ui/masonry/player_customimages_background_static.png?v01_20250211">   

- #### `customImageUrls - playerOffBackground`
  Specifies the Player section background image to use when the player is powered off.

  _YAML Example_  
  ```
  customImageUrls:
    playerOffBackground: /local/images/soundtouchplus_card_customimages/playerOffBackground.jpg
  ```  
  _How it Looks_  
  <img src="images/ui/masonry/player_customimages_state_off.png?v01_20250212">   


## Theming Card Configuration Options

Theming options are documented in the [Theme Card Configuration Options](./Themes#card-configuration-options) wiki document.  


## Title Formatter Options

The following keywords can be specified in various title fields, and are replaced with equivalent values from various sources.

- Keywords related to playing media:
  - `{player.name}` media player name (e.g. "LivingRoom Soundbar").
  - `{player.friendly_name}` media player friendly name (e.g. "LivingRoom Soundbar").
  - `{player.media_album_name}` currently playing media content album name (e.g. "It Is Well").
  - `{player.media_artist}` currently playing media content artist (e.g. "Kutless").
  - `{player.media_title}` currently playing media content title (e.g. "What Faith Can Do").
  - `{player.media_track}` currently playing media content track, varies by music service (e.g. "01", "What Faith Can Do", etc).
  - `{player.source}` media player current source name (e.g. "Spotify (youraccount)").
  - `{player.source_noaccount}` media player current source name (e.g. "Spotify").
  - `{player.soundtouchplus_presets_lastupdated}` Date and Time the preset list was last refreshed from the device.
  - `{player.soundtouchplus_recents_lastupdated}` Date and Time the recents list was last refreshed from the device.
  - `{player.soundtouchplus_recents_cache_lastupdated}` Date and Time the recents list cache was last refreshed from the local file system.
  - `{player.state}` media player current state (e.g. "playing", "off", etc).

- Keywords related to general configuration:
  - `{config.pandorasourceaccount}` - Pandora source account named defined in the configuration.

- Keywords related to media list results:
  - `{medialist.lastupdatedon}` Date and Time the media list was last refreshed.
  - `{medialist.itemcount}` Number of items in the media list.
  - `{medialist.filteritemcount}` Number of filtered items in the media list.

For date field replacements, the JavaScript `toLocaleString()` method is used to return the formatted date using the current locale.

_YAML Example_  
Display the specified text along with the formatted date time of when the recently played media list was last updated on the device.  
Renders the following:  `last updated on 5/10/2024, 10:43:20 AM`
```
recentBrowserSubTitle: last updated on {player.soundtouchplus_recents_lastupdated}
```  


## Debug Support
Use the following instructions to enable / disable debugging support.  If you are having problems with the card, the developers may ask you to enable debugging and capture the output.  

All debug messages are written to the browser console.

### Enable Debugging - Chrome
Use the following instructions to turn on debugging support for the card.

- Open the developer tools; press F12 or right-click on the page and select "Inspect".
- Open the console tab; in the developer tools, navigate to the "Console" tab.
- Ensure the `Verbose` option in `All Levels` settings is checked.
- Set the DEBUG environment variable: In the console, type the following command and press ENTER:  
  `localStorage.setItem('debug', 'soundtouchplus-card:*');`
- Refresh the page to see the debug messages appear in the console.

### Disable Debugging - Chrome
Use the following instructions to turn off debugging support for the card.

- Open the developer tools; press F12 or right-click on the page and select "Inspect".
- Open the console tab; in the developer tools, navigate to the "Console" tab.
- Reset the DEBUG environment variable; in the console, type the following command and press ENTER:  
  `localStorage.setItem('debug', '');`
- Refresh the page to ensure no debug messages are logged.
