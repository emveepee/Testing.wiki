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

# Photo Filter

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

[![](Plugin.PhotoFilter?action=download&upname=PhotoFilter1.jpg)](Plugin.PhotoFilter?action=imagelink&i=PhotoFilter1.jpg)

</div>

This plugin allows you to find/browse photos and (home) videos by
Keywords, Dates, and/or Ratings. It includes a slideshow that handles
mixed photos and videos.

<div class="vspace">

</div>

## Downloading and Installing

The latest version of the PhotoFilter plugin is v1.1.

[Download:PhotoFilter.zip](Plugin.PhotoFilter?action=downloadman&upname=PhotoFilter.zip)
(539 downloads)

<div class="vspace">

</div>

## \*Memory Issues

Note that there seems to be a serious memory leak in the "Windows API
Codepack for .NET" (what the plugin uses to interact with the Windows
shell) that really manifests itself with the new calendar selection
feature that I just added in v1.1. You may notice NPVR consuming a lot
of memory after using this plugin for a while forcing you to restart
NPVR. Unfortunately, there hasn't been a release of the Windows API Code
Pack in 2 years so I don't think this will be fixed by Microsoft and
therefore I won't be able to fix it in the plugin.

<div class="vspace">

</div>

## Requirements/Metadata

The Windows 7 libraries/shell are utilized (Vista might work also but
I'm not able to test). If your favorite image management program writes
keywords and ratings to the files themselves as IPTC or XMP data then
you should be able to see them via the plugin. I currently use Windows
Live Photo Gallery which even writes metadata (including keywords) to
some video file types. Nested keywords are handled with the convention
of a forward slash ('/') separating the levels.

<div class="vspace">

</div>

## Configuration

1.  Unzip the downloaded file to your [NextPVR data
    directory](QuickStart.InstalledParts).
2.  Start NPVR, right-click, and select 'Settings'.
3.  Choose 'Plugins' on the left and enable/check 'PhotoFilter' in the
    list.
4.  Choose '- PhotoFilter' on the left and click 'Manage Pictures
    Library...'.
5.  Make sure all your Photos directories are added to the Windows
    Library (do likewise for Videos if necessary).
6.  Choose Ok, restart NPVR, and choose PhotoFilter in the main menu.
7.  Create a Filter by selecting some Keywords, Dates, and/or Ratings to
    view.

<div class="vspace">

</div>

## Using the Plugin

### Slideshow Control

  - ENTER/SELECT: shows popup for start/stop and shuffle
  - LEFT: shows previous file
  - RIGHT: shows next file
  - HOME/INFO: toggles captions

<div class="vspace">

</div>

## Screenshots

### Edit Filter

<div>

[![](Plugin.PhotoFilter?action=download&upname=PhotoFilter2.jpg)](Plugin.PhotoFilter?action=imagelink&i=PhotoFilter2.jpg)

</div>

<div class="vspace">

</div>

### Calendar Popup

<div>

[![](Plugin.PhotoFilter?action=download&upname=PhotoFilter3.jpg)](Plugin.PhotoFilter?action=imagelink&i=PhotoFilter3.jpg)

</div>

<div class="vspace">

</div>

## Support

This plugin is discussed in the [PhotoFilter thread in the Add-ons
support forum.](http://forums.gbpvr.com/showthread.php?50895)

<div class="vspace">

</div>

## Un-installation

Delete the \\Plugins\\PhotoFilter and \\Skin\\Default\\PhotoFilter
directories found under your [NextPVR data
directory](QuickStart.InstalledParts).

<div class="vspace">

</div>

## Author(s)

Developed by [cncb](Plugin.Cncb?action=edit).

<div class="vspace">

</div>

## History

v1.1 (10 August 2012)

  - Photos are automatically rotated based on Orientation metadata
  - Can save and load filters
  - Calendar popup to select a year or specific month
  - Can add/modify preset dates ("last number of days" entries)
  - Background threads used so that there is indication something is
    loading

v1.0 (5 October 2011)

  - Initial public release

<div class="vspace">

</div>

-----

Category:[Plugin](Category.Plugin)

</div>

<span style="font-size:69%">*Page last modified on August 19, 2012, at
06:24 PM*</span>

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

[Wiki Login](Plugin.PhotoFilter?action=login)

[Page History](Plugin.PhotoFilter?action=diff)  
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
