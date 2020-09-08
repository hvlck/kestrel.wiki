# Background

Background tasks aren't enabled by default.

The "Runs," value specifies when a background task is injected into the page. The [Terminology](https://github.com/EthanJustice/kestrel/wiki/Terminology#runs) page provides definitions for these values.

These tasks may slow down performance. Keep this in mind when choosing which tasks to enable.

## Page Loader

Runs: immediately

| Setting | Description |
| ------- | ----------- |
| Colour | Sets the colour of the loading bar; takes a [HEX](https://en.wikipedia.org/wiki/Web_colors) colour code |
| Height | Sets the height of the loader bar, in pixels |
| Persist |If enabled, the loader bar will not go away once the page is fully loaded |

Enables a loading bar at the top of each page, representing the loading status of the page. The colour can be customized in the Loading Bar Colour section of the Settings page.

## Minimap

Runs at: completed

| Setting | Description |
| ------- | ----------- |
| Colour | Sets the minimap's primary colour; takes a [HEX](https://en.wikipedia.org/wiki/Web_colors) colour code |

See the [Toggle Minimap](#toggle-minimap) command.

## Open all links in the same tab

Runs at: loading

See the [Open all links in the current tab](#links-in-same-tab) command.

## Caveats

Kestrel has documented issues that do not work for a reason. These are listed below, in no particular order.

+ Holding down the activation/hide command keys will rapidly flash content - we've left it up to the user to not do this, in order to reduce the footprint of the code
+ Kestrel doesn't work on privileged pages like the default FireFox homepage or other extension pages - this is to reduce the level of permissions Kestrel requires
