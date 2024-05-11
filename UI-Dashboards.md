The following dashboards are useful to me in my environment, so I thought I would post them here in case anyone else finds them useful.

Check out the [Configuration Options page](https://github.com/thlucas1/homeassistantcomponent_soundtouchplus_card/wiki/Configuration-Options) for details on how to modify the look and feel of the card.


# Index
* [Panel Configurations](#panel-configurations)


## Panel Configurations
The following cards are configured using the dashboard `Panel (1 card)` view type.

### Pandora Panel Card
Displays your Pandora Stations in a full-width panel.

### How it Looks
<img src="images/UIDashboards/panel_pandora.png?v01_20240317">   

### Card Definition YAML
Add the following YAML to a dashboard of your choice who;s view type is set to `Panel (1 card)`.  

You will need to make the following changes to the YAML:
- change `media_player.YOUR_SOUNDTOUCHPLUS_PLAYER_ENTITY_ID` to your SoundTouchPlus player entity_id (e.g. `media_player.livingroom_soundbar`)
- change `YOUR_PANDORA_USERNAME` to your SoundTouch Pandora source account name (e.g. `mypandorausername@yahoo.com`)

```
type: custom:soundtouchplus-card
entity: media_player.YOUR_SOUNDTOUCHPLUS_PLAYER_ENTITY_ID
sections:
  - pandorastations
title: My Pandora Stations
width: fill
height: fill
pandoraBrowserSubTitle: >-
  refreshed on {lastupdatedon} from device "{player.name}" using
  "{config.pandorasourceaccount}" account
pandoraBrowserItemsPerRow: 9
pandoraBrowserItemsHideTitle: false
pandoraSourceAccount: YOUR_PANDORA_USERNAME
customImageUrls:
  default: /local/images/soundtouchplus_card_customimages/default.png
```



