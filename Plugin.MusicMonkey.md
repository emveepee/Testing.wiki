<div id="outer-wrap">

<div id="wrapper">

<div id="inner-wrap">

<div id="logo">

</div>

<div id="header-links">

<div class="navbar navbar-inverse navbar-fixed-top" role="navigation">

<div class="container">

<div class="navbar-header">

[NextPVR](http://nextpvr.com)

</div>

<div class="collapse navbar-collapse">

  - [Forums](http://forums.nextpvr.com/)
  - [Wiki](/)
  - [Download](http://forums.nextpvr.com/showthread.php?57587-3-6-6-available-\(5th-Dec\))
  - [About](http://nextpvr.com/about.html)
  - [Donate](http://nextpvr.com/donate.html)
  - [Contact](http://nextpvr.com/contact.php)

</div>

</div>

</div>

</div>

<div id="menu">

</div>

<div id="main">

<div id="container">

<div id="ad_global_below_navbar">

|  |
|  |
|  |

</div>

<div id="alt-donate">

# Music Monkey

<div id="alt-donate-float">

Please support ![NextPVR](pub/skins/npvr/images/logo_small_dark.png
"NextPVR") [![Please support
NextPVR](pub/skins/npvr/images/donate_small.png
"Please support NextPVR")](http://www.nextpvr.com/donate/ "Please support NextPVR")

</div>

</div>

<div id="content" class="wiki-page" role="main">

<div id="wikitext">

<div>

[![](Plugin.MusicMonkey?action=download&upname=mm_nowplay.jpg)](Plugin.MusicMonkey?action=imagelink&i=mm_nowplay.jpg)

</div>

This plugin allows you to browse and play back your local music
collection using [MediaMonkey](http://www.mediamonkey.com) software in
the background.

<div class="vspace">

</div>

## Downloading and Installing

The latest version of the MusicMonkey plugin is v1.1.

[Download:MusicMonkey.zip](Plugin.MusicMonkey?action=downloadman&upname=MusicMonkey.zip)
(747 downloads)

<div class="vspace">

</div>

## Requirements

A PC with MediaMonkey 4.0 and .NET Framework 3.5 is required.
MediaMonkey is used for the actual playback so hardware "extenders" are
not supported.

<div class="vspace">

</div>

## Configuration

1.  Make sure MediaMonkey 4.0 is installed and running properly.
2.  Unzip the downloaded file to your [NextPVR data
    directory](QuickStart.InstalledParts).
3.  Start NPVR, right-click, and select 'Settings'.
4.  Choose 'Plugins' on the left and enable/check 'MusicMonkey' in the
    list.
5.  Choose Ok, restart NPVR, and choose MusicMonkey in the main menu.
6.  The MediaMonkey application should start up and then you can browse
    and select music to play inside NPVR.

<div class="vspace">

</div>

## Using the Plugin

### Control

  - CTRL+B (Blue): toggles between the Browse, Now Playing, and
    ScreenSaver screens
  - PLAY (Ctrl+P): shows playback popup for current item when browsing
  - ESCAPE/BACK: Goes up one level when browsing
  - CTRL+Y (Yellow): shows letters popup to jump to when browsing
    "Fields"
  - F9: Goes directly to the "root" level when browsing

<div class="vspace">

</div>

### Library Items

There are 2 kinds of Library Items that can be displayed at the "root"
level when browsing: 1) Playlists or 2) Fields. Playlists can be either
the root level or one of the top level playlist "groups". Fields can be
a list of different database fields with nested grouping/filtering. The
example below will add a root library item that will first display all
years for your tracks and when you select a year it will show all albums
from that year.

<div>

[![](Plugin.MusicMonkey?action=download&upname=mm_settings.jpg)](Plugin.MusicMonkey?action=imagelink&i=mm_settings.jpg)

</div>

**Field List or Playlist**: This property can be a list of fields
separated by a ; that allows for nested grouping/filtering. See
<http://www.mediamonkey.com/wiki/index.php/Songs_table> for available
fields. It can also be the root playlists ('/') or a top-level playlist
group/folder (e.g. '/MyGroup').

**v1.1 Pandora stations and Internet Radio favorites (launched in
default external browser)**: You can now add your Pandora stations feed
as a library/menu item. Format (put in 'Field List or Playlist'
property): *\_Pandora FEEDS\_URL* where *FEEDS\_URL* is the URL obtained
from the "A Listener's stations" section from the [Pandora feeds
webpage](http://www.pandora.com/feeds). You can also add internet radio
favorites as a library/menu item. Format: *\_Favs FOLDER* where *FOLDER*
is a folder containing Internet Explorer favorites (.url) files.

<div class="vspace">

</div>

### ScreenSaver

You can select a different screensaver for the plugin to use in the
settings. Two are included with different font sizes. You can create
your own by creating a similar skin file with a name that begins with
'SS\_'. The content shifts around the screen by default but can be
disabled by setting the 'Shift Frequency' to 0.

<div class="vspace">

</div>

### Optional MediaMonkey Configuration

You may want to make some of the following settings in MediaMonkey to
have a better experience:

  - Disable splash screen: Tools | Options | General \> Uncheck 'Show
    splash screen at startup'
  - Startup in "Micro" mode: Put MediaMonkey in Micro Mode before you
    close it and when it starts up from NPVR you won't see the whole
    application window flash in front of NPVR.
  - Disable media playback hotkeys: Tools | Options | General | Hotkeys
    \> Uncheck 'Global' for most of the Playback hotkeys or you will get
    actions performed twice when controlling from NPVR.
  - Disable file re-association: Tools | Options | General | OS
    Integration \> Uncheck 'Re-associate File Types on startup' to avoid
    occasional UAC dialogs for 'COM Elevator' popping up behind NPVR and
    making it look frozen.
  - Add the same file to a playlist twice and respond to the duplicate
    dialog and set it to not show again or it might pop up over NPVR
    forcing you to respond with a mouse.

<div class="vspace">

</div>

## Screenshots

### Browsing Fields and Jump To Letter Popup

<div>

[![](Plugin.MusicMonkey?action=download&upname=mm_fields.jpg)](Plugin.MusicMonkey?action=imagelink&i=mm_fields.jpg)

</div>

<div class="vspace">

</div>

### Browsing Playlists and Playback Popup

<div>

[![](Plugin.MusicMonkey?action=download&upname=mm_playlists.jpg)](Plugin.MusicMonkey?action=imagelink&i=mm_playlists.jpg)

</div>

<div class="vspace">

</div>

### Now Playing list

<div>

[![](Plugin.MusicMonkey?action=download&upname=mm_nowplay.jpg)](Plugin.MusicMonkey?action=imagelink&i=mm_nowplay.jpg)

</div>

<div class="vspace">

</div>

### (Moving) Screensaver

<div>

[![](Plugin.MusicMonkey?action=download&upname=mm_screensaver.jpg)](Plugin.MusicMonkey?action=imagelink&i=mm_screensaver.jpg)

</div>

<div class="vspace">

</div>

## Support

This plugin is discussed in the [MusicMonkey thread in the Add-ons
support forum.](http://forums.gbpvr.com/showthread.php?51228)

<div class="vspace">

</div>

## Un-installation

Delete the *\\Plugins\\MusicMonkey*, *\\Skin\\Default\\MusicMonkey*, and
*\\Thumbs\\MM* directories and the
*Plugins\\Common\\Interop.SongsDB.dll* file found under your [NextPVR
data directory](QuickStart.InstalledParts).

<div class="vspace">

</div>

## Author(s)

Developed by [cncb](Plugin.Cncb?action=edit).

<div class="vspace">

</div>

## History

v1.1 (10 August 2012)

  - Can add tracks to existing playlists and create new playlists
  - Shows progress bar and playback time at bottom of browsing screen
  - Now Playing list management (remove, reorder)
  - Pandora stations (feed) and internet radio favorites can be browsed
    and launched in external browser
  - Screensaver text can be customized and skins were tweaked to better
    handle longer titles

v1.0 (12 December 2011)

  - Initial public release

<div class="vspace">

</div>

-----

Category:[Plugin](Category.Plugin)

</div>

<span style="font-size:69%">*Page last modified on August 10, 2012, at
12:17 PM*</span>

</div>

</div>

<div id="side">

[About this Wiki](Main.HomePage)

-----

[Quick Start](QuickStart.QuickStart)

[Using NextPVR](Manual.Manual)

[Configuration](Configuration.Configuration)

[FAQ](FAQ.FAQ)

[Walkthroughs](Walkthrough.Walkthrough)

[Plugins](Plugin.Plugin)

<div class="fpltemplate">

  - [AudioAdjust](Plugin.AudioAdjust)
  - [AutoRefresh](Plugin.AutoRefresh)
  - [BlurayPlayer](Plugin.BlurayPlayer)
  - [Files](Plugin.Files)
  - [Movies](Plugin.Movies)
  - [MovieTrailers](Plugin.MovieTrailers)
  - [MusicBox4](Plugin.MusicBox4)
  - [MusicMonkey](Plugin.MusicMonkey)
  - [NetworkRecorder](Plugin.NetworkRecorder)
  - [PhotoFilter](Plugin.PhotoFilter)
  - [Programs](Plugin.Programs)
  - [ReClockOrNot](Plugin.ReClockOrNot)
  - [RSSReader](Plugin.RSSReader)
  - [SearchLite](Plugin.SearchLite)
  - [SSPlus](Plugin.SSPlus)
  - [SubMenu](Plugin.SubMenu)
  - [System](Plugin.System)
  - [TVListings](Plugin.TVListings)
  - [Universe](Plugin.Universe)
  - [VolumeOSD](Plugin.VolumeOSD)
  - [Weather](Plugin.Weather)
  - [WebRadio](Plugin.WebRadio)
  - [YouTube](Plugin.YouTube)

</div>

[Skins](Skin.Skin)

[Utilities](Utility.Utility)

[Media](Media.Media)

[Community](Community.Community)

[Hardware](Hardware.Hardware)

[Clients/Extenders](Client.Client)

<div class="vspace">

</div>

-----

[Glossary](Glossary.Glossary)

-----

[Wiki Login](Plugin.MusicMonkey?action=login)

[Page History](Plugin.MusicMonkey?action=diff)  
[Site History](Site.AllRecentChanges)

<div class="vspace">

</div>

-----

<div class="vspace">

</div>

<div>

[![Donate](http://www.gbpvr.com/donate.png
"Donate")](http://www.nextpvr.com/donate/)

</div>

<span style="font-size:83%">*Help pay the bills, and keep the project
alive\!*</span>

<span style="font-size:69%">Support NextPVR by viewing this ad</span>

</div>

</div>

</div>

<div class="clear">

</div>

</div>

<div class="container">

-----

[Back to top](#)

© 2015 NextPVR Technologies

</div>

</div>
