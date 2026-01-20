## Requirements
The following requirements must be met prior to installing the SoundTouchPlus Card.

* [SoundTouchPlus integration](https://github.com/thlucas1/homeassistantcomponent_soundtouchplus/wiki) must be installed and configured.
* Home Assistant 2024.10+ release. 


## Limitations
The following limitations are imposed if you choose to install the SoundTouchPlus Card.

* Some SoundTouch device models support more features than others.  Please check the [SoundTouch Model Notes](https://github.com/thlucas1/homeassistantcomponent_soundtouchplus/wiki/SoundTouch-Model-Notes) reference for more information on limitations for your SoundTouch model.


## How To Install
The easiest way to install the card is via the Home Assistant Community Store (or HACS for short).  Check out the [HACS Install Documentation](https://hacs.xyz/docs/use/) page for more information on how to install HACS in your Home Assistant environment.

Don't have HACS, or do not want to use HACS?  No problem!  You can also install the card manually by copying files from the GitHub project.

* [HACS Installation](#hacs-installation-instructions)
* [Manual Installation](#manual-installation)

Both installation types are covered below.


## HACS Installation (recommended)

It's recommended that you utilize the local HA instance URL (e.g. `http://homeassistant.local:8123`) when installing via HACS, as some public URL access providers (Cloudfare, etc) block access to the GitHub repository site by default unless properly configured.  It is also recommended that you use a desktop browser (not a mobile / tablet device) for the install process.

Use the following link to open (and add) the custom repository in HACS:  

[![Open your Home Assistant instance and open a repository inside the Home Assistant Community Store.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=thlucas1&repository=homeassistantcomponent_soundtouchplus_card&category=Plugin)

If the above does not work for you, then use the following steps to add the custom repository manually.
- On your Home Assistant sidebar menu, go to HACS > Frontend
- Click on the 3-dot overflow menu in the upper right, and select `custom repositories` item.
- Copy / paste `https://github.com/thlucas1/homeassistantcomponent_soundtouchplus_card` in the Repository textbox and select `Dashboard` for the category entry.
- Click on `Add` to add the custom repository.
- You can then click on the `SoundTouchPlus Card` repository entry (you may need to filter your list first to find the new entry).

Note at this point you have only added the repository to the HACS Repository List.  Now it's time to actually download the contents of the repository itself.  You should now be displaying the repository details, which will also display a `Download` button (lower right corner) that can be used to download the repository contents.  

- Click on `download` to start the download. It will install the card to your `/config/www/community/homeassistantcomponent_soundtouchplus_card` directory.
- Refer to the [Card Picker](./Configuration-Options#card-picker) wiki topic for how to add the card to an HA dashboard.


## Manual Installation
- Using the tool of choice open the directory (folder) for your HA configuration (where you find `configuration.yaml`).
- If you do not have a `www` directory (folder) structure there, you need to create it.
- From your browser of choice, open the [Github Repository Releases](https://github.com/thlucas1/homeassistantcomponent_soundtouchplus_card/releases) page and download the `soundtouchplus-card.js` file from the latest card release to the `www` folder.
- From the HA web UI, browse to the [Resources](http://homeassistant.local:8123/config/lovelace/resources) definition page. 
- click on the "Add Resouce" button to add a new resource (or modify the existing resource entry if you already installed manually).  Enter the following for the resource definition:
    - URL parameter = `/local/soundtouchplus-card.js?v1.0.12` (change version number to match what was downloaded)
    - Resource Type = `Javascript Module`
    - click "Create" to create the resource.
- Refresh your browser to reload any cached resources.
- Refer to the [Card Picker](./Configuration-Options#card-picker) wiki topic for how to add the card to an HA dashboard.
