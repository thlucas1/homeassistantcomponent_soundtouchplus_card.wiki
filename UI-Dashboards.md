The following dashboards are useful to me in my environment, so I thought I would post them here in case anyone else finds them useful.

# Index
* [Masonry Dashboard Configuration](#masonry-dashboard-configuration)
* [Panel Dashboard Configuration](#panel-dashboard-configuration)


## Masonry Dashboard Configuration
This example will configure the card to be used on a masonry dashboard.  This is the configuration I used when putting together the card documentation.

Don't care how it looks?  Jump to the [YAML definition](#masonry-dashboard-configuration-yaml).

### How it Looks
__Player Section__  
<img src="images/ui/masonry/player_track.png?v01_20250211">   
__Player Section - Static Background__  
<img src="images/ui/masonry/player_customimages_background_static.png?v01_20250212">   
__Player Section - State Off Background__  
<img src="images/ui/masonry/player_customimages_state_off.png?v01_20250211">   
__Sources Section__  
<img src="images/ui/masonry/sources.png?v01_20250211">   
__Device Presets Section__  
<img src="images/ui/masonry/device_presets.png?v01_20250211">   
__User Presets Section__  
<img src="images/ui/masonry/userpresets.png?v01_20250211">   
__User Presets Section - Actions__  
<img src="images/ui/masonry/userpresets_actions.png?v01_20250211">   
__Recently Played Section__  
<img src="images/ui/masonry/recents.png?v01_20250211">   
__Pandora Stations Section__  
<img src="images/ui/masonry/pandora_stations.png?v01_20250211">   

### Masonry Dashboard Configuration YAML
Add the following YAML to a masonry dashboard of your choice.  Make the following changes to the yaml:
- change `media_player.YOUR_SOUNDTOUCHPLUS_PLAYER_ENTITY_ID` to your SoundTouchPlus player entity_id (e.g. `media_player.office_speaker`)
- change `media_player.YOUR_PANDORA_USERID` to your Pandora user-id (e.g. `emailaddress@provider.com`)  
- create a `userpresets.json` in the `<configuration folder>/www/soundtouchplus/` folder.  This will contain user-defined presets.  Please refer to the [User Presets File](./Configuration-Options#userpresetsfile) topic _JSON File Example_ for the JSON file content.

```
type: custom:soundtouchplus-card
sections:
  - player
  - sources
  - presets
  - userpresets
  - recents
  - pandorastations
entity: media_player.YOUR_SOUNDTOUCHPLUS_PLAYER_ENTITY_ID
playerHeaderTitle: "{player.source_noaccount}"
playerHeaderArtistTrack: "{player.media_artist} - {player.media_title}"
playerHeaderAlbum: "{player.media_album_name}"
playerHeaderNoMediaPlayingText: "\"{player.name}\" state is \"{player.state}\""
sourceBrowserTitle: >-
  "{player.name}" Sources ({medialist.filteritemcount} items,
  {medialist.lastupdatedon})
sourceBrowserSubTitle: click an item to select source
sourceBrowserItemsPerRow: 1
sourceBrowserItemsHideTitle: false
presetBrowserTitle: >-
  "{player.name}" Presets ({medialist.filteritemcount} items,
  {medialist.lastupdatedon})
presetBrowserSubTitle: click an item to select preset; click-hold to store preset
presetBrowserItemsPerRow: 3
presetBrowserItemsHideTitle: false
presetBrowserItemsHideSource: false
recentBrowserTitle: Recently Played ({medialist.filteritemcount} items, {medialist.lastupdatedon})
recentBrowserSubTitle: click an item to play the content
recentBrowserItemsPerRow: 4
recentBrowserItemsHideTitle: false
recentBrowserItemsHideSource: false
pandoraBrowserTitle: >-
  Pandora Stations ({medialist.filteritemcount} items,
  {medialist.lastupdatedon})
pandoraBrowserSubTitle: click an item to play the content
pandoraBrowserItemsPerRow: 4
pandoraBrowserItemsHideTitle: false
pandoraSourceAccount: YOUR_PANDORA_USERID
customImageUrls:
  default: /local/images/soundtouchplus_card_customimages/default.png
  x_playerBackground: /local/images/soundtouchplus_card_customimages/playerBackground.jpg
  x_playerOffBackground: /local/images/soundtouchplus_card_customimages/playerOffBackground.png
userPresetBrowserTitle: User Presets ({medialist.filteritemcount} items, {medialist.lastupdatedon})
userPresetBrowserSubTitle: click an item to play content; click-hold for actions
userPresetBrowserItemsPerRow: 4
userPresetBrowserItemsHideTitle: false
userPresetBrowserItemsHideSource: false
userPresetsFile: /local/soundtouchplus/userpresets.json
userPresets:
  - ContentItem:
      Name: K-Love Radio
      ContainerArt: >-
        http://cdn-profiles.tunein.com/s33828/images/logog.png?t=637986894890000000
      Location: /v1/playback/station/s33828
      Source: TUNEIN
      TypeValue: stationurl
```

## Panel Dashboard Configuration
This example will configure the card to be used on a panel dashboard.  It will utilize 100% of the space on the dashboard. 

Don't care how it looks?  Jump to the [YAML definition](#panel-dashboard-configuration-yaml).

### How it Looks
__Player Section - Track content__  
<img src="images/ui/panel/player_track.png?v01_20241024">   
__Player Section - Podcast Show content__  
<img src="images/ui/panel/player_show.png?v01_20241024">   
__Album Favorites Section__  
<img src="images/ui/panel/album_favorites.png?v01_20241024">   
__Album Favorites Section - Actions__  
<img src="images/ui/panel/album_favorites_actions.png?v01_20241024">   
__Search Media Section - Albums__  
<img src="images/ui/panel/search_albums.png?v01_20241024">   
__Search Media Section - Album Actions__  
<img src="images/ui/panel/search_albums_actions.png?v01_20241024">   

### Panel Dashboard Configuration YAML
Add the following YAML to a panel dashboard of your choice.  Make the following changes to the yaml:
- change `media_player.YOUR_SOUNDTOUCHPLUS_PLAYER_ENTITY_ID` to your SoundTouchPlus player entity_id (e.g. `media_player.office_speaker`)  
- change `media_player.YOUR_PANDORA_USERID` to your Pandora user-id (e.g. `emailaddress@provider.com`)  
- create a `userpresets.json` in the `<configuration folder>/www/soundtouchplus/` folder.  This will contain user-defined presets.  Please refer to the [User Presets File](./Configuration-Options#userpresetsfile) topic _JSON File Example_ for the JSON file content.

```
type: custom:soundtouchplus-card
sections:
  - player
  - sources
  - presets
  - userpresets
  - recents
  - pandorastations
entity: media_player.YOUR_SOUNDTOUCHPLUS_PLAYER_ENTITY_ID
width: fill
height: fill
mediaBrowserSectionTitleFontSize: 1.5rem
mediaBrowserSectionSubTitleFontSize: 1.2rem
mediaBrowserItemsTitleFontSize: 1.5rem
mediaBrowserItemsSubTitleFontSize: 1.2rem
playerHeaderTitle: "{player.source_noaccount}"
playerHeaderArtistTrack: "{player.media_artist} - {player.media_title}"
playerHeaderAlbum: "{player.media_album_name}"
playerHeaderNoMediaPlayingText: "\"{player.name}\" state is \"{player.state}\""
playerControlsIconSize: 3.5rem
playerHeaderTitle1FontSize: 1.5rem
playerHeaderTitle2FontSize: 1.5rem
playerHeaderTitle3FontSize: 1.5rem
sourceBrowserTitle: >-
  "{player.name}" Sources ({medialist.filteritemcount} items,
  {medialist.lastupdatedon})
sourceBrowserSubTitle: click an item to select source
sourceBrowserItemsPerRow: 5
sourceBrowserItemsHideTitle: false
presetBrowserTitle: >-
  "{player.name}" Presets ({medialist.filteritemcount} items,
  {medialist.lastupdatedon})
presetBrowserSubTitle: click an item to select preset; click-hold to store preset
presetBrowserItemsPerRow: 6
presetBrowserItemsHideTitle: false
presetBrowserItemsHideSource: false
recentBrowserTitle: Recently Played ({medialist.filteritemcount} items, {medialist.lastupdatedon})
recentBrowserSubTitle: click an item to play the content
recentBrowserItemsPerRow: 8
recentBrowserItemsHideTitle: false
recentBrowserItemsHideSource: false
pandoraBrowserTitle: >-
  Pandora Stations ({medialist.filteritemcount} items,
  {medialist.lastupdatedon})
pandoraBrowserSubTitle: click an item to play the content
pandoraBrowserItemsPerRow: 8
pandoraBrowserItemsHideTitle: false
pandoraSourceAccount: YOUR_PANDORA_USERID
customImageUrls:
  default: /local/images/soundtouchplus_card_customimages/default.png
  x_playerBackground: /local/images/soundtouchplus_card_customimages/playerBackground.jpg
  x_playerOffBackground: /local/images/soundtouchplus_card_customimages/playerOffBackground.png
userPresetBrowserTitle: User Presets ({medialist.filteritemcount} items, {medialist.lastupdatedon})
userPresetBrowserSubTitle: click an item to play content; click-hold for actions
userPresetBrowserItemsPerRow: 8
userPresetBrowserItemsHideTitle: false
userPresetBrowserItemsHideSource: false
userPresetsFile: /local/soundtouchplus/userpresets.json
userPresets:
  - ContentItem:
      Name: K-Love Radio
      ContainerArt: >-
        http://cdn-profiles.tunein.com/s33828/images/logog.png?t=637986894890000000
      Location: /v1/playback/station/s33828
      Source: TUNEIN
      TypeValue: stationurl
```