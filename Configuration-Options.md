Most of the configuration of the card can be done via the Card Editor UI, though there are a few options that must be configured manually.  The options documented below will indicate how they can be edited (manual or UI); assume UI editing is available unless otherwise specified.

There are a few assumptions to be made when perusing this document:
- You should be familiar with how to edit (and possibly create) an HA dashboard.
- You should be familiar with how to add a new card using the UI card-picker, or how to configure a dashboard card manually via YAML.
- The [SoundTouchPlus integration](https://github.com/thlucas1/homeassistantcomponent_soundtouchplus/wiki) is installed, configured, and up to date.

Use the following index to get to where you want to be:
* [General Options](#general-options)
  * [`title` Title Text](#title-title-text)
  * [`entity_id` Media Player Entity Id](#entity_id-entity-id)
  * [`height` Card Height](#height-card-height)
  * [`sections` Card Sections](#sections-card-sections)
  * [`width` Card Width](#width-card-width)
* [Preset Options]()
* [Recently Played Options]()
* [Pandora Options]()
* [Manual Configuration Options]()
* [Media Player Override Parameters](#media-player-override-parameters)

## General Options

These options control the overall look and feel of the card.

Options are documented in YAML keyword alphabetical order.

### `entity_id` Media Player Entity Id
SoundTouchPlus media player entity id that will be used to retrieve data from the SoundTouch device.  

- type: string
- required: true
- default: none

This must be a SoundTouchPlus integration media player, as it knows how to communicate with the SoundTouch device (other media players do not).

_YAML Example_  
```
entity: media_player.bose_st10_1
```  

### `height` Card Height
Height of the card, as expressed in 'rem' units.  

- type: number | string
- required: false
- default: 35.15

The numeric (rem units) format is good for Masonry dashboard types, where the card must be positioned alongside other cards in the space.

A value of "fill" can also be used (requires manual editing) to utilize 100% of the available vertical space.  This is good for Panel dashboard types, where you want the whole space filled up with the card contents.

_YAML Example_  
Renders the card with a height of 40.5rem units.
```
height: 40.5
```  
Renders the card with a height of 100%.
```
height: fill
```  

### `sections` Card Sections
An array of strings that control which sections of the card will be visible.  

- type: string array
- required: false
- default: `[presets, recents]`

The following values are allowed:
- `presets` Presets section will be displayed.
- `recents` Recently Played section will be displayed.
- `pandorastations` Pandora Stations section will be displayed.

_YAML Example - All Sections_  
This will enable the Presets, Recently Played, and Pandora Station sections of the card.
```
sections:
  - presets
  - recents
  - pandorastations
```  

_YAML Example - Pandora Stations Section_  
This will enable only the Pandora Station section of the card.
```
sections:
  - pandorastations
```  

### `title` Title Text
Title that is displayed at the top of the card, above the section area.  

- type: string
- required: false
- default: none

This value supports MediaPlayer override parameters.

_YAML Example_  
Display the specified text along with the name of the media player.  
Renders the following:  `SoundTouch Card "Bose-ST10-1"`
```
title: SoundTouch Card "{player.name}"
```  

### `width` Card Width
Width of the card, as expressed in 'rem' units.  

- type: number | string
- required: false
- default: 35.15

The numeric (rem units) format is good for Masonry dashboard types, where the card must be positioned alongside other cards in the space.

A value of "fill" can also be used (requires manual editing) to utilize 100% of the available horizontal space.  This is good for Panel dashboard types, where you want the whole space filled up with the card contents.

_YAML Example_  
Renders the card with a width of 40.5rem units.
```
width: 40.5
```  
Renders the card with a width of 100%.
```
width: fill
```  




## Media Player Override Parameters

These options control the overall look and feel of the card.


