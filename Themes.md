Theme variables control the overall look and feel of the card.  You can easily change text colors, font sizes, media control button sizes, etc using these variables.

Themes can be applied to the card in the following ways:
* [Card Configuration Options](#card-configuration-options)
* [Theme File Variables](#theme-file-variables)


## Card Configuration Options
Theming can be applied using card configuration options.  Any theme changes applied using this method are for the specific card instance where they are applied - they will not affect other card instances.  You can also use [Theme File Variables](#theme-file-variables) to apply themes to ALL card instances if you wish.

There is no card configuration editor UI to set theme options due to the large number of options; they must be manually defined in the card configuration editor via the `Show Code Editor` button.

Use the [Theme Variables Index](#theme-variables-index) below to find the section that you want to style.  The index documents both the theme file variable name and the card configuration option name. 

For example if you wanted to change the text color to `red` in the each of the media browser sections, add the following card configuration option value via the card configuration editor (using `Show Code Editor`):
```
mediaBrowserItemsColor: red
```
_How it Looks_
  <img src="images/config/editor_theme_options.png?v01_20250211">   


## Theme File Variables
Theming can be applied using Home Assistant theme file variables.  Any theme changes applied using this method apply to ALL card instances.  You can also use [Card Configuration Options](#card-configuration-options) to apply themes to individual card instances if you wish.

Use the [Theme Variables Index](#theme-variables-index) below to find the section that you want to style.  The index documents both the theme file variable name and the card configuration option name.  

Use the [Theme Files Index](#theme-files-index) below to find popular Home Assistant theme files that can be updated.

For example if you wanted to change the text color to `red` in the each of the media browser sections for both light and dark mode, add the following options to your selected theme file:
```

  modes:
    light:
      # -------------------------------------------------------------------------------
      # SoundTouchPlus Card theme customizations (light).
      # -------------------------------------------------------------------------------
      # Media Browser Sections:
      stpc-media-browser-items-color: red
#
    dark:
      # -------------------------------------------------------------------------------
      # SoundTouchPlus Card theme customizations (dark).
      # -------------------------------------------------------------------------------
      # Media Browser Sections:
      stpc-media-browser-items-color: red
```


## Theme Variables Index

Use the following index to locate the specific card section you would like to theme:

* [Card (in general)](#theme-variables---card-in-general)  
* [Card Footer Area](#theme-variables---card-footer-area)  
* [Media Browser Sections](#theme-variables---media-browser-sections)  
* [Player Section](#theme-variables---player-section)  

### Theme Variables - Card (in general)

| Config Option | Theme File Variable | Description  
| :------------ | :------------------ | :----------  
| `cardWaitProgressSliderColor` | `stpc-card-wait-progress-slider-color` | Color of the card area wait progress indicator (default `#2196F3`). |
| `cardContentSectionMargin` | `stpc-card-content-margin` | Card content section margin value (default `0.0rem`). |

### Theme Variables - Card Footer Area

| Config Option | Theme File Variable | Description  
| :------------ | :------------------ | :----------  
| `footerBackgroundColor` | `stpc-footer-background-color` | Card footer area background color; default value is vibrant color, which is set based upon cover art colors. |
| `footerBackgroundImage` | `stpc-footer-background-image` | Card footer area background image; default value is a gradient, which provides good contrast. |
| `footerIconSize` | `stpc-footer-icon-size` | Size of the card footer area icons (default `1.75rem`) |
| `footerIconColor` | `stpc-footer-icon-color` | Card footer area icons color (default `inherit`) |
| `footerIconColorSelected` | `stpc-footer-icon-color-selected` | Card footer area selected icon color (default `--dark-primary-color`) |

### Theme Variables - Media Browser Sections

| Config Option | Theme File Variable | Description |
| :------------ | :------------------ | :---------- |
| `mediaBrowserSectionTitleFontSize` | `stpc-media-browser-section-title-font-size`| Media browser section title text font-size (default `1.0rem`).|
| `mediaBrowserSectionSubTitleFontSize` | `stpc-media-browser-section-subtitle-font-size` | Media browser section sub-title text font-size (default `0.85rem`).|
| `mediaBrowserItemsSvgIconColor` | `stpc-media-browser-items-svgicon-color`| Media browser svg icon items color (default `#ffffff`).|
| `mediaBrowserItemsColor` | `stpc-media-browser-items-color`| Media browser items title and sub-title text colors (default `#ffffff`).|
| `mediaBrowserItemsListColor` | `stpc-media-browser-items-list-color`| Media browser items title and sub-title text colors when list is configured for non-icon format (default `#2196F3`).|
| `mediaBrowserItemsTitleFontSize` | `stpc-media-browser-items-title-font-size` | Media browser items title text font-size (default `0.8rem`).|
| `mediaBrowserItemsSubTitleFontSize` | `stpc-media-browser-items-subtitle-font-size`| Media browser items sub-title text font-size (default `0.8rem`).|

### Theme Variables - Player Section

| Config Option | Theme File Variable | Description |
| :------------ | :------------------ | :---------- |
| [`customImageUrls: playerOffBackground`](./Configuration-Options#customimageurls---playeroffbackground) | `stpc-player-background-image-off` | Background image to use for the player section when the player state is off; default value is none.|
| [`customImageUrls: playerIdleBackground`](./Configuration-Options#customimageurls---playeridlebackground) | `stpc-player-background-image-idle` | Background image to use for the player section when the player state is idle; default value is none.|
| [`customImageUrls: playerBackground`](./Configuration-Options#customimageurls---playerbackground) | `stpc-player-background-image` | Background image to use for the player section when the player state is playing; default value is to use currently playing content cover art.|
| `playerBackgroundImageSize` | `stpc-player-background-size` | Size of the player background image; default value is `100% 100%`.  Other possible values: `contain`, `cover`. |
| `playerControlsBackgroundColor` | `stpc-player-controls-bg-color` | Gradient color of the player media controls background (default `#0000bb`). |
| `playerControlsColor` | `stpc-player-controls-color` | Color of the player media control labels (default `#ffffff`). |
| `playerControlsIconColor` | `stpc-player-controls-icon-color` | Color of the player media control icons (default `#ffffff`). |
| `playerControlsIconSize` | `stpc-player-controls-icon-size` | Size of the player media control icons (default `2.0rem`). |
| `playerControlsIconJustifyContent` | `stpc-player-controls-icon-justify-content` | Justify content value of the player media control icons (default is 'center').  Examples: left, center, right, space-around, space-between, space-evenly, etc. |
| `playerControlsIconToggleColor` | `stpc-player-controls-icon-toggle-color` | Color of the player media control icons when they are toggled (default `#2196F3`). |
| `playerHeaderBackgroundColor` | `stpc-player-header-bg-color` | Gradient color of the player header background (default `#0000bb`). |
| `playerHeaderTitle1Color` | `stpc-player-header-title1-color` | Player header title 1 text color (default `#ffffff`). |
| `playerHeaderTitle1FontSize` | `stpc-player-header-title1-font-size` | Player header title 1 text font-size (default `1.0rem`). |
| `playerHeaderTitle2Color` | `stpc-player-header-title2-color` | Player header title 2 text color (default `#ffffff`). |
| `playerHeaderTitle2FontSize` | `stpc-player-header-title2-font-size` | Player header title 2 text font-size (default `1.15rem`). |
| `playerHeaderTitle3Color` | `stpc-player-header-title3-color` | Player header title 3 text color (default `#ffffff`). |
| `playerHeaderTitle3FontSize` | `stpc-player-header-title3-font-size` | Player header title 3 text font-size (default `1.0rem`). |
| `playerMinimizedTitleColor` | `stpc-player-minimized-title-color` | Player minimized title text color (default `#ffffff`). |
| `playerMinimizedTitleFontSize` | `stpc-player-minimized-title-font-size` | Player minimized title text font-size (default `1.0rem`). |
| `playerProgressLabelColor` | `stpc-player-progress-label-color` | Color of the player progress text labels (default `#ffffff`). |
| `playerProgressLabelFontSize` | `stpc-player-progress-label-font-size` | Font size of the player progress text labels (default `x-small`). |
| `playerProgressLabelPaddingLR` | `stpc-player-progress-label-padding-lr` | Horizontal padding value of the player progress text labels (default is `0rem`). |
| `playerProgressSliderColor` | `stpc-player-progress-slider-color` | Color of the player progress slider bar (default `#2196F3`). |
| `playerVolumeLabelColor` | `stpc-player-volume-label-color` | Color of the player volume text labels (default `#ffffff`). |
| `playerVolumeLabelFontSize` | `stpc-player-volume-label-font-size` | Font size of the player volume text labels (default `x-small`). |
| `playerVolumeSliderColor` | `stpc-player-volume-slider-color` | Color of the player volume slider bar (default `#2196F3`). |
| `playerVolumeSliderThickness` | `stpc-player-volume-slider-thickness` | Thickness of the player volume slider bar (default `1rem`). |


## Theme Files Index
The following are provided for popular user-defined themes.  Just add the contents to the appropriate theme file in the Home Assistant confguration `themes` folder.

- [macOS](#theme-file---macos)

### Theme File - macOS
```
# Theme based on the macOS light and dark mode UI
# Creator: Juan - @juanmtech
# Website: https://www.juanmtech.com
# YouTube Channel: https://youtube.com/juanmtech

  modes:
    light:
      # -------------------------------------------------------------------------------
      # SoundTouchPlus Card theme customizations (light).
      # -------------------------------------------------------------------------------
      # Card Footer:
      # comment out footer-background values to use vibrant auto-generated background color for player section:
      #stpc-footer-background-color: var(--card-background-color)
      #stpc-footer-background-image: var(--card-background-color)
      stpc-footer-icon-color: inherit
      stpc-footer-icon-color-selected: rgb(33, 150, 243)
      stpc-footer-icon-size: 1.75rem
      # Media Browser Items:
      stpc-media-browser-section-title-font-size: 1.0rem
      stpc-media-browser-section-subtitle-font-size: 0.85rem
      stpc-media-browser-items-svgicon-color: rgb(33, 150, 243)
      stpc-media-browser-items-color: var(--primary-text-color)
      stpc-media-browser-items-title-font-size: 1.0rem
      stpc-media-browser-items-subtitle-font-size: 0.8rem
      # Player Section:
      #stpc-player-background-image-off: url(/local/soundtouchplus/customimages/playerOffIdleBackground07.png)
      #stpc-player-background-image-idle: url(/local/soundtouchplus/customimages/playerOffIdleBackground08.png)
      #stpc-player-background-image: url(/local/soundtouchplus/customimages/playerOffIdleBackground09.png)
      #stpc-player-background-size: contain
      stpc-player-header-title1-color: white
      stpc-player-header-title1-font-size: 1.0rem
      stpc-player-header-title2-color: white
      stpc-player-header-title2-font-size: 1.2rem
      stpc-player-header-title3-color: white
      stpc-player-header-title3-font-size: 1.0rem
      stpc-player-controls-color: white
      stpc-player-controls-icon-color: white
      stpc-player-controls-icon-toggle-color: rgb(33, 150, 243)
#
    dark:
      # -------------------------------------------------------------------------------
      # SoundTouchPlus Card theme customizations (dark).
      # -------------------------------------------------------------------------------
      # Card Footer:
      # comment out footer-background values to use vibrant auto-generated background color for player section:
      #stpc-footer-background-color: var(--card-background-color)
      #stpc-footer-background-image: var(--card-background-color)
      stpc-footer-icon-color: inherit
      stpc-footer-icon-color-selected: rgb(33, 150, 243)
      stpc-footer-icon-size: 1.75rem
      # Media Browser Items:
      stpc-media-browser-section-title-font-size: 1.0rem
      stpc-media-browser-section-subtitle-font-size: 0.85rem
      stpc-media-browser-items-svgicon-color: rgb(33, 150, 243)
      stpc-media-browser-items-color: var(--primary-text-color)
      stpc-media-browser-items-title-font-size: 1.0rem
      stpc-media-browser-items-subtitle-font-size: 0.8rem
      # Player Section:
      #stpc-player-background-image-off: url(/local/soundtouchplus/customimages/playerOffIdleBackground04.png)
      #stpc-player-background-image-idle: url(/local/soundtouchplus/customimages/playerOffIdleBackground05.png)
      #stpc-player-background-image: url(/local/soundtouchplus/customimages/playerOffIdleBackground06.png)
      #stpc-player-background-size: contain
      stpc-player-header-title1-color: white
      stpc-player-header-title1-font-size: 1.0rem
      stpc-player-header-title2-color: white
      stpc-player-header-title2-font-size: 1.2rem
      stpc-player-header-title3-color: white
      stpc-player-header-title3-font-size: 1.0rem
      stpc-player-controls-color: white
      stpc-player-controls-icon-color: white
      stpc-player-controls-icon-toggle-color: rgb(33, 150, 243)
```
