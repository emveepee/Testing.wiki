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

# Movie Trailers

<div id="alt-donate-float">

Please support ![NextPVR](pub/skins/npvr/images/logo_small_dark.png
"NextPVR") [![Please support
NextPVR](pub/skins/npvr/images/donate_small.png
"Please support NextPVR")](http://www.nextpvr.com/donate/ "Please support NextPVR")

</div>

</div>

<div id="content" class="wiki-page" role="main">

<div id="wikitext">

<div class="vspace">

</div>

<div>

[![](Plugin.MovieTrailers?action=download&upname=MovieTrailers-Capture1.png)](Plugin.MovieTrailers?action=imagelink&i=MovieTrailers-Capture1.png)
[![](Plugin.MovieTrailers?action=download&upname=MovieTrailers-Capture2.png)](Plugin.MovieTrailers?action=imagelink&i=MovieTrailers-Capture2.png)

</div>

<div class="vspace">

</div>

<div>

[![](Plugin.MovieTrailers?action=download&upname=MovieTrailers-Capture3.png)](Plugin.MovieTrailers?action=imagelink&i=MovieTrailers-Capture3.png)

</div>

MovieTrailers allows you to watch a selection of trailers for new and
upcoming movies. It supports playback in a variety of resolutions, from
360p (low quality) to 1080p (full HD).

The plugin currently supports trailers from [iTunes Movie
Trailers](http://trailers.apple.com).

<div class="vspace">

</div>

## Downloading and Installing

Download:
[MovieTrailers.zip](Plugin.MovieTrailers?action=downloadman&upname=MovieTrailers.zip)
(35 KB, 768 downloads)

To install, simply extract the zip's contents into NextPVR's [Data
Directory](QuickStart.InstalledParts#datadirectory).

<div class="vspace">

</div>

## Requirements

This plugin requires an active internet connection. Playing trailers
requires the ability to handle .mov (QuickTime) files containing H.264
video and AAC audio.

If you want to use [AutoRefresh](Plugin.AutoRefresh) to ensure trailers
play at the correct frame rate (23.976 fps for the vast majority) then
you must update to at least version 2.12.12.21.

<div class="vspace">

</div>

## Configuration

All settings for the plugin can be configured using NextPVR's Settings
dialog (right-click, and select Settings).

These settings are written to
\\Plugins\\MovieTrailers\\MovieTrailers.xml.

<div class="vspace">

</div>

<div>

[![](Plugin.MovieTrailers?action=download&upname=MovieTrailers-Configuration.png)](Plugin.MovieTrailers?action=imagelink&i=MovieTrailers-Configuration.png)

</div>

**General Settings:**

<div class="vspace">

</div>

  - **Trailer quality** - select your preferred resolution for viewing
    trailers. The options are **640x360** (low quality), **848x480**
    (SD), **1280x720** (HD), and **1920x1080** (Full HD).
  - **Include the year of release in movie titles** - if selected, the
    title for each trailer will also include its year of release, eg
    "Skyfall (2012)" rather than just "Skyfall".
  - **Fix movie titles containing articles (a, an, the)** - if selected,
    titles containing articles will be reformatted so that they sort
    correctly in lists, eg "The Hobbit" would be become "Hobbit, The".

**Cache Settings:**

<div class="vspace">

</div>

  - **Cache directory** - specifies the location to cache trailer data.
    This includes the list of available trailers, all their posters, and
    the actual trailers (once viewed).
  - **Delete cached trailers once they have been viewed** - if selected,
    trailer video files will be deleted after viewing (poster files are
    only deleted once a trailer is no longer available).

<div class="vspace">

</div>

## Using the Plugin

The plugin will automatically download the latest trailer information
when you open it for the first time. To update in the future, select
**Refresh** from the menu.

Browse for movie trailers using the list or icon views. You can toggle
between them using the **View** menu option. The list view provides all
of the available information for a highlighted trailer, whereas the icon
view only provides its title and poster.

The views can be sorted using the **Sort** menu option. Sort types
include:

<div class="vspace">

</div>

  - **New-Old** - the date trailers became available, newest first
  - **Old-New** - the date trailers became available, oldest first
  - **Release Date Descending** - movie release date, future films first
  - **Release Date** - movie release date, oldest films first
  - **A-Z** - alphabetical by title
  - **Z-A** - reverse alphabetical by title

Trailers can be played by either selecting them, or highlighting them
and then pressing Play. If a trailer is new, it will be streamed over
the internet. Subsequent viewings - assuming the setting to delete
cached trailers is disabled - will use the cached version.

<div class="vspace">

</div>

## Support

For help, discussion, or reporting any issues with this plugin, please
use the [3rd Party
Plugins](http://forums.gbpvr.com/forumdisplay.php?51-Add-ons-3rd-party-plugins-utilities-and-skins)
area of the NextPVR forum.

<div class="vspace">

</div>

## Un-installation

To uninstall the plugin, simply remove the two MovieTrailers folders
from \\Plugins and \\Skin\\Default. You can temporarily disable the
plugin by renaming \\Plugins\\MovieTrailers to
\\Plugins\\\_MovieTrailers (adding the underscore).

<div class="vspace">

</div>

## Author(s)

Developed by [imilne](http://forums.gbpvr.com/member.php?17405-imilne).
The source code for the MovieTrailers plugin is available upon request.

<div class="vspace">

</div>

## History

2014-09-25 : v3.14.09.25

  - A small change to force the icon view to use NextPVR's new vertical
    layout rather than the old horizontal style

2013-10-11 : v3.13.10.11

  - Updated for NextPVR 3 (and .NET 4) compatibility

2012-12-22 : v2.12.12.22

  - Initial public release

<div class="vspace">

</div>

-----

Category:[Plugin](Category.Plugin)

</div>

<span style="font-size:69%">*Page last modified on September 25, 2014,
at 03:08 AM*</span>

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

[Wiki Login](Plugin.MovieTrailers?action=login)

[Page History](Plugin.MovieTrailers?action=diff)  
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
