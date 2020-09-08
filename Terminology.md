# Terminology

This page lists all terminology used by Kestrel.

+ `Aliases` - these are similar names to a certain command, and do the same thing; they are provided for convenience
+ `Background Tasks` - automated features that are automatically injected into every<sup>[1](#footnotes)</sup> page.
+ `Commands` - these are activated through the command palette, and are only executed on the currently open tab.
+ `Command Palette` - Kestrel's primary interface, a searchable and interactive list of commands
+ `Page information` - this is the icon that is contained within the URL bar, which shows information about the page currently opened

## Runs

The `runs` value specifies when a `background task` is injected into the page (developers, this corresponds to the [RunAt](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/API/extensionTypes/RunAt) value).

`runs` can have three values:

+ `immediately` - when the page starts loading (`document_start`)
+ `loading` - when the page has finished loading almost everything but images and some other assets (`document_end`)
+ `completed` - when the page has finished loading everything (`document_idle`)

## Footnotes
1 - Not every, but a fair amount.  See Kestrel's host permissions for more.